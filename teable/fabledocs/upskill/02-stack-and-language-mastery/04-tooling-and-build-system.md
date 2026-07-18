# Tooling and Build System

## pnpm workspaces: the dependency graph is the architecture

Workspace globs in [package.json](../../../package.json): `apps/*`, `packages/*`, `packages/v2/*`, `plugins`. Internal deps use `workspace:^` protocol (see [apps/nestjs-backend/package.json](../../../apps/nestjs-backend/package.json)) — resolved to local packages at install, rewritten to real versions on publish.

Mental model: the workspace graph *is* the allowed-imports graph. `openapi` and `core` sit below both apps; `sdk` sits below the frontend; `v2/core` sits below `v2/adapter-*`. If you find yourself wanting an import that goes "up" the graph (e.g., core importing from backend), the design is telling you no.

Fan-out commands you'll actually use (all __inferred__ from [package.json](../../../package.json)):

```bash
pnpm g:typecheck                 # tsc across all workspaces (concurrency 8)
pnpm g:lint                      # eslint everywhere
pnpm g:test-unit                 # vitest unit tests, parallel
pnpm -F @teable/core test-unit   # one package
pnpm g:build-changed             # only packages changed vs origin/main — CI trick worth stealing
```

## Two build toolchains, one repo

- Backend: NestJS CLI with webpack dev bundling ([webpack.dev.js](../../../apps/nestjs-backend/webpack.dev.js)) or SWC (`dev:swc`) for faster rebuilds ([package.json L36-L37](../../../apps/nestjs-backend/package.json#L36-L37)).
- Frontend: Next.js build; `build-fast` disables Sentry/sourcemaps/typecheck for quick iteration ([apps/nextjs-app/package.json](../../../apps/nextjs-app/package.json)); bundle inspection via `bundle-analyze`; **size budgets** enforced with `size-limit` (`check-size`) — a CI-enforceable performance contract most teams skip.
- v2 packages: built with tsdown ([packages/v2/tsdown-config](../../../packages/v2/tsdown-config)), plus `check-dist` (es-check) verifying the *emitted* JS targets — build output is tested, not assumed.

## The dual-database Prisma setup

One template ([template.prisma](../../../packages/db-main-prisma/prisma/template.prisma)) generates per-provider schemas (postgres, sqlite) via `make gen-prisma-schema` ([Makefile L210-L215](../../../Makefile#L210-L215)); `make switch-db-mode` flips the local environment. Migrations live per provider ([prisma/postgres/migrations](../../../packages/db-main-prisma/prisma/postgres/migrations)).

Transferable: supporting two SQL dialects forces a query abstraction layer — that's [apps/nestjs-backend/src/db-provider](../../../apps/nestjs-backend/src/db-provider) (dialect-specific SQL building). When an interviewer asks "what does multi-database support cost?", the honest answer is: a whole indirection layer, doubled migration testing (see the CI matrix in [integration-tests.yml](../../../.github/workflows/integration-tests.yml)), and lowest-common-denominator SQL in hot paths.

## Quality gates in order of cheapness

1. lint-staged + husky on commit ([lint-staged.config.js](../../../lint-staged.config.js)); commitlint for message format.
2. `g:typecheck` — cheapest full-repo correctness signal.
3. Unit tests (Vitest, colocated `*.spec.ts`).
4. Backend e2e (`test-e2e`, DB-seeded, sharded in CI with `VITEST_SHARD` — [apps/nestjs-backend/package.json L44-L47](../../../apps/nestjs-backend/package.json#L40-L47)).
5. v2 benchmark workflow ([v2-benchmark-tests.yml](../../../.github/workflows/v2-benchmark-tests.yml)) — performance as a test tier.

Run them in this order locally; it's the same triage an experienced engineer does before pushing.

## Drills

1. Trace `@teable/openapi` from its package.json exports to one import in each app. What would break first if you renamed a schema export — typecheck, lint, or tests?
2. Read [Makefile L217-L237](../../../Makefile#L217-L237) (`db.push` vs `db-migration`). Explain when each is appropriate and what schema drift means.
3. Explain why `g:build-changed` uses `-F '...[origin/main]'` and what could make it unsafe (answer: changed *behavior* in an unchanged package via a changed dependency is handled by pnpm's `...` selector — that's the point of the dots).

Self-grade — Basic: commands located. Solid: correct break-order reasoning. Strong: you can explain the `...[origin/main]` filter semantics precisely.

## Interview angle

- "Monorepo tradeoffs?" → atomic cross-package changes + single toolchain vs install weight + CI fan-out control (`build-changed`, path-filtered workflows like [unit-tests.yml](../../../.github/workflows/unit-tests.yml)).
- "How do you keep bundles small?" → size-limit budgets in CI, bundle analyzer, `build-fast` for iteration.
- "How would you support SQLite and Postgres?" → schema templating + dialect provider layer + doubled test matrix, with costs.
