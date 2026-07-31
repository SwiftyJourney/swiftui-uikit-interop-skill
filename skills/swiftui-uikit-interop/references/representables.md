# Representables — UIKit Inside SwiftUI

Wrap a UIKit view or view controller for use in SwiftUI with `UIViewRepresentable` / `UIViewControllerRepresentable`, and bridge events back through a `Coordinator`.

## Table of Contents
- [UIViewRepresentable](#uiviewrepresentable)
- [UIViewControllerRepresentable](#uiviewcontrollerrepresentable)
- [The Coordinator Pattern](#the-coordinator-pattern)
- [The One-Way Update Rule](#the-one-way-update-rule)
- [Teardown](#teardown)
- [Sizing a Wrapped View](#sizing-a-wrapped-view)
- [Summary Checklist](#summary-checklist)

---

## UIViewRepresentable

Wrap a single UIKit view (map, camera preview, web view, text view, a custom control) so it lives in a SwiftUI hierarchy. The protocol is `@MainActor @preconcurrency` and splits the view's lifetime into two methods with very different jobs:

- `makeUIView(context:)` — called **once**, when SwiftUI first inserts the view. Create the UIKit instance and do one-time configuration here.
- `updateUIView(_:context:)` — called **every time** relevant SwiftUI state changes. Push the current SwiftUI state onto the already-existing view here.

The split is the whole point. The classic mistake is treating `updateUIView` as setup — allocating the UIKit view, re-registering targets, or re-attaching delegates on every update. That re-runs on each state change, leaks observers, and discards the view's internal state (scroll position, first-responder status, text selection).

```swift
// GOOD: create once in make, push state in update
struct NoteEditor: UIViewRepresentable {
    @Binding var text: String

    func makeUIView(context: Context) -> UITextView {
        let textView = UITextView()
        textView.delegate = context.coordinator   // wire delegate ONCE
        textView.font = .preferredFont(forTextStyle: .body)
        return textView
    }

    func updateUIView(_ textView: UITextView, context: Context) {
        // only re-sync the value SwiftUI owns
        if textView.text != text {
            textView.text = text
        }
    }
}
```

```swift
// BAD: makeUIView returns a fresh view, then update rebuilds everything
func makeUIView(context: Context) -> UITextView { UITextView() }
func updateUIView(_ textView: UITextView, context: Context) {
    textView.delegate = context.coordinator   // re-assigned every update
    textView.font = .preferredFont(forTextStyle: .body)
    textView.text = text                       // clobbers caret + selection
}
```

**Rule:** Allocate and wire the view (delegates, targets, one-time config) in `makeUIView`; in `updateUIView` only copy the SwiftUI-owned values onto the existing instance.

**Why:** `updateUIView` fires on every dependency change. Setup work placed there re-runs repeatedly, and unconditionally writing values back resets the view's live UIKit state.

> Apple also warns: SwiftUI fully controls the wrapped view's `frame`, `bounds`, `center`, and `transform`. Never set those yourself — it conflicts with SwiftUI's layout and is undefined behavior.

---

## UIViewControllerRepresentable

Wrap a whole UIKit view controller (image/document picker, a third-party SDK screen, a `UIPageViewController`, a storyboard-defined controller). The shape mirrors `UIViewRepresentable` exactly, with controller-flavored names:

- `makeUIViewController(context:)` — instantiate the controller once.
- `updateUIViewController(_:context:)` — push current SwiftUI state into the live controller.

Instantiating from a storyboard is common — note the controller's storyboard file must be in the SwiftUI target's build, not only the original UIKit target.

```swift
// GOOD
struct ParkDetail: UIViewControllerRepresentable {
    var park: Park

    func makeUIViewController(context: Context) -> ParkDetailController {
        let controller = UIStoryboard(name: "Main", bundle: .main)
            .instantiateViewController(
                withIdentifier: "ParkDetail"
            ) as! ParkDetailController
        controller.park = park
        return controller
    }

    func updateUIViewController(_ controller: ParkDetailController, context: Context) {
        // an @Observable Park changing re-invokes update; refresh derived UIKit state
        if let color = park.themeColor {
            controller.nameLabel.textColor = UIColor(cgColor: color)
        }
    }
}
```

**Rule:** Use a controller representable when the UIKit unit is a whole screen with its own lifecycle/storyboard; use a view representable for a single `UIView`. Configure once in `make…`, refresh derived UIKit state in `update…`.

**Why:** A controller owns view-loading, appearance callbacks, and child management that a bare `UIView` doesn't. Recreating it per update would re-run `viewDidLoad` and lose that lifecycle.

> **Identity trap:** SwiftUI reuses the *same* representable instance across selection changes, so a representable embedded as a `NavigationSplitView` detail may not refresh when you pick a different item. Force a fresh instance by giving the wrapper a stable identity tied to the selection: `.id(selectedID)`. Without it, `make…` is never called again and the controller keeps showing the first item.

---

## The Coordinator Pattern

A representable is a **value type**, so it can't itself be a UIKit delegate, data source, or target-action receiver — those require a long-lived reference type. The `Coordinator` is that reference type.

- Return one from `makeCoordinator()` (called before `makeUIView`).
- Access it anywhere a `context` is available via `context.coordinator`.
- It holds a reference back to the representable (its `parent`) so callbacks can reach the bindings/closures.
- It conforms to the UIKit delegate / data-source / `@objc` target-action protocols.

```swift
struct MapView: UIViewRepresentable {
    @Binding var region: MKCoordinateRegion

    func makeCoordinator() -> Coordinator { Coordinator(self) }

    func makeUIView(context: Context) -> MKMapView {
        let map = MKMapView()
        map.delegate = context.coordinator        // coordinator IS the delegate
        return map
    }

    func updateUIView(_ map: MKMapView, context: Context) {
        context.coordinator.parent = self         // keep parent's bindings fresh
        if map.region != region { map.setRegion(region, animated: true) }
    }

    final class Coordinator: NSObject, MKMapViewDelegate {
        var parent: MapView
        init(_ parent: MapView) { self.parent = parent }

        // UIKit event flows OUT to SwiftUI through the binding
        func mapView(_ map: MKMapView, regionDidChangeAnimated: Bool) {
            parent.region = map.region
        }
    }
}
```

**Rule:** Put every delegate, data-source, and `@objc` target-action callback on the `Coordinator` (a class), never on the representable struct. Build it in `makeCoordinator()` and reach it via `context.coordinator`.

**Why:** UIKit's delegation/target-action machinery needs a stable reference-typed receiver; the value-typed representable is copied and can't fill that role. `context.coordinator` is the single shared instance UIKit holds onto.

> Because the representable is a value type, passing `self` into the coordinator does **not** create a retain cycle — there's no class on the SwiftUI side to be retained. Re-assign `parent = self` in `update…` if the coordinator's callbacks read bindings/closures that may have changed.

---

## The One-Way Update Rule

Data flows in **one** direction on each side of the bridge:

- **In:** SwiftUI state → UIKit, via `updateUIView` / `updateUIViewController`.
- **Out:** UIKit events → SwiftUI, via the `Coordinator` writing a `@Binding` or calling a closure.

The trap is closing that loop synchronously. If `updateUIView` writes back to SwiftUI state that it also reads, you create an update cycle: update mutates state → state change schedules another update → repeat. This shows up as runtime "Modifying state during view update" warnings, hangs, or flicker.

```swift
// BAD: mutating SwiftUI state synchronously inside update
func updateUIView(_ textView: UITextView, context: Context) {
    text = textView.text            // write-back during update → loop
}
```

```swift
// GOOD: update only READS SwiftUI state; write-back happens from the Coordinator
func updateUIView(_ textView: UITextView, context: Context) {
    if textView.text != text { textView.text = text }   // guard against no-op writes
}

final class Coordinator: NSObject, UITextViewDelegate {
    var parent: NoteEditor
    init(_ parent: NoteEditor) { self.parent = parent }
    func textViewDidChange(_ textView: UITextView) {
        parent.text = textView.text   // OUT direction, from a UIKit event — safe
    }
}
```

**Rule:** `update…` may read SwiftUI state and write UIKit; it must not synchronously mutate the SwiftUI state it depends on. Guard every write to UIKit with an "is it actually different?" check, and route write-backs through the coordinator from real UIKit events.

**Why:** A synchronous write-back during update feeds the change back into the dependency graph and re-triggers update. The change-guard prevents redundant UIKit work (and animation restarts); the coordinator path is safe because it fires from a user/UIKit event, not from inside the update pass.

> If you genuinely must nudge SwiftUI state from within `update…`, defer it off the current update pass: `DispatchQueue.main.async { … }` (or `Task { @MainActor in … }`), and still guard for an actual change.

---

## Teardown

When SwiftUI removes the wrapped view, it calls the **static** cleanup hook:

- `static func dismantleUIView(_:coordinator:)`
- `static func dismantleUIViewController(_:coordinator:)`

Both have default implementations, so you only implement them when the view or coordinator owns something that outlives a plain deallocation: a KVO observation, a `NotificationCenter` token, a running `AVCaptureSession`, a `CLLocationManager`, a timer, or a network/streaming session.

```swift
static func dismantleUIView(_ map: MKMapView, coordinator: Coordinator) {
    map.delegate = nil
    coordinator.locationManager?.stopUpdatingLocation()
    coordinator.cancellables.removeAll()
}
```

**Rule:** Implement `dismantle…` whenever `make…` or the coordinator starts an observation, session, or timer; stop/invalidate/remove it there.

**Why:** The hook is `static` because the representable struct is already gone by teardown — SwiftUI hands you the view and coordinator so you can release resources that ARC won't reclaim on its own (active sessions, retained observer tokens, hardware that keeps running).

---

## Sizing a Wrapped View

By default a representable takes whatever space SwiftUI proposes, ignoring the UIKit view's own intrinsic size — so a wrapped control can collapse to zero or stretch unexpectedly. Two levers fix it:

**1. `sizeThatFits(_:uiView:context:)` (iOS 16+; `sizeThatFits(_:uiViewController:context:)` for controllers).** Given a `ProposedViewSize`, return the size you want; return `nil` to fall back to the default behavior.

```swift
func sizeThatFits(
    _ proposal: ProposedViewSize,
    uiView: UITextView,
    context: Context
) -> CGSize? {
    let target = CGSize(
        width: proposal.width ?? UIView.layoutFittingCompressedSize.width,
        height: UIView.layoutFittingCompressedSize.height
    )
    return uiView.systemLayoutSizeFitting(
        target,
        withHorizontalFittingPriority: .required,
        verticalFittingPriority: .fittingSizeLevel
    )
}
```

**2. Content hugging / compression resistance.** When you can't or don't implement `sizeThatFits`, set the UIKit view's `setContentHuggingPriority(_:for:)` and `setContentCompressionResistancePriority(_:for:)` in `makeUIView` so it reports a meaningful intrinsic size that SwiftUI's layout can read.

**Rule:** For a view that should size to its content, implement `sizeThatFits` (iOS 16+) or raise hugging/compression priorities in `makeUIView`; for one that should fill the proposal, do nothing.

**Why:** SwiftUI can't infer a UIKit view's preferred size on its own. Without a size hint the wrapper accepts the full proposal, which is why wrapped labels/controls over- or under-size until you supply `sizeThatFits` or content-priority constraints.

---

## Summary Checklist

- [ ] View → `UIViewRepresentable`; whole screen/controller → `UIViewControllerRepresentable`
- [ ] Allocate + wire (delegate/target/one-time config) in `make…`; only push state in `update…`
- [ ] Delegates / data sources / target-action live on the `Coordinator` (a class), via `context.coordinator`
- [ ] State flows IN through `update…`; events flow OUT through the `Coordinator`'s bindings/closures
- [ ] No synchronous SwiftUI-state mutation inside `update…`; guard writes with a change check; defer with `async` if unavoidable
- [ ] Never set the wrapped view's `frame`/`bounds`/`center`/`transform`
- [ ] Force a refresh on selection change with `.id(selection)` when a representable shows the wrong item
- [ ] Observers / sessions / timers started in `make…` or the coordinator are stopped in `dismantle…`
- [ ] Self-sizing views report a size via `sizeThatFits` (iOS 16+) or content hugging/compression priorities
