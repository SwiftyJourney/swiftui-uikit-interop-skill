# UIHostingConfiguration — SwiftUI in Cells

Hosting SwiftUI content inside `UICollectionViewCell` / `UITableViewCell` with `UIHostingConfiguration` (iOS 16+).

## Table of Contents
- [Why Not a Hosting Controller Per Cell](#why-not-a-hosting-controller-per-cell)
- [Basic UIHostingConfiguration](#basic-uihostingconfiguration)
- [Cell Margins and Background](#cell-margins-and-background)
- [Self-Sizing Cells](#self-sizing-cells)
- [Managing Interactions and Selection](#managing-interactions-and-selection)
- [Summary Checklist](#summary-checklist)

---

### Why Not a Hosting Controller Per Cell

`UIHostingConfiguration<Content, Background>` (iOS 16+) is a `UIContentConfiguration` you assign to a cell's `contentConfiguration`. It is the purpose-built bridge for SwiftUI-in-cells — reach for it instead of stuffing a `UIHostingController` into each cell's `contentView`.

**Rule:** Use `UIHostingConfiguration` for cell content; do not embed one `UIHostingController` per cell.

**Why:** A hosting controller is a full view controller. One per cell means you must add/remove it as a child controller on every reuse, manage `willMove`/`didMove` and the appearance callbacks, and pay that overhead during fast scrolling. `UIHostingConfiguration` carries **no view controller** — it plugs straight into the cell-configuration system, so reuse, self-sizing, and list bridging are handled for you.

**The trade-off (know the boundary):** Because there is no controller, the controller-only SwiftUI surface is unavailable inside the configuration. Most importantly **`UIViewControllerRepresentable` does not work inside `UIHostingConfiguration`** — anything that needs a host VC (a representable wrapping `UIImagePickerController`, `SFSafariViewController`, an `AVPlayerViewController`, etc.) cannot live in the cell content. If a cell genuinely needs a representable-backed VC, that is the one case where you fall back to a hosting controller (or present it from the owning VC instead).

---

### Basic UIHostingConfiguration

The initializer takes a `@ViewBuilder` closure, so you write SwiftUI directly. It is generic over both the content and the background view.

```swift
// In the cell registration handler — import SwiftUI in the file.
let registration = UICollectionView.CellRegistration<UICollectionViewListCell, Activity> {
    cell, indexPath, activity in
    cell.contentConfiguration = UIHostingConfiguration {
        ActivityCellView(activity: activity)   // a plain SwiftUI View
    }
}
```

**Rule:** Build the configuration inside the cell registration (or a `configurationUpdateHandler`), and `import SwiftUI` in the file even when it is otherwise pure UIKit.

**Why:** `UIHostingConfiguration` is declared in the SwiftUI module, not UIKit — a UIKit-only view controller file will not see the type until you import SwiftUI. Building it inside the registration gives each cell a fresh configuration value for its current item; the same code works unchanged for a `UITableViewCell`.

```swift
// BAD — a view-controller per cell, fighting reuse and lifecycle:
let host = UIHostingController(rootView: ActivityCellView(activity: activity))
addChild(host)
cell.contentView.addSubview(host.view)   // pin constraints, didMove(toParent:)...

// GOOD — no controller, reuse-friendly:
cell.contentConfiguration = UIHostingConfiguration {
    ActivityCellView(activity: activity)
}
```

You can inline the SwiftUI hierarchy in the closure, but a named `View` struct previews independently and keeps the registration readable.

---

### Cell Margins and Background

By default the SwiftUI content is inset to the **UIKit cell's layout margins**, and the SwiftUI content extends only as far as its own bounds. Two configuration-level modifiers reshape that — and the distinction matters:

```swift
cell.contentConfiguration = UIHostingConfiguration {
    ActivityCellView(activity: activity)
}
.margins(.horizontal, 10)          // replace default content insets on chosen edges
.background(backgroundColor.opacity(0.2))   // fills the WHOLE cell, margins included
```

**Rule:** Use `.margins(_:_:)` to replace the default content insets per edge; use `.background(_:)` on the *configuration* (not on the inner view) when the fill must reach the cell edges.

**Why — margins:** `.margins(_:_:)` overrides the system layout-margin inset for the edges you name and leaves the others at their defaults — e.g. `.margins(.horizontal, 10)` re-insets only leading/trailing. To let SwiftUI content run edge-to-edge, set the relevant edges to `0`; do not try to "cancel" the inset with negative padding inside the SwiftUI view. You can also target a single edge or pass `.all`.

**Why — background placement:** `.background(_:)` **on the `UIHostingConfiguration`** paints the cell's full background area, *including* the margin region. A `.background(...)` applied *inside* the SwiftUI content only fills that view's bounds (inside the margins). These produce visibly different results — choose deliberately:

```swift
// Fills the entire cell, edge to edge (margins included):
UIHostingConfiguration { ActivityCellView(activity: activity) }
    .background(Color.mint.opacity(0.2))

// Fills only the SwiftUI content area (inset by the margins):
UIHostingConfiguration {
    ActivityCellView(activity: activity)
        .background(Color.mint.opacity(0.2))   // different visual result
}
```

The configuration `.background` accepts any `ShapeStyle` (a `Color`, gradient, material) or a `@ViewBuilder` via `.background(content:)`. Note these are `Color`/`ShapeStyle` from SwiftUI, so store cell colors as `[Color]`, not `UIColor`.

---

### Self-Sizing Cells

`UIHostingConfiguration` reports the **intrinsic size of its SwiftUI content** to the cell. That only turns into a correctly-sized cell if the surrounding layout is told to size itself from the content.

**Rule:** Pair `UIHostingConfiguration` with a self-sizing layout — a list compositional layout (`UICollectionViewCompositionalLayout.list(using:)`) or, for `UITableView`, automatic dimension. Do not hardcode `itemSize`/`rowHeight`.

**Why:** A fixed `itemSize` or `rowHeight` clips or stretches the SwiftUI content regardless of what it measured. The configuration measures the SwiftUI layout (which changes with Dynamic Type, line wrapping, conditional subviews); the cell can only honor that measurement when the layout uses estimated/automatic sizing. List compositional layouts and `UITableView` self-sizing already do this, which is why a list section "just works".

```swift
// GOOD — list layout drives self-sizing from the SwiftUI content:
let layout = UICollectionViewCompositionalLayout.list(
    using: UICollectionLayoutListConfiguration(appearance: .plain)
)

// BAD — a fixed estimated/exact size fights the content's measured height:
config.itemSize = CGSize(width: view.bounds.width, height: 80)
```

Two corollaries:
- Keep layout stable across state changes so heights do not jump — e.g. reserve space for an optional accessory by toggling `.opacity(...)` rather than conditionally inserting/removing the view with an `if`.
- Avoid `.minSize()` with **no arguments** — that overload is **deprecated**. Use `.minSize(width:height:)` (either argument may be `nil`) when you need a floor; otherwise let the content size itself.

---

### Managing Interactions and Selection

The sharp edge of SwiftUI-in-cells is **ownership of a tap**. SwiftUI controls inside the configuration and UIKit cell-level gestures are two separate systems, and naively wiring both leads to double-handled actions.

**Rule:** Let SwiftUI own interactions *within* the cell content (buttons, toggles, in-cell taps); let UIKit own *cell-level* selection. Do not also handle a tap on an interactive SwiftUI control through `didSelectItemAt`.

**Why:** A SwiftUI `Button` inside the configuration consumes its own touches — but the cell's selection machinery (and any `didSelectItemAt`) can still fire for taps elsewhere in the cell. If a control's action and the cell's selection both trigger, the user gets one tap handled twice. Decide per cell whether the row is "selectable as a whole" *or* "a container of independent controls," and only enable the matching path (e.g. don't make the cell selectable if its only interactions are inner buttons).

**List interactions are bridged automatically.** When the configuration is used in a *list* layout, certain SwiftUI list modifiers applied to the content are bridged to native UIKit behavior — you do **not** reimplement them in UIKit:

```swift
cell.contentConfiguration = UIHostingConfiguration {
    ActivityCellView(activity: activity)
        .swipeActions(edge: .trailing) {              // bridged to native cell swipe
            Button(role: .destructive) { [weak self] in
                self?.delete(activity: activity)
            } label: {
                Label("Delete", systemImage: "trash")
                    .labelStyle(.iconOnly)            // text stays for VoiceOver
            }
        }
}
```

**Gotchas in this area:**
- `swipeActions` and `alignmentGuide(.listRowSeparatorLeading/.Trailing)` only bridge in a **list** layout — they do nothing in a plain grid/compositional non-list section.
- Apply `.alignmentGuide(.listRowSeparatorLeading)` **before** `.padding(...)`, or the separator aligns to the padded edge instead of the text.
- For SwiftUI controls to reflect mutations, the model they read must be observable — a value-type `struct` snapshot won't update the live cell. Make it an `@Observable` reference type (or otherwise observable) so a toggle inside the cell re-renders.
- To restyle on **cell** state (selected, highlighted, swiped), build the configuration inside a `configurationUpdateHandler` and read the `UICellConfigurationState` passed in (e.g. `state.isSwiped`) — rebuild a fresh configuration per state rather than mutating the live SwiftUI tree from UIKit.

```swift
cell.configurationUpdateHandler = { cell, state in
    cell.contentConfiguration = UIHostingConfiguration {
        ActivityCellView(activity: activity)
    }
    .background(backgroundColor.opacity(state.isSwiped ? 0.3 : 0.2))
}
```

---

## Summary Checklist

- [ ] Use `UIHostingConfiguration` (iOS 16+), not a `UIHostingController` per cell — unless the cell needs a `UIViewControllerRepresentable`, which the configuration cannot host.
- [ ] `import SwiftUI` in the (otherwise UIKit) cell file; build the configuration in the cell registration or update handler.
- [ ] `.margins(_:_:)` replaces default content insets per edge (set to `0` for edge-to-edge); the unset edges keep their defaults.
- [ ] `.background(_:)` on the *configuration* fills the whole cell; on the *inner view* it fills only the content area — pick deliberately. Store colors as `Color`.
- [ ] Layout is self-sizing (list compositional layout / `UITableView` automatic) — no hardcoded `itemSize`/`rowHeight`; avoid the deprecated no-arg `.minSize()`.
- [ ] Keep layout stable across state (toggle `.opacity`, don't insert/remove) so self-sized heights don't jump.
- [ ] Interaction ownership is explicit: SwiftUI controls inside vs. UIKit cell selection — no double-handled taps.
- [ ] `swipeActions` / list-separator alignment only bridge in a **list** layout; the model is `@Observable` so in-cell mutations re-render.
- [ ] Restyle on cell state via `configurationUpdateHandler` + `UICellConfigurationState`, rebuilding the configuration.
