# Deterministic fixture reuse and multi-framework test generation

Status: roadmap design, 2026-12-11. Implementation and API qualification remain open. Tracking initiative: [#30](https://github.com/Zevarix-Studios/drupal-testgen/issues/30).

## Intent

A Drupal developer should be able to point TestGen at an existing Composer-based project, use exported configuration (for example, a Drush configuration export), optionally reconcile structural facts with a running Drupal instance, and generate useful, readable tests without an AI service. The developer owns the resulting code. TestGen should explain what it knows, what it can generate, what it cannot safely infer, and which generated tests have actually been executed.

The long-term product covers fieldable entities, representative legal component placements, validation, persistence, access, and supported rendering behavior. It does not promise to reverse-engineer arbitrary business requirements from configuration. Tests for custom semantics require a developer assertion, a documented contract, or a proven domain adapter.

The [v0.1 MVP](../../mvp.md) and its issue dependencies remain authoritative. The bootstrap is complete; the generic model (#9) is the next implementation gate. The additional capabilities in this document are post-v0.1.

## Approaches considered

| Approach | Advantage | Limitation | Decision |
| --- | --- | --- | --- |
| Implement every fixture generator in TestGen | Portable, deterministic, simple to inspect | Reimplements mature field behavior and expands maintenance | Retain small model-derived strategies where they are sufficient; do not recreate Drupal's whole content generator. |
| Make Devel Generate or another content generator mandatory | Existing field and entity population strategies | Random choices, site mutations, dependency/version coupling, incomplete semantic coverage | Reject as the default. Qualify individual reuse opportunities in an optional isolated fixture backend. |
| Combine deterministic planning with qualified native Drupal primitives | Reuse existing APIs, keep stable scenarios and accurate evidence | Must prove compatibility, determinism and side-effect boundaries | Selected direction. Direct runtime calls, existing Drupal modules or a purpose-built companion module are eligible implementations. |

## Architecture and boundaries

The current framework-neutral normalized model remains the single source of structural truth.

```text
Existing project
  configuration export + source/package evidence + optional structural runtime
      -> normalized Drupal model (provenance, constraints, uncertainty)
      -> coverage planner (stable scenarios, unsupported reasons)
      -> deterministic fixture requirements and values
      -> Playwright renderer / PHPUnit renderer / analysis configuration consumer
      -> developer-owned source and generation manifest

Separate, explicitly authorized disposable test environment
      -> test harness and qualified fixture materialization
      -> framework execution
      -> execution evidence associated with scenario identities
```

The same discovery and plan must serve additional consumers. A renderer must not independently parse Drupal YAML or assume every fieldable entity is a node. PHPStan consumes relevant structural facts and supplies static-analysis diagnostics, not runtime test results.

Environment adapters describe project root, document root, selected site URI, tool versions and argument-vector command invocation for installed tools. Lando, DDEV, native Drush/PHP and compatible developer-provided wrappers are examples. Keep lifecycle/setup commands, credentials, network isolation and database reset with the developer's harness. The product can offer documented recipes and bounded adapters without taking ownership of environment management. A running local site is not proof of disposability. The v0.1 proof harness uses one real pinned environment and tests other command shapes; further actual runtime compatibility must be proven before claiming support.

Inspection, explanation, generation and diff must not execute sample generators, save entities, modify active or sync configuration, render arbitrary blocks or submit forms. Structural runtime probes are allowlisted, scoped and redact unrelated values. Generating source files is not authorization to run the generated tests. A materialization backend that can create files, entities or other effects is a distinct execution step on an explicitly approved disposable target. It must never silently run against the inspected site. Custom extensions may have side effects even when a call looks read-only; unknown integrations are not executed automatically.

## Drupal-side assistance

TestGen is not restricted to being an external CLI. The developer may install and enable a qualified existing Drupal module, a purpose-built TestGen companion module, or both when that is the simplest reliable implementation. The no-mandatory-module rule is a v0.1 scope boundary, not a permanent product restriction. A later runtime-assisted feature may require a Drupal module if its benefits and deployment cost justify that dependency. Keep static/config-only discovery available without Drupal-side installation where evidence is sufficient.

Issue #31 compares direct Drush/native API access, reuse of existing modules, and a minimal Drupal companion with normal Drupal services and bounded Drush commands. An in-Drupal component may encapsulate effective metadata inspection, entity/field and reference validation, or deterministic fixture materialization and owned-fixture cleanup. Keep planning, normalized model semantics, coverage accounting and rendering in their existing ownership boundaries. Avoid a parallel implementation of those responsibilities. A companion module is a candidate, not a selected package name, shipping dependency or release commitment.

Treat installation and enablement as explicit developer-controlled provisioning steps using normal Composer/Drupal workflows, not effects of inspect/generate. Research can install candidate dependencies in the disposable synthetic harness. A read-only structural command must be separate from fixture write operations; the latter require a verified disposable target and narrowly scoped permissions. Do not introduce a generic remote execution endpoint or bypass access rules to make tests pass. Document version compatibility, feature-specific requirements, failure behavior without the module, installation/uninstallation and fixture cleanup. If a new module is justified, qualify a bounded shared contract before dependent implementation starts; do not pre-create a module simply to satisfy this design.

## Source reuse assessment

Initial source reconnaissance (not a runtime compatibility or security qualification):

| Public source | Established observation | Disposition |
| --- | --- | --- |
| [Drupal 11 content entity storage](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Entity!ContentEntityStorageBase.php/function/ContentEntityStorageBase::createWithSampleValues/11.x) | Sample creation accepts explicit values and fills remaining fields, excluding identity/revision keys. | Candidate for explicit disposable fixture materialization, not discovery. Preserve exact caller-owned values and validate the result. |
| [Field item list contract](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Field!FieldItemListInterface.php/main) and [Devel Generate 5.x population](https://api.drupal.org/api/devel/devel_generate!src!DevelGenerateBase.php/function/DevelGenerateBase::populateFields/5.x) | Devel enumerates field definitions, skips selected/base fields and delegates sample items; unlimited cardinality uses a random count. | Learn traversal, skips and per-field strategies. The planner selects a known bundle/field and bounded count; random bulk population does not prove coverage. |
| [Core image sample implementation](https://api.drupal.org/api/drupal/core!modules!image!src!Plugin!Field!FieldType!ImageItem.php/function/ImageItem::generateSampleValue/main) | The inspected main-branch implementation creates/moves files, uses randomness, and records dimensions and alt/title values. | Use native file/image validation and qualified utilities, but generate deterministic native-size fixtures and deliberately invalid boundary fixtures; never call this during read-only inspection. Reverify the selected Drupal release. |
| [Drupal 11 entity reference selection](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Entity!EntityReferenceSelection!SelectionInterface.php/interface/SelectionInterface/11.x) | Selection plugins enumerate and validate eligible IDs; this is more specific than a target bundle list. | Candidate for checking fixture-owned target eligibility in the actual account/field context. Unknown/custom selection behavior stays unresolved until proven. |
| [Core entity validation](https://api.drupal.org/api/drupal/core!lib!Drupal!Core!Entity!ContentEntityBase.php/function/ContentEntityBase::validate/main) | Validation returns a violation list for current entity values. | Use for qualified positive and negative runtime assertions in disposable tests. It is not a substitute for access checks, form behavior or independently specified expectations. |
| [Generated Content](https://www.drupal.org/project/generated_content) | Provides developer-defined generator plugins and tracking of generated records for repeatable setups; it does not supply universal generators. | Architectural reference for stable fixture identity, reuse and teardown. An optional backend requires version/license/security and integration qualification. |
| [Paragraphs](https://www.drupal.org/project/paragraphs) and [Entity Reference Revisions](https://www.drupal.org/project/entity_reference_revisions) | Fieldable components can be restricted by allowed types, nested and reordered; references may identify a particular entity revision. | First complex adapter candidate: enumerate placements and preserve revision-aware relationships. Inspect installed selection/widget/storage implementations, not merely the project overview. |
| [Drupal Playwright](https://www.drupal.org/project/playwright) | Supplies Drupal-specific fixtures and browser helpers. | Retain the selected `@drupal/playwright` renderer target. Qualify package APIs, setup and isolation against the pinned versions. |
| [Drupal PHPUnit](https://www.drupal.org/docs/develop/automated-testing/phpunit-in-drupal) and [test types](https://www.drupal.org/docs/develop/automated-testing/types-of-tests) | Core distinguishes unit, kernel and functional/browser test layers. | Generate supported Kernel and Functional scenarios using the existing base classes and project harness. Do not invent unit assertions for arbitrary custom logic. |
| [phpstan-drupal](https://github.com/mglaman/phpstan-drupal) | Existing PHPStan extension registers Drupal namespaces and provides analysis extensions/rules. | Integrate the existing extension; investigate gaps before proposing a new rule or mapping. Never suppress diagnostics to make generated config pass. |
| [Menu Block](https://www.drupal.org/project/menu_block) | Core and contrib expose configurable menu-tree placement options. | Discover installed plugins and supported settings; verify visibility, active-trail and link behavior with dedicated synthetic fixtures. |

The initial research supports a reuse-first plan. It does not establish that the candidate APIs are safe, deterministic or compatible in every installed version. The exact Drupal 11 implementations of image and revision-reference sample generation, full Devel plugin inventory and actual comparative fixture experiments remain #31 deliverables. No new dependency is selected by this document.

## Coverage and fixture decisions

A useful plan enumerates known legal structural cases, not only unique bundles. For example, a synthetic Article and a synthetic Landing Page can both allow a Text component. Those are two placement cases; a Text component allowed inside a nested Section set is a separate field-to-child edge. Record stable identities including entity type, bundle, field and target bundle where applicable. A representative edge is not every possible nesting path, value combination or behavior.

Use one case for each known supported legal placement. Also plan relevant negative cases such as a missing required value, invalid option, wrong reference target, undersized image or hidden block, only when the expected behavior is supported by evidence. Do not silently turn unknown settings into facts. Distinguish known, supported, runtime-dependent, unsupported and unknown scope; additionally record generated, executed, passed, failed, skipped or not-run evidence without equating them.

The fixture plan should be deterministic for fixed normalized evidence, options, clock/seed and generator version. Use stable logical names for synthetic records, resolve database IDs only during authorized setup, and track entities/files actually created for the run. Preserve ownership; never identify a record for deletion using a shared title prefix alone. Respect site restrictions including singleton entities, permissions and workflow states. A deliberately provisioned singleton may be used with explicit test-fixture ownership; never bypass its restriction.

For simple scalar fields use the existing bounded v0.1 strategies. For post-MVP reference graphs, use explicit targets, known constraints, deterministic ordering and bounded traversal (cycle detection, depth and entity budget). A reference resolver can check eligibility using Drupal's selection API, but must not substitute an arbitrary existing content record. If generation requires a target that cannot be safely materialized, report the dependency rather than invent an ID. Files should have native dimensions and actual encoded content consistent with their metadata, with reproducible byte output when claimed. For native generators with irreducible randomness, either use a qualified recorded/normalized fixture input with explicit limitations or decline that backend. Do not claim global RNG seeding makes all Drupal generators deterministic.

Playwright authoring tests use actual UI widgets and assert persisted/rendered outcomes when a proven contract exists. Backend setup through entity APIs is not UI authoring coverage. PHPUnit Kernel tests assert field validation, entity lifecycle and reference integrity in their isolated schemas; Functional tests exercise selected route, permission and form contracts. Use the least expensive adequate layer. Static analysis uses PHPStan to catch appropriate code/structure problems without executing user workflows. Developer-provided semantic assertions remain first-class and protected from regeneration.

## Safety, verification and public proof

- Public repository examples, fixtures and acceptance sites are synthetic or appropriately licensed public upstream material. Do not commit third-party site code, config, content, credentials, exports or screenshots.
- Generated tests that write data require an explicitly selected disposable target; harness provisioning and rollback/reset must be proven. Never grant roles or bypass access to obtain a passing result.
- External APIs, mail, queues and integration-backed widgets must be disabled, mocked or excluded in the proof harness. Browser network routing alone does not prevent server-side requests. Unknown behavior is an explicit boundary.
- Prove deterministic output, fixture validity, reference integrity, isolated ownership and repeatability. Verify negative cases actually fail for the intended reason. Record skipped and unsupported cases with reasons.
- Preserve developer edits, stable paths and output-root safety; no writing into Drupal core or vendor. Dependency additions go through normal Composer/npm and review workflows.
- Qualify public APIs at exact installed versions, record license/provenance and prefer upstream fixes where appropriate. Do not claim an adapter is supported until a public synthetic acceptance run proves it.

## Delivery

See [roadmap](../../roadmap.md) for the dependency-gated workstreams. #31 produces the evidence-backed reuse decision. Each implementation issue gets a focused design/plan, independently testable contract, actual synthetic acceptance and protected PR once its upstream gates are canonical. The existing v0.1 field matrix and release boundary are unchanged.
