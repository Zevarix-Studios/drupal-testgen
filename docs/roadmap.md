# TestGen roadmap

Status: planned capabilities, not a release schedule or statement of implemented support.

## Current focus: v0.1

The [v0.1 plan (#7)](https://github.com/Zevarix-Studios/drupal-testgen/issues/7), [MVP scope](mvp.md), and [architecture](architecture.md) own the first release. Repository governance (#26) and toolchain bootstrap (#8) are complete. Next implementation gate: #9 (normalized model). Complete #19 before expanding product scope. Public research under #31 may start earlier without introducing a new MVP dependency.

## Post-v0.1 initiatives

| Gate | Workstream | Dependency |
| --- | --- | --- |
| Research | [#31 — Qualify upstream fixture reuse](https://github.com/Zevarix-Studios/drupal-testgen/issues/31) | Research now; no product implementation before #19 |
| Foundation extension | [#32 — Core widgets, media and references](https://github.com/Zevarix-Studios/drupal-testgen/issues/32) | #19, reviewed #31 decision |
| Complex placements | [#33 — Paragraphs and revision references](https://github.com/Zevarix-Studios/drupal-testgen/issues/33) | #32 |
| Site composition | [#34 — Blocks and menus](https://github.com/Zevarix-Studios/drupal-testgen/issues/34) | #32 |
| Backend tests | [#35 — PHPUnit Kernel/Functional](https://github.com/Zevarix-Studios/drupal-testgen/issues/35) | #32 |
| Static analysis | [#36 — PHPStan integration](https://github.com/Zevarix-Studios/drupal-testgen/issues/36) | #35 |

[#30](https://github.com/Zevarix-Studios/drupal-testgen/issues/30) is the parent initiative. The three workstreams after #32 can be independent only when their consumed model and fixture contracts are canonical and no shared resource conflict remains. Use separate focused PRs. The detailed [fixture-reuse and multi-framework design](superpowers/specs/2026-12-11-fixture-reuse-and-multi-framework-design.md) describes the upstream research, boundaries and acceptance approach.

Existing normalized-model consumers retain their dependency order after #19: [#2 — diagram](https://github.com/Zevarix-Studios/drupal-testgen/issues/2) and [#5 — inventory](https://github.com/Zevarix-Studios/drupal-testgen/issues/5), then [#4 — stable manifest](https://github.com/Zevarix-Studios/drupal-testgen/issues/4), then [#6 — semantic change impact](https://github.com/Zevarix-Studios/drupal-testgen/issues/6). Coordinate future model extensions with #4 without requiring all future domains before stabilizing the initial schema.

## Drupal-side implementation options

Research under #31 explicitly evaluates direct Drupal/Drush APIs, existing contrib modules and a minimal TestGen-owned companion module. Modules may be required for a justified runtime-assisted feature; static discovery must not silently install or enable one. If the research selects a shared module contract, plan it as a bounded prerequisite before #32 or other consumers depend on it. The v0.1 no-mandatory-module boundary remains unchanged.

## Later intake

Views, Webform, Smart Date, Search API, Commerce and other domain adapters are candidates, not promised support or active implementation work. Prioritize real generic use cases and prove each against synthetic Drupal fixtures with known expected behavior. Do not broaden the core generator to accommodate speculative integrations.

## Success criteria

Build a local, AI-independent workflow that discovers structure from config/source/optional runtime, explains uncertainty, plans representative tests, reuses qualified Drupal primitives, generates readable developer-owned source and helps detect coverage impact when configuration changes. Keep generation, execution and static analysis distinct. The proof of a capability is a repeatable public synthetic acceptance result, not an increased count of generated test files.
