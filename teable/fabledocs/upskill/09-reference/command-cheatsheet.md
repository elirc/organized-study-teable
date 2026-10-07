# Command Cheatsheet

Every command marked __verified__ (run during authoring) or __inferred__ (read from manifests/CI/docs, not executed). This curriculum was authored **without installing or running** the app, so all runtime commands are __inferred__. Verify against the live manifests before relying on them.

## Setup

| Command | Purpose | Status |
| --- | --- | --- |
| `corepack enable` | enable pnpm | __inferred__ ([CONTRIBUTING.md L10-13](../../../CONTRIBUTING.md#L10-L18)) |
| `pnpm install` | install monorepo deps | __inferred__ |
| `make switch-db-mode` | start Postgres via Docker, switch env | __inferred__ ([Makefile L257](../../../Makefile#L257)) |
| `cp apps/nextjs-app/.env.development apps/nextjs-app/.env.development.local` | local env | __inferred__ ([CONTRIBUTING.md L28-33](../../../CONTRIBUTING.md#L28-L33)) |

## Dev / build

| Command | Purpose | Status |
| --- | --- | --- |
| `cd apps/nestjs-backend && pnpm dev` | start backend + frontend, hot reload | __inferred__ ([apps/nestjs-backend/package.json L36](../../../apps/nestjs-backend/package.json#L36)) |
| `pnpm dev:swc` (backend) | faster SWC dev build | __inferred__ |
| `pnpm start-debug` (backend) | start with Node debugger | __inferred__ ([package.json L40](../../../apps/nestjs-backend/package.json#L36-L42)) |
| `pnpm g:build` | build all workspaces | __inferred__ ([package.json](../../../package.json)) |
| `pnpm g:build-changed` | build only packages changed vs origin/main | __inferred__ |
| `pnpm build-fast` (frontend) | build without Sentry/sourcemaps/typecheck | __inferred__ ([apps/nextjs-app/package.json](../../../apps/nextjs-app/package.json)) |
| `pnpm bundle-analyze` (frontend) | inspect bundle | __inferred__ |

## Test / lint / typecheck

| Command | Purpose | Status |
| --- | --- | --- |
| `pnpm g:typecheck` | tsc across all workspaces | __inferred__ |
| `pnpm g:lint` | eslint all | __inferred__ |
| `pnpm g:test-unit` | all unit tests (parallel) | __inferred__ |
| `pnpm g:test-e2e` | all e2e | __inferred__ |
| `pnpm -F @teable/core test-unit` | one package's unit tests | __inferred__ |
| `pnpm test-unit <pattern>` | unit tests matching pattern | __inferred__ ([CONTRIBUTING.md L112-120](../../../CONTRIBUTING.md#L112-L120)) |
| `pnpm pre-test-e2e` (backend) | seed DB for e2e (NODE_ENV=test) | __inferred__ ([apps/nestjs-backend/package.json L44](../../../apps/nestjs-backend/package.json#L40-L47)) |
| `pnpm test-e2e <file>` (backend) | run one e2e spec | __inferred__ |
| `pnpm check-size` | enforce bundle size budgets | __inferred__ |

## Prisma / DB

| Command | Purpose | Status |
| --- | --- | --- |
| `make gen-prisma-schema` | regenerate postgres+sqlite schemas from template | __inferred__ ([Makefile L215](../../../Makefile#L215)) |
| `pnpm -F @teable/db-main-prisma prisma-generate` | generate Prisma client | __inferred__ ([db-main-prisma/package.json L41](../../../packages/db-main-prisma/package.json#L41)) |
| `pnpm -F @teable/db-main-prisma prisma-migrate` | run migrations | __inferred__ ([L43](../../../packages/db-main-prisma/package.json#L43)) |
| `pnpm -F @teable/db-main-prisma prisma-migrate-reset` | reset dev DB (destructive) | __inferred__ ([L44](../../../packages/db-main-prisma/package.json#L44)) |
| `pnpm -F @teable/db-main-prisma prisma-db-seed` | seed | __inferred__ ([L46](../../../packages/db-main-prisma/package.json#L46)) |
| `make postgres.integration.test` | run integration tests in Docker | __inferred__ ([Makefile L198](../../../Makefile#L198)) |

## Docker (Makefile)

| Command | Purpose | Status |
| --- | --- | --- |
| `make docker.up` | bring up the stack | __inferred__ ([Makefile L140](../../../Makefile#L140)) |
| `make docker.down` | tear down | __inferred__ ([Makefile L143](../../../Makefile#L143)) |
| `make docker.await` | wait for services healthy (300s timeout) | __inferred__ ([Makefile L157](../../../Makefile#L157)) |
| `make help` | list Make targets | __inferred__ ([Makefile L268](../../../Makefile#L268)) |

## Codegen

| Command | Purpose | Status |
| --- | --- | --- |
| `node scripts/generate-openapi-types.mjs` | regen OpenAPI types from Zod | __inferred__ ([package.json](../../../package.json)) |

## Debug / profile

| Command | Purpose | Status |
| --- | --- | --- |
| `pnpm flamegraph-home` (either app) | 0x flamegraph under autocannon load | __inferred__ |

## First-time gotchas

- Base branch is **develop** ([CONTRIBUTING.md L3](../../../CONTRIBUTING.md#L3)).
- Dev websocket = port 3001; kill a stuck 3000 with `lsof -i:3000` ([CONTRIBUTING.md L58-61](../../../CONTRIBUTING.md#L58-L61)).
- Edit `template.prisma`, never the generated schemas.
- e2e needs a seeded Postgres — run `pre-test-e2e` first.
- CI Node version: 22.18.0 ([unit-tests.yml](../../../.github/workflows/unit-tests.yml)).
