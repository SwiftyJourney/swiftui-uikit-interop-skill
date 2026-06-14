# UIHostingController — SwiftUI Inside UIKit

Presenting, embedding, subclassing, and sizing a `UIHostingController` to host SwiftUI inside a UIKit app.

## Table of Contents
- [Present a SwiftUI Screen](#present-a-swiftui-screen)
- [Embed as a Child View Controller](#embed-as-a-child-view-controller)
- [Subclassing UIHostingController](#subclassing-uihostingcontroller)
- [Updating the Root View](#updating-the-root-view)
- [Sizing and Layout](#sizing-and-layout)
- [Summary Checklist](#summary-checklist)

---

### Present a SwiftUI Screen

When SwiftUI owns a *whole* screen, wrap it in `UIHostingController(rootView:)` and treat the result like any `UIViewController` — push it, present it, or make it a tab. The hosting controller is a real `UIViewController`, so navigation, sheets, and detents all work through the usual UIKit APIs.

```swift
// GOOD — push a SwiftUI detail screen from a UIKit selection handler
let detail = UIHostingController(rootView: ExerciseDetailView(exercise: exercise))
navigationController?.pushViewController(detail, animated: true)
```

For a sheet, configure the presentation on the hosting controller itself before presenting — the SwiftUI side does not need to know it is in a sheet:

```swift
let host = UIHostingController(rootView: FilterView(state: filterState))
host.sheetPresentationController?.detents = [.medium()]
present(host, animated: true)
```

**Rule:** Decide who owns the navigation chrome. If SwiftUI wraps its content in a `NavigationStack` and sets `.navigationTitle`/`.toolbar`, do **not** also push inside a `UINavigationController` — you will get two stacked bars. Let exactly one layer own it.

**Why:** `UIHostingController` does not strip or merge SwiftUI's own navigation bar; both render. Dismissal from the SwiftUI side via `@Environment(\.dismiss)` works for modals presented this way.

---

### Embed as a Child View Controller

To place SwiftUI as a *piece* of an existing UIKit screen (a chart inside a scroll view, a card in a stack), you still need a `UIHostingController` — but you must wire it as a child with **full containment**, not just drop in its `.view`.

```swift
// GOOD — full child-VC containment
private func addChart() {
    let host = UIHostingController(rootView: DurationsChart(model: model))
    addChild(host)
    scrollView.addSubview(host.view)
    host.didMove(toParent: self)

    host.view.translatesAutoresizingMaskIntoConstraints = false
    NSLayoutConstraint.activate([
        host.view.topAnchor.constraint(equalTo: header.bottomAnchor, constant: 20),
        host.view.leadingAnchor.constraint(equalTo: scrollView.contentLayoutGuide.leadingAnchor, constant: 14),
        host.view.trailingAnchor.constraint(equalTo: scrollView.contentLayoutGuide.trailingAnchor, constant: -14),
        host.view.bottomAnchor.constraint(equalTo: scrollView.contentLayoutGuide.bottomAnchor, constant: -14),
        host.view.heightAnchor.constraint(greaterThanOrEqualToConstant: 300),
    ])
}
```

```swift
// BAD — adds the view but skips containment
view.addSubview(host.view)   // no addChild / didMove(toParent:)
```

**Rule:** Always pair `addChild(host)` with `host.didMove(toParent: self)`, and set `host.view.translatesAutoresizingMaskIntoConstraints = false` before activating constraints. The ordering is: `addChild` → add subview → `didMove(toParent:)`.

**Why:** Without the containment calls, SwiftUI loses appearance/lifecycle forwarding and safe-area propagation, so features like `@Environment(\.dismiss)`, presentation, and trait/size updates silently misbehave. Removal is the mirror: `willMove(toParent: nil)` → `view.removeFromSuperview()` → `removeFromParent()`.

In a storyboard, the equivalent is a **Container View** wired to a Hosting Controller with an **embed** segue (see the next two sections — the embed segue has a gotcha around passing data).

---

### Subclassing UIHostingController

`UIHostingController<Content>` is generic. To reference one from a storyboard (Identity inspector → Custom Class), you must subclass it with the generic *resolved* to a concrete view type, and implement the `coder` initializer.

```swift
// GOOD — concrete subclass usable as a storyboard Custom Class
final class GuidelinesHostingController: UIHostingController<GuidelinesView> {
    required init?(coder: NSCoder) {
        super.init(coder: coder, rootView: GuidelinesView())
    }
}
```

Subclass when you need one of:
- **A storyboard-instantiated host** with no data to inject up front (a self-contained tab, for example).
- **UIKit lifecycle/appearance hooks** around the hosted SwiftUI — override `preferredStatusBarStyle`, `prefersStatusBarHidden`, supported orientations, or `viewDidLayoutSubviews()`.
- **A concrete type** the rest of your UIKit code can name (e.g. to find it via `segue.destination as? GuidelinesHostingController`).

```swift
// GOOD — surface a SwiftUI screen's status-bar preference to UIKit
final class DetailHostingController: UIHostingController<DetailView> {
    override var preferredStatusBarStyle: UIStatusBarStyle { .lightContent }
}
```

**Rule:** Don't subclass just to set a `rootView` you already have in code — use `UIHostingController(rootView:)` directly. Reach for a subclass only for storyboard wiring or genuine UIKit-side overrides.

**Why:** A bare `UIHostingController<Content>` can't be named as a storyboard Custom Class because the generic parameter is unresolved; the subclass pins `Content` so the storyboard can instantiate it. Adding a subclass with no overrides otherwise is pure ceremony.

---

### Updating the Root View

`rootView` is a settable property. When UIKit owns the source of truth and needs to push a *new value* into an already-created host, assign a fresh view — mutating a stored property on the existing view struct will **not** re-render it.

```swift
// GOOD — swap in a new value-typed root view
host.rootView = WalkInfoView(walk: selectedWalk)
```

This is exactly how you feed data into a storyboard-embedded host, because the **embed segue does not support `@IBSegueAction`**. Instead, intercept the embed in the parent's `prepare(for:sender:)`, build a fresh root view with the real data, and assign it:

```swift
// GOOD — embed segue: assign rootView in prepare(for:sender:)
override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
    if let host = segue.destination as? WalkInfoHostingController {
        host.rootView = WalkInfoView(walk: walk)
        host.view.translatesAutoresizingMaskIntoConstraints = false
    }
}
```

For a *programmatically presented* host (a `Present Modally` or `Show` segue to a plain Hosting Controller in the storyboard), you instead use `@IBSegueAction` with the `coder:rootView:` initializer — this path **does** let you inject data at creation time:

```swift
// GOOD — present/show segue: inject data via @IBSegueAction
@IBSegueAction func showFilter(_ coder: NSCoder) -> UIViewController? {
    UIHostingController(coder: coder, rootView: FilterView(state: filterState))
}
```

Prefer injecting an `@Observable` model **once** (at init) and letting SwiftUI react to its mutations; reserve `rootView` reassignment for cases where the value itself is replaced wholesale (like the embed-segue case above) or where you can't reach the host's init.

**Rule:** Use `@IBSegueAction` + `init(coder:rootView:)` for present/show segues; use `prepare(for:sender:)` + `rootView =` for the **embed** segue. Don't expect `@IBSegueAction` to fire for an embed segue — it won't.

**Why:** SwiftUI re-renders on *observed state* changes, not on silent property writes to a value-type root view; reassigning `rootView` forces a fresh evaluation. The embed segue predates `@IBSegueAction`, so the parent's `prepare(for:sender:)` is the only injection point.

---

### Sizing and Layout

A hosted SwiftUI view does not automatically report a size to Auto Layout. By default the host's `view` has no intrinsic content size, so it can clip or collapse. Pick the right mechanism for the container.

**iOS 16+: let the host self-size.** Set `sizingOptions` so the host tracks its content's ideal size:

```swift
// GOOD — host reports SwiftUI's ideal size to Auto Layout (iOS 16+)
if #available(iOS 16.0, *) {
    host.sizingOptions = .intrinsicContentSize
}
```

- `.intrinsicContentSize` — the host's `view` invalidates its **intrinsic content size** as SwiftUI's ideal size changes (use inside stacks, scroll views, table/collection cells).
- `.preferredContentSize` — the host tracks the ideal size in `preferredContentSize` (use when a presentation container reads that, e.g. popovers).

**Pre-iOS 16 (or for precise control):** drive height yourself by invalidating intrinsic size on layout. A common subclass override:

```swift
// GOOD — keep the container's height in sync as content (or Dynamic Type) changes
override func viewDidLayoutSubviews() {
    super.viewDidLayoutSubviews()
    view.invalidateIntrinsicContentSize()
}
```

**Alignment trap:** a SwiftUI `VStack` of text only takes the width of its longest line and centers in the proposed area, so it looks misaligned next to leading-aligned UIKit content. Pin it with a flexible frame in a small wrapper view rather than fighting it from UIKit:

```swift
// GOOD — wrapper stretches to fill and aligns leading
WalkInfoView(walk: walk)
    .frame(maxWidth: .infinity, alignment: .leading)
```

**Safe area:** an embedded host inset by its parent's safe area can double-inset its content. Trim the regions the host contributes when the parent already handles them:

```swift
// GOOD — stop the embedded host from re-applying safe-area insets
host.safeAreaRegions = []   // SafeAreaRegions OptionSet
```

**Rule:** Always set `translatesAutoresizingMaskIntoConstraints = false` on `host.view` before constraining it, and give the layout a way to know the height — `sizingOptions = .intrinsicContentSize` (iOS 16+) or `invalidateIntrinsicContentSize()` in a subclass. Constrain to a scroll view's `contentLayoutGuide`, not its frame, when the host lives inside a scroll view.

**Why:** "The SwiftUI view clips / won't resize / sits centered" is almost always a missing intrinsic-size signal or a stray autoresizing mask — not a SwiftUI layout bug. (For SwiftUI-side layout itself — frames, `Layout`, `ViewThatFits` — defer to the swiftui-expert skill.)

---

## Summary Checklist

- [ ] Whole screen → present/push a `UIHostingController`; a piece → child-VC containment
- [ ] Containment uses `addChild` → add subview → `didMove(toParent:)` (not just `.view`)
- [ ] `host.view.translatesAutoresizingMaskIntoConstraints = false` before activating constraints
- [ ] One layer owns the navigation bar — SwiftUI `NavigationStack` *or* `UINavigationController`, not both
- [ ] Subclass only for storyboard Custom Class wiring or real UIKit overrides (status bar, orientation, lifecycle)
- [ ] Subclass resolves the generic: `UIHostingController<ConcreteView>` + `required init?(coder:)`
- [ ] Inject data: present/show segue → `@IBSegueAction` + `init(coder:rootView:)`; embed segue → `prepare(for:sender:)` + `rootView =`
- [ ] Push fresh values by reassigning `rootView`; prefer an injected `@Observable` model for ongoing state
- [ ] Sizing: `sizingOptions = .intrinsicContentSize` (iOS 16+) or `invalidateIntrinsicContentSize()` in a subclass
- [ ] Align/fill with a `.frame(maxWidth: .infinity, alignment:)` wrapper; trim `safeAreaRegions` to avoid double insets
