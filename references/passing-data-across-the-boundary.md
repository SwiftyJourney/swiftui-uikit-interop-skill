# Passing Data Across the Boundary

How state and events cross between SwiftUI and UIKit — init parameters, bindings, closures, shared models, and environment/trait forwarding in both directions.

## Table of Contents
- [Direction of Flow](#direction-of-flow)
- [Init Parameters and Bindings](#init-parameters-and-bindings)
- [Closures for Events Out](#closures-for-events-out)
- [Sharing an Observable Model](#sharing-an-observable-model)
- [Forwarding the SwiftUI Environment to UIKit](#forwarding-the-swiftui-environment-to-uikit)
- [Forwarding UIKit Traits to SwiftUI](#forwarding-uikit-traits-to-swiftui)
- [Animating UIKit Views with SwiftUI Animations](#animating-uikit-views-with-swiftui-animations)
- [Summary Checklist](#summary-checklist)

---

### Direction of Flow

Choose the seam by *direction* and *ownership*, then keep exactly one source of truth. Mixing mechanisms (e.g. a binding *and* a closure for the same fact) is the usual cause of feedback loops and stale state.

| Need | Mechanism | Where it's read / written |
| --- | --- | --- |
| Read-only value in → wrapped side | plain init parameter | recomputed each `update...` call |
| Two-way value | `@Binding` | read in `update...`, written from the `Coordinator` |
| One-off event out (UIKit → SwiftUI) | closure (`onSelect`, `onCommit`) | called by the `Coordinator`/delegate |
| Rich shared state, many fields | single injected `@Observable` model | both sides hold the same reference |
| Ambient SwiftUI value → UIKit | `context.environment` | read in `update...` |
| Ambient UIKit trait → SwiftUI | `UITraitBridgedEnvironmentKey` | bridged automatically (iOS 17+) |

**Rule:** Data flows *in* through parameters and `update...`; events flow *out* through a binding, a closure, or a delegate the `Coordinator` owns.
**Why:** A representable's `update...` runs on every SwiftUI invalidation, so anything you push *in* is reapplied for free. Pushing *out* must be explicit, because UIKit has no way to invalidate SwiftUI on its own.

---

### Init Parameters and Bindings

Pass values the wrapped side only *reads* as plain `let` init parameters. Pass values it must also *change* as a `@Binding`. The split matters because it dictates where you write.

```swift
struct SearchBar: UIViewRepresentable {
    let placeholder: String           // read-only, in only
    @Binding var text: String         // two-way

    func makeUIView(context: Context) -> UISearchBar { /* ... */ }

    func updateUIView(_ view: UISearchBar, context: Context) {
        view.placeholder = placeholder
        if view.text != text { view.text = text }   // read the binding IN
    }
}
```

The `Coordinator` writes *back* through the binding when UIKit reports a change:

```swift
func searchBar(_ bar: UISearchBar, textDidChange new: String) {
    parent.text = new                 // write OUT — drives SwiftUI invalidation
}
```

**Rule:** Read the binding in `update...`; write it only from the `Coordinator`, and guard the write (`if view.text != text`) before pushing values back into UIKit.
**Why:** Setting a UIKit property whose value already matches can re-fire its delegate, which writes the binding, which triggers another `update...` — an infinite loop. The equality guard breaks the cycle.

---

### Closures for Events Out

For a discrete event ("a row was tapped", "editing finished") prefer a closure over a binding. A closure hands the parent a callback without making it own a piece of state it doesn't otherwise need.

```swift
struct PickerView: UIViewControllerRepresentable {
    var onSelect: (Item) -> Void      // stored on the representable

    func makeCoordinator() -> Coordinator { Coordinator(onSelect: onSelect) }
}

final class Coordinator: NSObject, ItemPickerDelegate {
    let onSelect: (Item) -> Void
    init(onSelect: @escaping (Item) -> Void) { self.onSelect = onSelect }
    func didSelect(_ item: Item) { onSelect(item) }
}
```

**Rule:** Capture the closure in the `Coordinator` at `makeCoordinator()` time; if it can change between updates, refresh `context.coordinator`'s stored copy inside `update...` instead of capturing a stale one.
**Why:** A new representable value is created on every SwiftUI update, but the `Coordinator` is made once and reused. A closure captured only in `init`/`makeCoordinator` freezes whatever state it closed over on the first pass — later it calls back with stale data.

---

### Sharing an Observable Model

When many fields are shared and both sides mutate them, stop threading individual bindings and inject one `@Observable` reference into both worlds.

```swift
@Observable final class Cart { var items: [Item] = [] }

// SwiftUI side: inject so descendant views observe it
ContentView().environment(cart)

// UIKit side: hold the same reference; observe with withObservationTracking
final class CartViewController: UIViewController {
    let cart: Cart
    func observe() {
        withObservationTracking {
            _ = cart.items                       // touch the fields you depend on
        } onChange: { [weak self] in
            Task { @MainActor in self?.refresh(); self?.observe() }   // re-arm
        }
    }
}
```

**Rule:** One model instance, injected into SwiftUI via `.environment(_:)`/init and stored by reference on the UIKit side; on UIKit, `withObservationTracking` fires **once**, so re-arm it inside `onChange`.
**Why:** SwiftUI re-establishes observation automatically every render; UIKit does not. A `withObservationTracking` block that doesn't re-subscribe in its `onChange` updates the view exactly once and then goes silent.

---

### Forwarding the SwiftUI Environment to UIKit

A wrapped UIKit view does **not** inherit SwiftUI `@Environment` values automatically. The representable's `Context` exposes them via `context.environment`; read what you need in `update...` and apply it to the UIKit view yourself.

```swift
func updateUIView(_ view: UILabel, context: Context) {
    let env = context.environment
    view.adjustsFontForContentSizeCategory = true
    if env.colorScheme == .dark { view.textColor = .lightText }
    view.semanticContentAttribute =
        env.layoutDirection == .rightToLeft ? .forceRightToLeft : .forceLeftToRight
}
```

Commonly forwarded values: `colorScheme`, `dynamicTypeSize`, `layoutDirection`, `isEnabled`, `locale`.

**Rule:** Read ambient SwiftUI values from `context.environment` inside `update...` (never in `makeUIView`), and re-apply them on each call.
**Why:** `makeUIView` runs once; environment values change over the view's lifetime (the user flips appearance, bumps text size). Only `update...` re-runs on those changes, so reading the environment anywhere else captures a stale snapshot.

---

### Forwarding UIKit Traits to SwiftUI

The reverse problem — *UIKit hosts SwiftUI* and the SwiftUI content must react to a UIKit-side value — is solved with a custom trait bridged into the SwiftUI environment. This is the most boundary-specific technique here and is **iOS 17+**.

**1. Define the UIKit trait** (`UITraitDefinition`). Set `affectsColorAppearance` if changing it should make UIKit re-evaluate dynamic `UIColor`s:

```swift
struct ThemeTrait: UITraitDefinition {           // iOS 17+
    static let defaultValue = false
    static let affectsColorAppearance = true
}
extension UIMutableTraits {                       // writable accessor
    var themeEnabled: Bool {
        get { self[ThemeTrait.self] } set { self[ThemeTrait.self] = newValue }
    }
}
extension UITraitCollection {                      // read-only accessor
    var themeEnabled: Bool { self[ThemeTrait.self] }
}
```

Set it on the `window` (or any view/controller) via `traitOverrides` — `traitCollection` itself is immutable:

```swift
window.traitOverrides.themeEnabled = true
```

**2. Define a SwiftUI `EnvironmentKey` and bridge it.** Conforming the key to `UITraitBridgedEnvironmentKey` is what makes UIKit trait changes flow into hosted SwiftUI automatically:

```swift
struct ThemeKey: EnvironmentKey { static let defaultValue = false }
extension EnvironmentValues {
    var themeEnabled: Bool {
        get { self[ThemeKey.self] } set { self[ThemeKey.self] = newValue }
    }
}

extension ThemeKey: UITraitBridgedEnvironmentKey {        // iOS 17+
    static func read(from traitCollection: UITraitCollection) -> Bool {
        traitCollection.themeEnabled                      // UIKit → SwiftUI
    }
    static func write(to mutableTraits: inout UIMutableTraits, value: Bool) {
        mutableTraits.themeEnabled = value                // SwiftUI → UIKit
    }
}
```

The hosted SwiftUI now reads it like any environment value: `@Environment(\.themeEnabled) var themeEnabled`.

**3. Make pure-UIKit code react too** (optional). Dynamic colors via `UIColor { traits in ... }` re-evaluate automatically once `affectsColorAppearance` is set. For non-color reactions (relayout), register a handler:

```swift
registerForTraitChanges([ThemeTrait.self]) { (self: Self, _) in
    self.relayout()
}
```

**Rule:** Bridge UIKit traits into SwiftUI by conforming the matching `EnvironmentKey` to `UITraitBridgedEnvironmentKey` with `read(from:)`/`write(to:value:)`; set the trait through `traitOverrides`, not `traitCollection`; and read `traitCollection`-derived values no earlier than `viewIsAppearing(_:)`.
**Why:** Without the bridge, the SwiftUI environment value stays at its default no matter what the UIKit window does — the two environments are otherwise disconnected. And a controller's `traitCollection` is only populated with inherited values *after* `viewWillAppear`; reading it in `viewDidLoad` yields defaults.

---

### Animating UIKit Views with SwiftUI Animations

From **iOS 18**, a hosted UIKit view can be animated with SwiftUI's animation curves by passing a `SwiftUI.Animation` to `UIView.animate(_:changes:completion:)`. This lets UIKit reuse SwiftUI's spring/timing library at the boundary.

```swift
let animation = SwiftUI.Animation.spring(duration: 0.5)
UIView.animate(animation) {
    badge.transform = .init(scaleX: 1.4, y: 1.4)   // mutate UIKit props here
} completion: {
    // chain the next leg, e.g. animate back
}
```

**Rule:** Put only the UIKit property mutations inside the `changes` closure, and drive continuous/looping motion by re-invoking from `completion` rather than reaching for `repeatForever`.
**Why:** `animate(_:changes:)` applies one SwiftUI animation to the property deltas in its closure; there is no built-in repeat, so a cycle (e.g. ping-pong) is expressed by kicking off the reverse leg from the completion handler.

---

## Summary Checklist

- [ ] One source of truth; mechanism chosen by direction (in vs out) and ownership
- [ ] Read-only values via init params; two-way via `@Binding`, read in `update...`, written from the `Coordinator` with an equality guard
- [ ] Discrete events out via closures stored on the `Coordinator`; refresh the stored closure in `update...` so it isn't stale
- [ ] Rich shared state via one injected `@Observable`; re-arm `withObservationTracking` on the UIKit side
- [ ] SwiftUI environment read from `context.environment` inside `update...` (not `makeUIView`)
- [ ] UIKit traits bridged into hosted SwiftUI via `UITraitBridgedEnvironmentKey` (iOS 17+); set via `traitOverrides`; read no earlier than `viewIsAppearing`
- [ ] UIKit views animated with `UIView.animate(_:changes:)` + `SwiftUI.Animation` (iOS 18+); loop from `completion`
