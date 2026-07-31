# Lifecycle Migration — UIKit App to SwiftUI App

Moving a UIKit `AppDelegate`/`SceneDelegate` app onto the SwiftUI `App` lifecycle, incrementally and safely.

## Table of Contents
- [Two Entry Points, Two Strategies](#two-entry-points-two-strategies)
- [Keeping UIKit Lifecycle Callbacks](#keeping-uikit-lifecycle-callbacks)
- [Bridging the Old Root In](#bridging-the-old-root-in)
- [Incremental Migration Order](#incremental-migration-order)
- [Summary Checklist](#summary-checklist)

---

## Two Entry Points, Two Strategies

A UIKit app boots from a `UIApplicationDelegate` plus a `UISceneDelegate` that builds the window and sets `rootViewController`. A SwiftUI app boots from a `@main struct: App` whose `body` returns a `Scene` (a `WindowGroup`). Only one of these is the real entry point at a time — that single decision frames the whole migration.

```swift
// SwiftUI entry point — replaces both UIApplicationMain and the SceneDelegate.
@main
struct ParksApp: App {
    var body: some Scene {
        WindowGroup { ContentView() }   // ContentView can still host UIKit
    }
}
```

**Strategy A — keep the UIKit lifecycle, embed SwiftUI screen by screen.** The `AppDelegate`/`SceneDelegate` stay in charge; you drop SwiftUI in one screen at a time via `UIHostingController` (see `hosting-controller.md`). Lowest risk: launch, scene wiring, and navigation behave exactly as before on day one.

**Strategy B — flip the entry point to a SwiftUI `App`, bridge UIKit back.** The `@main App` owns launch; the legacy UIKit screens you haven't rewritten yet are pulled back in via `UIViewControllerRepresentable` (see `representables.md`).

**Rule:** Start with Strategy A and flip to B last. Most of the migration happens with UIKit still owning the lifecycle; flipping the entry point is a separate, final step.

**Why:** Flipping the entry point first replaces *both* delegates at once, so you lose `WindowGroup` multi-window, `ScenePhase`, and the SwiftUI navigation APIs only after you've already destabilized launch. Flipping last means everything behind the entry point is already SwiftUI-shaped, so the flip is small. The payoff for reaching Strategy B is concrete: the default `WindowGroup` gives you iPad multi-window and adaptive split-view navigation (`NavigationSplitView`) essentially for free — things the old `SceneDelegate` never provided.

---

## Keeping UIKit Lifecycle Callbacks

Adopting the SwiftUI `App` lifecycle deletes your delegates — but some launch-time work has no SwiftUI equivalent: APNs registration, third-party SDK init, method swizzling, `UNUserNotificationCenter` wiring. Re-attach a delegate with `@UIApplicationDelegateAdaptor`.

```swift
final class AppDelegate: NSObject, UIApplicationDelegate {
    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions options: [UIApplication.LaunchOptionsKey: Any]? = nil
    ) -> Bool {
        // push registration, SDK init, swizzling — mechanics only (see below)
        return true
    }
}

@main
struct ParksApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) private var appDelegate
    var body: some Scene { WindowGroup { ContentView() } }
}
```

**Rule:** Declare `@UIApplicationDelegateAdaptor` exactly once, only inside the `App` struct. SwiftUI instantiates and owns the delegate; declaring it twice is a runtime error, not a compile error.

**Why:** It is not a normal property you `init` yourself — SwiftUI creates the instance and routes `UIApplicationDelegate` callbacks to it. A second adaptor anywhere in the app crashes at launch.

**Rule:** Reach for the adaptor only for callbacks SwiftUI can't express. Prefer `ScenePhase` over `application(_:didFinishLaunchingWithOptions:)` and the foreground/background delegate methods.

**Why:** Apple's own guidance is to manage lifecycle without a delegate where possible. `@Environment(\.scenePhase)` reports `.active` / `.inactive` / `.background`; read at the `App` level it fires only when *all* scenes change phase, read inside a view it tracks that one scene — the right hook for "save when backgrounded."

```swift
@main
struct ParksApp: App {
    @Environment(\.scenePhase) private var scenePhase
    var body: some Scene {
        WindowGroup { ContentView() }
            .onChange(of: scenePhase) { _, phase in
                if phase == .background { /* persist */ }
            }
    }
}
```

### Re-attaching a scene delegate

Scene-scoped callbacks (quick-action shortcuts via `UIWindowSceneDelegate`, certain state restoration) still need a `UISceneDelegate`. There is no `@UISceneDelegateAdaptor` — you register the scene delegate *from inside the app delegate*.

```swift
final class AppDelegate: NSObject, UIApplicationDelegate {
    func application(
        _ application: UIApplication,
        configurationForConnecting session: UISceneSession,
        options: UIScene.ConnectionOptions
    ) -> UISceneConfiguration {
        let config = UISceneConfiguration(name: nil, sessionRole: session.role)
        config.delegateClass = SceneDelegate.self   // delegate class ONLY
        return config
    }
}
```

**Rule:** In the returned `UISceneConfiguration`, set `delegateClass` and nothing else — no scene class, no storyboard. SwiftUI supplies the scene; you only contribute the delegate.

**Why:** Under the SwiftUI lifecycle SwiftUI builds and manages the scene itself. Naming a scene class or storyboard fights it; the delegate class is the one hook it hands back to you.

### Altitude boundary

This reference covers only *where* the callbacks live and *how* to re-attach them. What you put **inside** `didFinishLaunchingWithOptions` — composition root, dependency injection, app bootstrapping, wiring a model graph — belongs to the `ios-architecture-expert` skill. Re-attach the seam here; decide what flows through it there.

---

## Bridging the Old Root In

During the migration both worlds run side by side. Bridge in whichever direction the current entry point demands — these two references own the mechanics; don't re-derive them here.

- **SwiftUI inside UIKit (Strategy A):** wrap each new SwiftUI screen in `UIHostingController(rootView:)` and push/present it like any view controller. See `hosting-controller.md`.
- **UIKit inside SwiftUI (Strategy B):** wrap a not-yet-rewritten UIKit screen — including the whole legacy root — in a `UIViewControllerRepresentable` so it renders as a SwiftUI view. See `representables.md`.

```swift
// Host the legacy UIKit root inside the new SwiftUI App, unchanged.
struct LegacyRoot: UIViewControllerRepresentable {
    func makeUIViewController(context: Context) -> UINavigationController {
        UINavigationController(rootViewController: OldParksViewController())
    }
    func updateUIViewController(_ vc: UINavigationController, context: Context) {}
}
```

**Rule:** Bridge whole screens, not half-built ones. Move a screen across the boundary only once it owns its state end-to-end in one framework.

**Why:** A screen split mid-migration (UIKit chrome, SwiftUI body, shared mutable state threaded by hand) has two sources of truth and is the hardest thing to debug. Whole-screen bridges keep the seam at view-controller granularity, where each side is self-contained.

---

## Incremental Migration Order

A low-risk sequence. Each step ships independently; nothing forces a big-bang cutover.

1. **Embed new SwiftUI screens via `UIHostingController`.** UIKit still owns launch and navigation (Strategy A). New work is SwiftUI; nothing existing moves yet.
2. **Convert leaf screens first.** Rewrite screens with no children — a detail view, a settings pane — before any navigation container. A leaf has the fewest inbound dependencies, so its blast radius is one screen.
3. **Share state through one `@Observable` model.** Promote the data layer to a single `@MainActor @Observable` class and inject it into both worlds — `.environment(model)` for SwiftUI, plain reference-passing for the UIKit controllers. Now both sides observe the same source of truth instead of syncing copies.

```swift
@MainActor
@Observable
final class ParksController {
    var parks: [Park] = []
    // load/save methods…
}
```

4. **Flip the entry point to a SwiftUI `App` (Strategy B).** Replace `@UIApplicationMain`/`SceneDelegate` with a `@main App` returning a `WindowGroup`. Re-attach launch callbacks via `@UIApplicationDelegateAdaptor`; move "save on background" to `.onChange(of: scenePhase)`. Any screen not yet rewritten is hosted back via `UIViewControllerRepresentable`.
5. **Delete the old `SceneDelegate`** once no representable still points at a legacy controller and nothing reads the old window. Remove the scene manifest from `Info.plist` last.

**Rule:** Do step 3 (shared `@Observable` model) *before* step 4 (the entry-point flip). Don't flip while UIKit and SwiftUI still hold separate copies of the model.

**Why:** The flip changes who owns the window and the scene; if state is still duplicated across the boundary at that moment, you're debugging an ownership change and a state-sync bug simultaneously. A single observable model means the flip only re-parents views — the data graph is already unified and untouched.

**Rule:** Keep each step shippable and reversible. Steps 1–3 leave the UIKit entry point intact, so you can pause or roll back to a working app at any point; only step 4 is the irreversible cutover, and by then everything behind it is already SwiftUI-shaped.

---

## Summary Checklist

- [ ] Pick a strategy: embed-into-UIKit first (A), flip-to-SwiftUI-`App` last (B)
- [ ] Don't flip the entry point first — you'd lose `WindowGroup`/`ScenePhase`/navigation while launch is unstable
- [ ] Re-attach launch callbacks with `@UIApplicationDelegateAdaptor` — declared once, only in the `App` struct
- [ ] Prefer `@Environment(\.scenePhase)` + `.onChange` over delegate foreground/background callbacks
- [ ] Re-attach a scene delegate via `application(_:configurationForConnecting:options:)`, setting only `config.delegateClass`
- [ ] Bridge whole screens: `UIHostingController` (SwiftUI-in-UIKit) / `UIViewControllerRepresentable` (UIKit-in-SwiftUI)
- [ ] Cross-link, don't duplicate: bridging mechanics live in `hosting-controller.md` and `representables.md`
- [ ] Migrate leaf-first; unify on one `@MainActor @Observable` model *before* flipping the entry point
- [ ] Delete the old `SceneDelegate` (and `Info.plist` scene manifest) only after nothing depends on it
- [ ] App bootstrapping / DI / composition-root decisions are deferred to `ios-architecture-expert`
