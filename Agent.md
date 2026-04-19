# AGENTS Guidelines for This Repository — Mobile Testing

This repository contains framework-agnostic agent skills for **testing mobile applications**. When working on mobile testing tasks interactively with an AI coding agent, follow the guidelines below so tests stay fast, deterministic, meaningful, and cheap to run in CI.

## 1. Scope & Platforms
- **Stacks covered:** Android (Kotlin, Java), iOS (Swift), Flutter (Dart), React Native (TypeScript), Kotlin Multiplatform.
- **Test layers covered:** unit, integration, UI component, end-to-end, performance regression, contract, accessibility, snapshot.
- **Non-goals:** stack-specific architecture or feature guidance — defer to the per-stack repositories listed in `README.md`.

## 2. Test Pyramid
Write tests in roughly this proportion, not the reverse:
- **~70% unit** — pure logic, view-models, reducers, mappers, use cases. Millisecond-fast, hermetic, no Android/iOS runtime.
- **~20% integration** — repository + DB + serialization + network boundaries using fakes or in-memory doubles. Still no real device where avoidable.
- **~10% UI / E2E** — a thin layer of smoke and critical-path flows on real UI (Espresso, XCUITest, `flutter_test`/`integration_test`, Detox, Maestro).
- A test is only valuable if it can fail for a reason the team will act on. Delete tests that only fail when unrelated code changes.

## 3. Deterministic Test Design
Non-determinism is the single largest source of wasted CI time. Every test must:
- **Control time.** Inject a `Clock` / `TimeProvider` / `Date` factory; never call `System.currentTimeMillis()`, `Date()`, `DateTime.now()`, or `Date.now()` directly in production code paths under test.
- **Control randomness.** Inject seeded RNGs; forbid `Random()` defaults in tested code.
- **Control concurrency.** Use test dispatchers / schedulers (`TestDispatcher`, `TestScheduler`, `fakeAsync`, `jest.useFakeTimers`, `@MainActor` test helpers).
- **Control I/O.** No real network, no real filesystem outside a temp dir, no real keychain/keystore. Use fakes or in-memory stores.
- **Avoid shared mutable state.** Each test owns its setup and teardown; do not rely on execution order.

## 4. Test Doubles & Mocking
- **Fakes first, mocks second.** A hand-written fake that implements the real interface is usually clearer and more durable than a mocked one.
- **Library defaults per stack:** MockK (Kotlin), Mockito (Java), XCTest doubles or Cuckoo/Mockingbird (Swift), `mocktail` (Dart), `jest.mock` / `ts-jest` (TS/RN).
- **Do not mock what you do not own** — wrap third-party SDKs behind a seam first, then fake the seam.
- **Avoid `verify` overuse.** Prefer assertions on outputs and state; verify interactions only when the interaction *is* the behavior.

## 5. Device Farms
Use device farms for breadth, not depth. Keep farm runs to smoke and critical regression suites; keep iteration-speed tests on local JVM / simulator / host.
- **Firebase Test Lab** — Android physical + virtual devices; integrates with `gcloud firebase test` and GitHub Actions. Good default for Android OSS budgets.
- **AWS Device Farm** — Android + iOS; supports Appium, Espresso, XCUITest, `flutter drive`; pay-per-minute.
- **BrowserStack App Live / App Automate** — wide device coverage, good for iOS; integrates with Maestro, Detox, Appium.
- **Sauce Labs Real Device Cloud** — enterprise-friendly reporting, TestObject heritage; Appium, XCUITest, Espresso.
- Define a **device matrix policy**: minimum OS, latest OS, one low-end device, one foldable/tablet if relevant. Do not test every device for every PR.

## 6. Snapshot Testing
- **Purpose:** catch unintended visual or structural diffs, not to replace logic tests.
- **Tools:** Paparazzi / Roborazzi (Android Compose + Views), `swift-snapshot-testing` (iOS), `golden_toolkit` / flutter goldens (Flutter), `jest`/`react-test-renderer` + `react-native-testing-library` (RN).
- **Policy:**
  - Pin fonts, locale, and density; render off-device where possible (JVM renderer) to avoid emulator skew.
  - Commit golden images; review diffs in PRs the same way you review code.
  - Never auto-approve mass golden updates — require human diff review.

