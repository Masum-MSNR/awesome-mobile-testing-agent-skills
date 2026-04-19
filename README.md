# Awesome Mobile Testing Agent Skills

[![Agent Skills](https://img.shields.io/badge/Agent-Skills-blue?style=flat&logo=github)](https://agentskills.io)
[![Testing](https://img.shields.io/badge/Focus-Testing-brightgreen?style=flat)](#)
[![Cross-Platform](https://img.shields.io/badge/Cross--Platform-iOS%20%7C%20Android%20%7C%20Flutter%20%7C%20RN%20%7C%20KMP-orange?style=flat)](#)
[![License: MIT](https://img.shields.io/badge/Code-MIT-green?style=flat)](LICENSE-CODE)
[![License: CC BY 4.0](https://img.shields.io/badge/Docs-CC%20BY%204.0-lightgrey?style=flat)](LICENSE-DOCS)

A collection of **20 framework-agnostic agent skills** that teach AI coding assistants (GitHub Copilot, Claude, Gemini, Cursor, etc.) how to design, write, and maintain high-signal tests for mobile applications — across Android (Kotlin/Java), iOS (Swift), Flutter (Dart), React Native (TypeScript), and Kotlin Multiplatform.

Drop the `.github/skills/` folder into your project and your agent automatically follows a disciplined testing pyramid, reduces flake, measures coverage honestly, and ships changes that survive CI and device farms.

> Learn more about the Agent Skills standard at [agentskills.io](https://agentskills.io).

---

## Why use this

- **Framework-agnostic** — concepts apply to any mobile stack; examples span Kotlin, Swift, Dart, and TypeScript side by side.
- **Pyramid-first** — bias toward fast, deterministic unit and integration tests with E2E used surgically.
- **Flake-aware** — explicit guidance for root-causing and fixing flaky tests instead of blindly retrying.
- **Device-farm ready** — Firebase Test Lab, AWS Device Farm, BrowserStack, Sauce Labs covered with matrix design.
- **CI-realistic** — sharding, caching, artifacts, coverage upload, and cost tradeoffs are first-class concerns.
- **Actionable checklists** — every skill ends with a verification checklist the agent can self-audit against.

---

## How it works

The `Agent.md` file is the foundation. Every AI agent reads it first to understand your testing conventions. Individual skills layer on top for specific tasks.

```text
       ┌───────────────────────────────────────────┐
       │                  Agent.md                 │
       │     (read by all AI agents implicitly)    │
       └─────────────────────┬─────────────────────┘
                             │
   ┌────────────┬────────────┼────────────┬────────────┐
   ▼            ▼            ▼            ▼            ▼
┌──────┐   ┌───────────┐ ┌───────┐   ┌───────────┐ ┌────────────┐
│ unit │   │integration│ │  ui   │   │    e2e    │ │ automation │
├──────┤   ├───────────┤ ├───────┤   ├───────────┤ ├────────────┤
│unit  │   │contract   │ │ui     │   │strategy   │ │strategy    │
│mocks │   │database   │ │snap   │   │maestro    │ │flake       │
│pbt   │   │integration│ │a11y   │   │farms      │ │parallel    │
│bldrs │   │           │ │       │   │           │ │            │
└──────┘   └───────────┘ └───────┘   └───────────┘ └────────────┘
                                    │
                      ┌─────────────┴─────────────┐
                      ▼                           ▼
               ┌──────────────┐            ┌──────────────┐
               │ performance  │            │ reports & CI │
               ├──────────────┤            ├──────────────┤
               │regression    │            │coverage      │
               │load          │            │ci matrix     │
               └──────────────┘            └──────────────┘
```

---

## Available Skills

All skills live in `.github/skills/<category>/<skill-name>/SKILL.md`.

### Unit

| Skill | What it covers |
|-------|----------------|
| [Mobile Unit Testing](.github/skills/unit/mobile-unit-testing/SKILL.md) | Structure, test doubles, AAA pattern across Kotlin, Swift, Dart, TS |
| [Mocking Strategies](.github/skills/unit/mocking-strategies/SKILL.md) | MockK, Mockito, mocktail, ts-jest, Swift manual doubles — when to use each |
| [Property-Based Testing](.github/skills/unit/property-based-testing/SKILL.md) | kotest-property, SwiftCheck, glados, fast-check |
| [Test Data Builders](.github/skills/unit/test-data-builders/SKILL.md) | Builders, fixtures, object mothers, in-memory factories |

### Integration

| Skill | What it covers |
|-------|----------------|
| [API Contract Testing](.github/skills/integration/api-contract-testing/SKILL.md) | Pact consumer-driven contracts for mobile clients |
| [Database Testing](.github/skills/integration/database-testing/SKILL.md) | In-memory stores, Room, SQLite, SQLDelight, Drift test harnesses |
| [Integration Testing](.github/skills/integration/integration-testing/SKILL.md) | Testing boundaries (repo → network → DB) without UI |

### UI

| Skill | What it covers |
|-------|----------------|
| [UI Testing Patterns](.github/skills/ui/ui-testing-patterns/SKILL.md) | Espresso, XCUITest, flutter_test, Detox, Maestro compared |
| [Snapshot Testing](.github/skills/ui/snapshot-testing/SKILL.md) | Paparazzi, swift-snapshot-testing, golden_toolkit, RN snapshots |
| [Accessibility Testing](.github/skills/ui/accessibility-testing/SKILL.md) | Automated a11y scanners and manual heuristics |

### End-to-End

| Skill | What it covers |
|-------|----------------|
| [E2E Testing Strategy](.github/skills/e2e/e2e-testing-strategy/SKILL.md) | When E2E pays off, flake budgets, smoke vs regression |
| [Maestro Flows](.github/skills/e2e/maestro-flows/SKILL.md) | Maestro YAML flows, CI setup, parallelization |
| [Device Farms](.github/skills/e2e/device-farms/SKILL.md) | Firebase Test Lab, AWS Device Farm, BrowserStack, Sauce Labs |

### Automation

| Skill | What it covers |
|-------|----------------|
| [Test Automation Strategy](.github/skills/automation/test-automation-strategy/SKILL.md) | Scoping, ownership, quality metrics, ROI |
| [Flaky Test Reduction](.github/skills/automation/flaky-test-reduction/SKILL.md) | Root causes, retries, isolation, time/network mocking |
| [Parallel Test Execution](.github/skills/automation/parallel-test-execution/SKILL.md) | Sharding, orchestration, cost tradeoffs |

### Performance

| Skill | What it covers |
|-------|----------------|
| [Performance Regression Testing](.github/skills/performance/performance-regression-testing/SKILL.md) | Baselines, microbenchmarks, startup and frame-time checks |
| [Load Testing from Mobile Perspective](.github/skills/performance/load-testing-backend-from-mobile-perspective/SKILL.md) | Throttled networks, realistic conditions, backend load from clients |

### Reports & CI

| Skill | What it covers |
|-------|----------------|
| [Coverage Measurement](.github/skills/reports_and_ci/coverage-measurement/SKILL.md) | JaCoCo, llvm-cov, lcov, Codecov, honest coverage goals |
| [Testing in CI](.github/skills/reports_and_ci/testing-in-ci/SKILL.md) | Matrix design, caching, sharding, artifacts, required checks |

---

## Cross-references

This repo is framework-agnostic. For stack-specific testing depth, pair these skills with:

- **Android (Kotlin):** `awesome-kotlin-android-agent-skills` — Espresso, Robolectric, JUnit5, MockK, Paparazzi.
- **Android (Java):** `awesome-java-android-agent-skills` — JUnit4, Mockito, Espresso.
- **iOS (Swift):** `awesome-ios-agent-skills` — XCTest, XCUITest, swift-snapshot-testing.
- **Flutter:** `awesome-flutter-agent-skills` — `flutter_test`, `mocktail`, `golden_toolkit`, `integration_test`.
- **React Native:** `awesome-react-native-agent-skills` — Jest, React Native Testing Library, Detox.
- **Kotlin Multiplatform:** `awesome-kotlin-multiplatform-agent-skills` — kotlin.test, Kotest, shared test sources.
- **Mobile at large:** `awesome-mobile-agent-skills` — release, performance, security, accessibility, observability siblings.

---

## Quick Start

1. **Copy** the `.github/skills/` folder and `Agent.md` to your project root.
2. **Verify** the structure:
   ```text
   my-mobile-project/
   ├── Agent.md
   ├── .github/
   │   └── skills/
   │       ├── unit/
   │       ├── integration/
   │       ├── ui/
   │       ├── e2e/
   │       ├── automation/
   │       ├── performance/
   │       └── reports_and_ci/
   └── ...
   ```
3. **Reload** your editor (Copilot and similar extensions may need a window reload to index new skills).

Then ask your agent naturally:

> "Write unit tests for the `CheckoutUseCase` with deterministic time and mocked payment gateway."
> "Set up a Maestro smoke flow for login and run it on Firebase Test Lab from CI."
> "Why is this Espresso test flaky?"

The agent picks the right skill automatically.

---

## Other Environments

- **Claude:** copy or symlink `.github/skills` to `.claude/skills/`.
- **OpenCode:** supports `.opencode/skill/` and `.claude/skills/`. Global skills go in `~/.config/opencode/skill/`.

---

## Adding Custom Skills

Create a folder in `.github/skills/` with a `SKILL.md` containing the required frontmatter:

```markdown
---
name: my-custom-skill
description: What this skill does
---
# Instructions
...
```

---

## License

Dual-licensed:

- **Code** (snippets, configs, scripts) — [MIT](LICENSE-CODE)
- **Documentation** (SKILL.md, README, Agent.md) — [CC BY 4.0](LICENSE-DOCS)

See [LICENSE](LICENSE) for details.
