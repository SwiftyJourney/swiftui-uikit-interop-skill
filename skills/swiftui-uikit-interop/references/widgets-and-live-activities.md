# Widgets and Live Activities

WidgetKit and ActivityKit render only SwiftUI — these surfaces are the lowest-risk way to introduce SwiftUI into a UIKit app, because they live in a separate extension process with no UIKit path.

## Table of Contents
- [SwiftUI is the Extension UI](#swiftui-is-the-extension-ui)
- [Widget Structure](#widget-structure)
- [Widget Families and Sizes](#widget-families-and-sizes)
- [Lock Screen and StandBy Widgets](#lock-screen-and-standby-widgets)
- [Sharing Data with the Host App](#sharing-data-with-the-host-app)
- [Live Activities](#live-activities)
- [Summary Checklist](#summary-checklist)

---

## SwiftUI is the Extension UI

A widget runs in a **separate extension target and process**, not in your app. You add it via File > New > Target > Widget Extension. The extension can import your app's models and controllers (add the shared `.swift` files to the extension's target membership), but its UI is declared independently in SwiftUI — there is no `UIViewController` here.

**Rule:** Treat the widget as a glanceable, non-scrolling snapshot, not a mini-app. The system renders a static timeline entry; you cannot rely on continuous UIKit-style updates, gestures, or `ScrollView` interaction. Interactivity is limited to `Link`, `Button`/`Toggle` backed by an `AppIntent`, and `widgetURL`.

**Why:** Engineers coming from UIKit reach for view controllers and live state. The widget is redrawn from a `TimelineEntry` value the system holds; anything not encoded in that entry will not appear.

---

## Widget Structure

A widget is four cooperating pieces: a `Widget`, a `WidgetConfiguration`, a `TimelineProvider` that vends `TimelineEntry` values, and a SwiftUI view that renders one entry.

```swift
struct DinnerEntry: TimelineEntry {
    let date: Date          // required by TimelineEntry
    let recipe: Recipe
    let dinnerDate: Date
}

struct Provider: TimelineProvider {
    // Redacted placeholder — must return instantly, sample data only.
    func placeholder(in context: Context) -> DinnerEntry { .sampleEntry }

    // Gallery preview vs. real widget — branch on context.isPreview.
    func getSnapshot(in context: Context, completion: @escaping (DinnerEntry) -> Void) {
        if context.isPreview { completion(.sampleEntry); return }
        Task { completion(await fetchEntry()) }
    }

    func getTimeline(in context: Context, completion: @escaping (Timeline<DinnerEntry>) -> Void) {
        Task {
            let entry = await fetchEntry()
            completion(Timeline(entries: [entry], policy: .after(entry.dinnerDate)))
        }
    }
}

struct DinnerWidget: Widget {
    let kind = "DinnerWidget"
    var body: some WidgetConfiguration {
        StaticConfiguration(kind: kind, provider: Provider()) { entry in
            DinnerWidgetEntryView(entry: entry)
        }
        .configurationDisplayName("Dinner Widget")
        .description("Shows the dish and time left until dinner.")
    }
}
```

**Rule:** `placeholder(in:)` has no completion handler — return a sample entry synchronously. In `getSnapshot`/`getTimeline`, fetch real data; since those callbacks are synchronous, wrap any `async` data fetch in a `Task { … }` and call the completion inside it.

**Why:** The placeholder feeds the redacted/skeleton state and gallery, so it must never block or show real data. Forgetting the `Task` wrapper makes `async` fetches impossible to await from the synchronous provider methods.

**Rule:** Choose the configuration by whether the widget is user-customizable. Use `StaticConfiguration` for a fixed widget; use `AppIntentConfiguration` (with a `TimelineProvider`-equivalent `AppIntentTimelineProvider`) when the user edits parameters via an `AppIntent` in the widget's edit mode.

**Why:** `AppIntentConfiguration` replaced the legacy `IntentConfiguration`/SiriKit-intent approach. Reaching for the old Intents UI is a common stale mistake.

### Timeline update policy

`Timeline(entries:policy:)` takes a `TimelineReloadPolicy`: `.atEnd` (reload after the last entry), `.after(_:)` (reload after a known date), or `.never`. To force a refresh from the **app** when underlying data changes, call `WidgetCenter.shared.reloadTimelines(ofKind:)`.

```swift
// In the host app (UIKit controller), after the user changes a setting:
import WidgetKit
WidgetCenter.shared.reloadTimelines(ofKind: "DinnerWidget")
```

**Rule:** Pick `.after(date)` when you know exactly when the content goes stale; otherwise the widget keeps showing old data until the next budgeted refresh. Match the `ofKind:` string to the widget's `kind`.

**Why:** The system meters timeline refreshes; a `.never`/`.atEnd` widget that depends on a user setting will look frozen unless the app explicitly reloads it.

### Container background

```swift
DinnerWidgetEntryView(entry: entry)
    .containerBackground(for: .widget) { RecipeImage(recipe: entry.recipe) }
```

**Rule:** From iOS 17+ use `.containerBackground(for: .widget)` instead of `.background()`, and remove Xcode's default `.containerBackground(.fill.tertiary, for: .widget)`. Add `.contentMarginsDisabled()` to the *configuration* (not the view) when content must reach the widget's edges.

**Why:** A widget without a declared container background is rejected on modern OSes; the default margins also inset edge-to-edge artwork unless disabled at the configuration level.

---

## Widget Families and Sizes

The widget's size is its `WidgetFamily`. Build a distinct SwiftUI subview per size and switch on the family from the environment — do not try to stretch one layout across all sizes.

```swift
struct DinnerWidgetEntryView: View {
    var entry: Provider.Entry
    @Environment(\.widgetFamily) private var family

    var body: some View {
        switch family {
        case .accessoryRectangular: AccessoryDinnerWidgetView(entry: entry)
        case .systemSmall:          SmallDinnerWidgetView(entry: entry)
        default:                    MediumDinnerWidgetView(entry: entry)
        }
    }
}
```

**Rule:** Declare which families the widget offers with `.supportedFamilies([...])` on the configuration; otherwise the system advertises *all* families and the user can add a size you never designed for.

```swift
StaticConfiguration(kind: kind, provider: Provider()) { entry in
    DinnerWidgetEntryView(entry: entry)
}
.supportedFamilies([.systemSmall, .systemMedium, .accessoryRectangular])
```

**Why:** `supportedFamilies` is the allow-list. The `@Environment(\.widgetFamily)` switch decides *how* to render; `supportedFamilies` decides *whether* a size is even offered. They must agree.

### Live-updating text and deep links

```swift
Text(entry.dinnerDate, style: .relative)   // self-updates without a timeline reload
Link(destination: RecipeController.recipeUrl) { RecipeImage(recipe: entry.recipe) }
```

**Rule:** Use `Text(date, style: .relative/.timer)` for countdowns — SwiftUI updates these in place, so you do **not** need a new timeline entry every second. Use `Link` for tappable sub-regions in medium/large widgets; a small widget is a single tap target and ignores inner `Link`s (use `widgetURL` instead).

**Why:** Driving a live countdown through timeline reloads would exhaust the refresh budget. And a `Link` placed in a `systemSmall` widget silently does nothing, which looks like a bug.

---

## Lock Screen and StandBy Widgets

Lock Screen and StandBy widgets use the **accessory** families: `.accessoryRectangular`, `.accessoryCircular`, and `.accessoryInline`. They share the same `Widget`/provider/entry as the Home Screen widget — you only add the accessory subviews and list the families in `supportedFamilies`.

```swift
struct AccessoryDinnerWidgetView: View {
    var entry: Provider.Entry
    var body: some View {
        VStack(alignment: .leading) {
            Text(entry.recipe.name).font(.headline).minimumScaleFactor(0.6)
            TimeUntilDinnerView(dinnerDate: entry.dinnerDate)
        }
        .containerBackground(.clear, for: .widget)   // still required, even when clear
    }
}
```

**Rule:** Accessory widgets must still declare a container background (use `.clear`), use system fonts, and apply `.minimumScaleFactor` because space is tight. Do not hand-tint colors — the system applies the rendering treatment.

**Why:** Accessory widgets are rendered in a desaturated/vibrant mode; custom colors are flattened, and a missing container background is rejected just like on the Home Screen.

### Rendering mode

The system renders accessory widgets in `vibrant` mode on the Lock Screen (and `fullColor`/`accented` for watch complications). Read it to adapt your layout:

```swift
@Environment(\.widgetRenderingMode) private var renderingMode   // iOS 16+
```

**Rule:** Branch on `widgetRenderingMode` when an image or fill needs different treatment between full-color and vibrant contexts. Don't assume your colors survive — in vibrant mode the system maps content to a monochrome, luminance-based appearance.

**Why:** A logo that reads fine in `fullColor` can vanish into the vibrant treatment; reading the mode lets you swap to a glyph or adjust opacity.

### Redacting private content

```swift
Text(entry.recipe.name).privacySensitive()
```

**Rule:** Mark only the genuinely private views with `.privacySensitive()`. When the user disables Lock Screen widget access (Face ID & Passcode settings), exactly those views are redacted while the rest stays visible.

**Why:** Lock Screen widgets show full content unredacted by default. Without `.privacySensitive()` your sensitive fields are exposed on a locked device; over-applying it redacts harmless content.

---

## Sharing Data with the Host App

The widget process cannot read the app's standard `UserDefaults` or sandbox. Share via an **App Group**.

1. Add the **App Groups** capability to *both* the app target and the widget extension, in the same container `group.<your-bundle-id>` (unique per team).
2. Replace `UserDefaults.standard` with the shared suite in code reachable from both targets.

```swift
static private let defaults = UserDefaults(suiteName: "group.com.yourteam.dinnerplan")!
```

**Rule:** Both targets must join the *same* App Group container, and any controller the widget reuses must read from `UserDefaults(suiteName:)` — not `.standard`. For larger assets, use the group's shared container URL, and ship smaller image variants in the extension's own asset catalog (widgets have a tight asset-size budget).

**Why:** If only the app joins the group, the widget reads an empty `UserDefaults` and silently shows sample/placeholder data. Reusing the same full-resolution app images can push the extension over its memory limit and blank the widget.

---

## Live Activities

Live Activities (ActivityKit, iOS 16.1+) show live data on the Lock Screen and in the Dynamic Island. Like widgets, the presentation is **SwiftUI-only** — and the configuration lives in the same widget extension.

You describe the data with a type conforming to `ActivityAttributes`. Static data are stored properties; the live data go in the required inner `ContentState`.

```swift
import ActivityKit

struct DeliveryAttributes: ActivityAttributes {
    public struct ContentState: Codable, Hashable {   // the dynamic, updatable part
        var driverName: String
        var estimatedDelivery: Date
    }
    var orderNumber: String                            // static for the activity's life
}
```

**Rule:** Put everything that changes over the activity's lifetime in `ContentState`; keep fixed facts as top-level stored properties. `ActivityAttributes` is `Encodable & Decodable`, and `ContentState` must be `Codable & Hashable`.

**Why:** Updates (`activity.update(...)`) carry a new `ContentState`, not new attributes. Misplacing a changing value as a top-level property means it can never update.

The presentation is an `ActivityConfiguration` — itself a `WidgetConfiguration`, declared in the widget bundle alongside your `Widget`s. Its initializer takes the Lock Screen `content` view and a `dynamicIsland` builder:

```swift
struct DeliveryLiveActivity: Widget {
    var body: some WidgetConfiguration {
        ActivityConfiguration(for: DeliveryAttributes.self) { context in
            // Lock Screen / banner presentation
            DeliveryLockScreenView(state: context.state)
        } dynamicIsland: { context in
            DynamicIsland {
                // Expanded — split across positioned regions
                DynamicIslandExpandedRegion(.leading)  { Label("Order", systemImage: "bag") }
                DynamicIslandExpandedRegion(.trailing) { Text(context.state.estimatedDelivery, style: .timer) }
                DynamicIslandExpandedRegion(.center)   { Text(context.state.driverName) }
                DynamicIslandExpandedRegion(.bottom)   { ProgressView() }
            } compactLeading: {
                Image(systemName: "bag")
            } compactTrailing: {
                Text(context.state.estimatedDelivery, style: .timer)
            } minimal: {
                Image(systemName: "bag")
            }
            .widgetURL(URL(string: "myapp://order")!)
            .keylineTint(.orange)
        }
    }
}
```

**Rule:** A `DynamicIsland` must supply all four presentations — `expanded`, `compactLeading`, `compactTrailing`, `minimal`. Build the expanded layout from `DynamicIslandExpandedRegion(_:)` with positions (`.leading`, `.trailing`, `.center`, `.bottom`); the compact and minimal closures return small single views. Read live data via `context.state` (the `ContentState`).

**Why:** The system picks the presentation by available space — minimal when another activity shares the island, compact when alone, expanded on long-press. Omitting any branch leaves that state blank. Apple's `ActivityConfiguration` is `@MainActor`, so its view builders run main-actor isolated.

**Rule:** Use `.widgetURL(_:)` on the `DynamicIsland` (and `Link`/`widgetURL` in the Lock Screen view) for deep links, and `.keylineTint(_:)` for the island's border tint. Starting, updating, and ending the activity is done from the **app** with `Activity.request`/`update`/`end` — the extension only declares the UI.

**Why:** The widget extension renders the activity but never owns its lifecycle; the lifecycle calls (including push-token updates for remote updates) belong in the host app.

---

## Summary Checklist

- [ ] Extension UI is SwiftUI-only (no UIKit); the widget runs in a separate process
- [ ] Widget = `Widget` + `StaticConfiguration`/`AppIntentConfiguration` + `TimelineProvider` + `TimelineEntry` + entry view
- [ ] `placeholder` returns sample data synchronously; `getSnapshot`/`getTimeline` wrap async fetches in a `Task`
- [ ] Timeline uses an explicit reload `policy`; app calls `WidgetCenter.shared.reloadTimelines(ofKind:)` when data changes
- [ ] `.containerBackground(for: .widget)` declared (required iOS 17+); `.contentMarginsDisabled()` on the configuration for edge-to-edge
- [ ] Layout branches on `@Environment(\.widgetFamily)`; offered sizes listed in `.supportedFamilies([...])`
- [ ] Live countdowns use `Text(date, style: .relative/.timer)`, not per-second timeline reloads
- [ ] Accessory families (`.accessoryRectangular`/`.accessoryCircular`/`.accessoryInline`) handled for Lock Screen / StandBy, with a (possibly `.clear`) container background
- [ ] Vibrant rendering accounted for via `@Environment(\.widgetRenderingMode)`; private fields marked `.privacySensitive()`
- [ ] Host app and extension share an App Group; controllers read `UserDefaults(suiteName:)`, not `.standard`
- [ ] Live Activity: `ActivityAttributes` with dynamic data in `ContentState`; `ActivityConfiguration(for:content:dynamicIsland:)` provides Lock Screen + all four `DynamicIsland` presentations; lifecycle driven from the app
