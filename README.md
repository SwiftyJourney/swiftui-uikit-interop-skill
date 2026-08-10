# SwiftUI ⇄ UIKit Interop Agent Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Agent Skills](https://img.shields.io/badge/Agent-Skills-blue)](https://agentskills.io)

A Claude Code skill for the **boundary between SwiftUI and UIKit** — embedding SwiftUI in a UIKit app, wrapping UIKit views/controllers for use in SwiftUI, passing data across the divide, and migrating a UIKit app to the SwiftUI lifecycle.

## Who is this for?

iOS developers integrating the two frameworks in a real codebase:

- Showing or embedding a SwiftUI screen from UIKit (`UIHostingController`)
- Putting SwiftUI inside `UICollectionView`/`UITableView` cells (`UIHostingConfiguration`)
- Wrapping a UIKit view or view controller for SwiftUI (`UIViewRepresentable` / `UIViewControllerRepresentable` + `Coordinator`)
- Passing data and events across the boundary (init params, `@Binding`, closures, environment/trait forwarding)
- Fixing hosting-controller sizing and Auto Layout conflicts
- Migrating a UIKit `AppDelegate`/`SceneDelegate` app incrementally to the SwiftUI `App` lifecycle
- Building SwiftUI widgets and Live Activities

## Installation

Install via [skills.sh](https://skills.sh):

```bash
npx skills add SwiftyJourney/swiftui-uikit-interop-skill
```

## Compatible Agents

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [Cursor](https://cursor.sh)
- [GitHub Copilot](https://github.com/features/copilot)
- [Windsurf](https://codeium.com/windsurf)
- Any agent supporting the `skills/` convention

## What the Skill Covers

| Direction | Tools |
|---|---|
| SwiftUI **in** UIKit | `UIHostingController` (present, child-embed, subclass, sizing), `UIHostingConfiguration` cells |
| UIKit **in** SwiftUI | `UIViewRepresentable`, `UIViewControllerRepresentable`, the `Coordinator` pattern |
| Across the boundary | init params, `@Binding`, closures, environment/trait forwarding, observation |
| Extensions | SwiftUI in WidgetKit widgets and Live Activities |
| Migration | UIKit lifecycle → SwiftUI `App` lifecycle, incrementally |

## Skill File Structure

```
skills/swiftui-uikit-interop/         # the skill — this is what ships
├── SKILL.md                        # Hub: behavior contract, diagnostic table, reference router
└── references/
    ├── hosting-controller.md             # UIHostingController: present, child-embed, subclass, sizing
    ├── hosting-configuration.md          # UIHostingConfiguration for collection/table cells (iOS 16+)
    ├── representables.md                 # UIViewRepresentable, UIViewControllerRepresentable, Coordinator
    ├── passing-data-across-the-boundary.md  # init params, @Binding, closures, environment/trait forwarding
    ├── widgets-and-live-activities.md    # SwiftUI in WidgetKit widgets and Live Activities
    └── lifecycle-migration.md            # UIKit AppDelegate/SceneDelegate → SwiftUI App lifecycle
evals/                              # Trigger eval queries + output-quality tests (repo-only)
.claude-plugin/                     # plugin + marketplace manifests (repo-only)
```

## Related Skills

- [SwiftUI Expert](https://github.com/SwiftyJourney/swiftui-expert-skill) — SwiftUI view code: state, composition, performance, animations, accessibility
- [iOS Architecture Expert](https://github.com/SwiftyJourney/ios-architecture-expert-skill) — Clean modular architecture: composition root, protocol boundaries, generic presenters, Swift 6 concurrency
- [Requirements Engineering](https://github.com/SwiftyJourney/requirements-engineering-skill) — Turn vague requirements into testable specs: BDD, use cases, contracts, diagrams
- [Swift Language Expert](https://github.com/SwiftyJourney/swift-language-expert-skill) — Non-obvious Swift language & standard-library techniques
- [Swift Testing Expert](https://github.com/SwiftyJourney/swift-testing-expert-skill) — Swift Testing syntax, XCTest migration, test doubles, deterministic async tests

## Credits

- **Natalia Panferova (Nil Coalescing)** — "Integrating SwiftUI into UIKit Apps", which informed the interop patterns distilled here
- **Apple** — SwiftUI / UIKit documentation, WWDC sessions, and Human Interface Guidelines

## License

MIT — see [LICENSE](LICENSE).