## 7. Accessibility Testing
- **Automated scanners:** Accessibility Test Framework / Espresso `AccessibilityChecks` (Android), `XCTest` accessibility audits (`performAccessibilityAudit`, iOS 17+), Flutter `expectLater(tester, meetsGuideline(...))`, RN `jest-axe` adaptations.
- **Manual heuristics:** TalkBack / VoiceOver sweeps for critical flows, dynamic text scaling, color-contrast spot checks, keyboard/switch control on iPadOS/ChromeOS.
- Accessibility issues are **bugs**, not polish. Fail the build on new a11y violations in changed surfaces.

## 8. Contract Testing
- Mobile clients are consumers; backend services are providers. Use **Pact** (or equivalent) to encode the consumer's expectations as pact files and publish to a broker.
- Write provider-verification in the backend repo. The mobile side owns the consumer pact tests.
- Contract tests replace broad "integration with staging" smoke checks and run in milliseconds per interaction.

## 9. Performance Regression Baselines
- **Startup:** measure cold start with Macrobenchmark (Android) and `os_signpost` / `XCTMetric` (iOS). Store a baseline per device class.
- **Frame time / jank:** Macrobenchmark `FrameTimingMetric`, Flutter `timeline`, iOS `MetricKit`, RN `Perf Monitor` / `react-native-performance`.
- **Binary size:** track APK/AAB and IPA size per release; fail PRs exceeding a configurable budget.
- Fail a PR only when the regression exceeds a noise threshold measured on the same device class over N runs; single-run comparisons are meaningless.

## 10. CI Discipline
- **Matrix sparingly.** OS × API level × architecture grows fast; cap it. Cover minimums and latest; rotate mid versions nightly.
- **Cache intelligently.** Gradle, CocoaPods, pub, Yarn/pnpm caches keyed by lockfiles.
- **Shard big suites.** Split by class or test duration history; publish per-shard JUnit XML.
- **Artifacts:** upload screenshots, videos, logcat / os_log, and HTML coverage for every failure.
- **Required checks:** unit + integration on every PR; UI / device-farm on merge queue or nightly.

## 11. Coverage
- Track coverage as a **trend**, not a gate number plucked from the air. Common tools: JaCoCo (JVM), llvm-cov / `xcrun xccov` (iOS), `flutter test --coverage` (lcov), Jest `--coverage` (RN).
- Honest rule: coverage of tested *behavior*, not tested *lines*. 100% line coverage with no assertions is worthless.

## 12. External Documentation
- Android testing guides: https://developer.android.com/training/testing
- iOS / XCTest: https://developer.apple.com/documentation/xctest
- Flutter testing: https://docs.flutter.dev/testing
- React Native testing: https://reactnative.dev/docs/testing-overview
- Pact: https://docs.pact.io
- Maestro: https://maestro.mobile.dev

## 13. Skill Directory Recap

| Skill Folder        | Purpose                                                            |
| ------------------- | ------------------------------------------------------------------ |
| `unit/`             | Unit tests, mocking, property-based testing, builders.             |
| `integration/`      | Contract, database, and non-UI integration testing.                |
| `ui/`               | UI component testing, snapshots, accessibility.                    |
| `e2e/`              | E2E strategy, Maestro flows, device farms.                         |
| `automation/`       | Strategy, flake reduction, parallel execution.                     |
| `performance/`      | Regression baselines, load testing from the mobile perspective.    |
| `reports_and_ci/`   | Coverage measurement and CI matrix / sharding design.              |

---

Following these practices keeps the test suite **fast, trustworthy, and cheap**. When in doubt, defer to the specific skill files under `.github/skills/` for task-specific depth.

*Note to developers: update this file whenever the team changes testing tools, device-farm vendors, or coverage policies.*
