# Runtime and Tooling Map

## Package manager and task running

- **pnpm** with workspaces ([package.json](../../../package.json), [pnpm-workspace.yaml](../../../pnpm-workspace.yaml)); enable via `corepack enable` (__inferred__ from [CONTRIBUTING.md](../../../CONTRIBUTING.md#L10-L18)).
- Root `g:*` scripts fan out with `pnpm -r`: `g:typecheck`, `g:lint`, `g:test-unit`, `g:test-e2e`, `g:build` ([package.json](../../../package.json)).
- **Make** wraps Docker orchestration and Prisma tasks: `make switch-db-mode`, `make gen-prisma-schema`, `make postgres.integration.test` ([Makefile](../../../Makefile)).
- v2 has its own parallel scripts: `dev:v2`, `build:v2` ([package.json](../../../package.json)).

## Build and dev

| Surface | Tool | Notes |
| --- | --- | --- |
| Backend | NestJS CLI + webpack (or SWC): `pnpm dev` / `dev:swc` in [apps/nestjs-backend/package.json](../../../apps/nestjs-backend/package.json#L36-L37) | `pnpm dev` in the backend starts backend **and** frontend (__inferred__, [CONTRIBUTING.md](../../../CONTRIBUTING.md#L36-L44)) |
| Frontend | Next.js (pages router) | `build-fast` variant disables Sentry/sourcemaps/typecheck ([apps/nextjs-app/package.json](../../../apps/nextjs-app/package.json)) |
| v2 packages | tsdown (see [packages/v2/tsdown-config](../../../packages/v2/tsdown-config)) | library builds |
| Prisma | two schemas: [postgres](../../../packages/db-main-prisma/prisma/postgres/schema.prisma) and sqlite, generated from [template.prisma](../../../packages/db-main-prisma/prisma/template.prisma) via `make gen-prisma-schema` | **edit the template, not the generated schemas** |

## Test and lint

- **Vitest** everywhere; backend e2e uses a separate config (`vitest-e2e.config.ts`) and seeds the DB first (`pre-test-e2e` script, [apps/nestjs-backend/package.json](../../../apps/nestjs-backend/package.json#L44-L46)).
- CI: [unit-tests.yml](../../../.github/workflows/unit-tests.yml) (Node 22.18.0, builds packages, runs unit tests excluding backend), [integration-tests.yml](../../../.github/workflows/integration-tests.yml) (matrix over database types and shards, Coveralls), [v2-core-tests.yml](../../../.github/workflows/v2-core-tests.yml) and [v2-benchmark-tests.yml](../../../.github/workflows/v2-benchmark-tests.yml) for the rewrite.
- ESLint config centralized in [packages/eslint-config-bases](../../../packages/eslint-config-bases); commit style enforced by [commitlint.config.js](../../../commitlint.config.js) + husky + lint-staged.

## Runtime boundaries

| Boundary | Constraint | Evidence |
| --- | --- | --- |
| Browser | React 18, canvas grid rendering, no Node APIs | [packages/sdk](../../../packages/sdk), [packages/ui-lib](../../../packages/ui-lib) |
| Next.js server | pages router, API proxying to Nest | [apps/nextjs-app/src/pages](../../../apps/nextjs-app/src/pages), [proxy.ts](../../../apps/nextjs-app/src/proxy.ts) |
| NestJS server | Node 22, Express platform, websocket (ShareDB) on same process | [apps/nestjs-backend/src/bootstrap.ts](../../../apps/nestjs-backend/src/bootstrap.ts) |
| Workers | BullMQ (Redis-backed) + v2 outbox poller | `BullModule` in [app.module.ts](../../../apps/nestjs-backend/src/app.module.ts#L2); [ComputedUpdatePollingService.ts](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts) |
| Isomorphic packages | `core`, `openapi`, `formula` run in both browser and Node — no Node-only imports allowed | consumed by both apps |

**Transferable concept — isomorphic packages**: `packages/core` runs in browser and server. That constrains it: no `fs`, no Prisma, no environment access. When you see a package consumed by both apps, treat "does this dependency work in a browser?" as a review checklist item.

## Environment variables (high level, no secrets)

- Frontend env template at `apps/nextjs-app/.env.development` (copy to `.env.development.local`, __inferred__ from [CONTRIBUTING.md](../../../CONTRIBUTING.md#L28-L33)).
- Database URL example in [Makefile L47](../../../Makefile#L47) — note `statement_cache_size=1` to survive `ALTER COLUMN` type changes under prepared statements: runtime DDL is a first-class behavior in this product.
- `SOCKET_PORT=3001` in development only ([CONTRIBUTING.md L61](../../../CONTRIBUTING.md#L61)).
- Storage provider selection (local/minio/s3/aliyun) via config consumed in [storage.ts](../../../apps/nestjs-backend/src/features/attachments/plugins/storage.ts#L29-L41); cache provider (memory vs redis) drives ShareDB pub/sub choice ([share-db.service.ts L65-L74](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L65-L74)).

## Interview angle

- "How do you structure a monorepo?" — workspaces + shared contract package + fan-out scripts; point at `g:*` and `packages/openapi`.
- "How do you keep client and server types in sync?" — one Zod package imported by both; generated OpenAPI types via [scripts/generate-openapi-types.mjs](../../../scripts/generate-openapi-types.mjs).
- "What breaks when you run DDL at runtime?" — prepared-statement caches; cite the Makefile scar.
