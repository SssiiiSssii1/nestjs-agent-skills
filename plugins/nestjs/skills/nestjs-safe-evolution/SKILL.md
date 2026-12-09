---
name: nestjs-safe-evolution
description: Evolve an existing NestJS application without unnecessary breaking changes or forced migrations - framework and package upgrades, breaking-change analysis, incremental migration, deprecation of your own APIs/internal contracts, and optional adoption of new module systems, adapters or tooling. Use when upgrading versions or changing a released contract; not for ordinary endpoint versioning (nestjs-feature) or database schema migrations (nestjs-data).
license: MIT
---

# NestJS safe evolution

This skill governs *migration strategy*: how an existing app changes version
or contract without breaking its users or itself. It does not restate the
mechanics owned elsewhere:

- Endpoint/API versioning, status codes, error bodies: `nestjs-feature`
- Database schema migrations: `nestjs-data`
- Current versions, docs map, project conventions of the installed Nest:
  `nestjs` (its references point at `/migration-guide`)
- Testing before/after and claiming done only on evidence: `nestjs-testing`,
  `verification-before-completion`
- Adapter/performance facts and production checks: `nestjs-production`

Backward compatibility is a means, not an absolute: never preserve behaviour
that is broken or insecure (timing-leaking sign-in, mass assignment, silent
data loss) just to avoid a change. Make such a fix explicitly, call it
breaking, and document it (step 7) instead of smuggling it into an upgrade.

## Workflow

### 1. Inventory the installed reality

Do not plan from memory or from the latest docs. Record what is present:

- Versions actually installed (`npm ls @nestjs/core` and the other
  `@nestjs/*` packages, plus Node, TypeScript and the lockfile) - not merely
  what `package.json` ranges allow.
- The HTTP adapter, module system (ESM vs CommonJS), build/test tooling, and
  the project's own conventions (`AGENTS.md`, `package.json`, `nest-cli.json`
  per `nestjs`).
- The last green build/test state. If the baseline is already red, say so and
  keep pre-existing failures separate from migration failures.

### 2. Find the actual source-to-target path

- Identify the real step sequence (e.g. 10.x -> 11.x -> 12.x). For multi-major
  jumps, read each major's official migration guide in order - a guide for
  the target major assumes the previous one.
- Fetch the version-specific migration documentation (`nestjs` docs map:
  `/migration-guide`); do not rely on remembered upgrade steps.
- Separate changes into: **required breaking** (must change to run on the
  target), **breaking only if adopted** (an opt-in new capability), and
  **optional/cosmetic**. Only the first group belongs in a minimal upgrade.

### 3. Inventory the contracts at risk

List every contract the target could touch, then check each against step 2:

- External HTTP: routes, status codes, error-body shape, validation edge
  cases, serialisation (fields that appear/disappear) - mechanics in
  `nestjs-feature`.
- Internal/public code contracts: exported providers and injection tokens,
  module `exports`, dynamic-module options (`forRoot`/`forFeature`), lifecycle
  assumptions, provider scopes.
- Runtime/tooling contracts: ESM/CJS interop and import extensions, decorator
  metadata (`emitDecoratorMetadata`, value vs `import type` imports),
  test-runner/build-tool assumptions, adapter behaviours (route matching,
  query parsing, body limits) - current facts in `nestjs`/`nestjs-production`.
- Configuration: env variables and config schemas, secrets that must not change.

### 4. Slice the migration

- One verifiable slice at a time: a patch/minor, one major, one package
  family, or one opt-in. Never bundle a version jump with a rewrite (new
  adapter + new module system + new validator + new test runner in one PR).
- Prefer incremental changes over broad rewrites; preserve working
  configuration unless step 2/3 gives a concrete reason to change it.
- Keep each slice green (step 6) before starting the next. Keep the previous
  lockfile/versions recoverable so a slice can be rolled back.

### 5. Adopt new capabilities optionally, deprecate your own explicitly

- A new optional capability (framework-provided: a new module system, adapter,
  schema library, compiler) is a separate, later slice - not a precondition
  of the upgrade. Check what the upgrade tooling does *not* convert before
  assuming it changed your app.
- For your own released APIs/contracts: announce the change, support old and
  new together for a stated period where feasible (new API version via
  `nestjs-feature`, provider/token alias, dual validation), watch for
  remaining old-contract use, then remove it in a later slice and say so.
  Never change a released response shape silently (`nestjs-feature` #49).
- Use framework compatibility shims when provided rather than hand-rolling
  equivalents; record any shim's removal condition.

### 6. Verify each slice against the baseline

- Run the project's build and its tests the way `nestjs-testing` prescribes,
  and the app itself on the relevant routes (including error/unauthenticated
  paths). Compare behaviour against step 3's contract inventory, not just
  "it compiles".
- Diff the working tree after any official upgrade command: revert unrelated
  formatting/tool churn, keep the diff reviewable.
- A slice that cannot be verified (no baseline, no tests for a touched
  contract) gets a test added first or the risk stated - it does not pass by
  assertion. See `verification-before-completion`.

### 7. Document what had to break

Write down, in the PR/changelog and migration notes:

- Unavoidable breaking changes and who must act (consumers, operators,
  deployers), with the exact source-to-target versions.
- Deprecations introduced, their support window, and the removal slice.
- Optional steps deliberately not taken, and how to take them later.
- Rollback: the previous versions/lockfile and any data/config steps that
  are not auto-reversible.

## Good and bad shapes

**Bad:** jumping several majors while also converting to ESM, swapping the
adapter, replacing the validator and the test runner, and rewriting modules
to the newest style - one unreviewable diff where any failure has five
possible causes.

**Good:** upgrading 11.x -> 12.x staying on the project's current module
system, adapter, validator and compiler, applying each major's required
changes in order, verifying the contract inventory per slice; then, as a
separate decision, evaluating optional adoption.

## Attribution guardrails

Grounding examples from
[research.md](https://github.com/SssiiiSssii1/nestjs-creator-research/blob/main/research.md);
keep labels intact. The workflow and slices above are recommendations
contributed with this skill - Kamil's documented examples illustrate the
direction, they are not a prescribed migration procedure:

- Moving an application to ESM is optional; upgrade tooling does not convert
  the application, and CommonJS remains supported **[Direct]** -
  [NestJS v12 announcement](https://trilon.io/blog/nestjs-12-is-now-available).
- `require(esm)` was described as making the move to ESM practical
  **[Direct]** - [Nest v12 release PR #16391](https://github.com/nestjs/nest/pull/16391).
- `tsc` remains the default compiler **[Direct]** (same PR).
- A legacy route path converter was added in v11 to reduce breaking changes
  when moving to Express 5 / Fastify 5 **[Direct]** -
  [release history](https://github.com/nestjs/nest/releases): provided shims,
  used knowingly, are preferable to forced rewrites.
- Standard Schema is not a replacement for `class-validator` in the v12
  announcement; the documentation still recommends `class-validator` by
  default **[Direct]**. Follow `nestjs-feature` for picking a validator style
  per app; keep the existing one unless a step-2 reason says otherwise.
