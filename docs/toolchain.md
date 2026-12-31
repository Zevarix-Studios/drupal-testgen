# v0.1 Toolchain Baseline

This document records the verified implementation/tooling baseline selected by issue #8. It is a repository-development contract, not TestGen product behavior.

## Pinned baseline

- Node.js: `24.21.0` LTS (`Krypton`)
- npm: `11.19.0`
- TypeScript: `6.0.3`
- `@drupal/playwright`: `2.1.2`
- `@playwright/test`: `1.66.1`
- ESLint: `10.17.0`
- typescript-eslint: `8.78.0`
- Prettier: `3.10.3`
- Drupal proof target: `11.4.6`

`package-lock.json` is committed and CI installs with `npm ci`. The ESLint and typescript-eslint pins were updated together in December 2026 so the locked graph can select security-fixed minimatch, brace-expansion, and cross-spawn releases. The TypeScript, Node.js, and npm pins are unchanged.

On 31 December 2026, Dependabot updated `@drupal/playwright` to `2.1.2`, and the `npm-minor-patch` group updated `@playwright/test`, ESLint, typescript-eslint, and Prettier, then TypeScript to `6.0.3` and `@types/node` to `24.19.5`. Dependabot ignores semver-major updates for `typescript` (see below) and `@types/node`, which must track the pinned Node.js 24 runtime.

## TypeScript 7 disposition

TypeScript `7.0.2` was evaluated during bootstrap. The current `typescript-eslint@8.78.0` peer contract supports TypeScript `>=4.8.4 <6.1.0`, so TestGen pins TypeScript 6.0.x (currently `6.0.3`) for v0.1 rather than running the normal TypeScript lint stack outside its supported range. The TypeScript `7.1.2` Dependabot update failed `npm ci` for the same reason and was closed.

## Drupal Playwright package verification

The published `@drupal/playwright@2.1.2` package exports its root entry point to `dist/index.js` and `dist/index.d.ts`. The root declarations export `Drupal`, `parallelWorker`, `isolatedPerTest`, `isolatedPerTestSnapshot`, and the `DrupalSite` type. Version 2 requires Node.js `>=22.16.0`, depends on `@types/node` `^24.3.0`, and adds a separate `./eslint` subpath export.

Its fixture runtime and declarations import `@playwright/test`, but the package does not declare Playwright Test as a peer/runtime dependency. TestGen therefore pins `@playwright/test` explicitly so the package's published root surface is reproducible.

The bootstrap compatibility module imports those exact public root exports at compile time. It does not boot Drupal or run browser tests.

## Drupal baseline

Drupal `11.4.6` is the current stable Drupal 11 patch baseline selected for the downstream synthetic proof harness. Issue #23 owns building that harness and selecting its exact PHP/Drush/runtime composition.

Do not infer that Drupal is a runtime dependency of TestGen itself merely because it is the proof target.
