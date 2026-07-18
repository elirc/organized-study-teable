# Architectural Cartographer Journal

## First-Pass Mental Model

Teable is a spreadsheet-like database application. The user experiences spaces, bases, tables, fields, views, records, dashboards, workflows, plugins, sharing, and permissions. The repository expresses that product shape as a pnpm monorepo with `apps/nextjs-app` for the browser UI, `apps/nestjs-backend` for HTTP/websocket/server composition, `packages/openapi` for typed REST contracts, `packages/sdk` for frontend data/model abstractions, `packages/db-main-prisma` and `packages/db-data-prisma` for persistence, and `packages/v2/*` for newer domain-driven packages. The monorepo layout is declared in `pnpm-workspace.yaml:1-5`; the root package repeats the workspace set in `package.json:7-14`.

## Inspection Discoveries

- The root dev path is documented: enable corepack, run `pnpm install`, initialize Postgres with `make switch-db-mode`, then run `pnpm dev` inside `apps/nestjs-backend`; the README states those steps in `README.md:133-159`.
- The frontend is a Next pages-router app. `_app.tsx` wraps every page with `AppProviders`, layout selection, analytics, Sentry user context, global styles, and route progress in `apps/nextjs-app/src/pages/_app.tsx:57-100`.
- The backend is a Nest app. `index.ts` imports instrumentation/tracing, calls `bootstrap()`, and supports HMR disposal in `apps/nestjs-backend/src/index.ts:1-46`. `bootstrap.ts` creates `AppModule`, installs global filters/pipes/security/body limits, chooses a port, and listens in `apps/nestjs-backend/src/bootstrap.ts:21-88`.
- The backend module graph is broad: `AppModule` imports feature modules such as `BaseModule`, `BaseNodeModule`, `FieldOpenApiModule`, `AuthModule`, `ShareModule`, `V2Module`, and others in `apps/nestjs-backend/src/app.module.ts:62-109`.
- The main table creation flow has two doors. The UI can call `base.createTable()` directly from `useAddTable` in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:47-77`, or create a base node with `resourceType: Table` from the sidebar menu in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-79`.
- The base-node route creates the resource first, then writes a tree node. That split is clear in `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-467` and the table-specific resource branch in `apps/nestjs-backend/src/features/base-node/base-node.service.ts:495-506`.
- The v2 create-table path is intentionally wrapped to preserve legacy API shape: `TableOpenApiV2Service.createTable()` executes the v2 endpoint, then rebuilds a legacy response with table, fields, views, and records in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:62-85` and `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:185-203`.
- The older table service creates both metadata and a physical data table. It writes `table_meta` through Prisma and creates a dynamic data table through Knex SQL in `apps/nestjs-backend/src/features/table/table.service.ts:69-179`.
- Auth is multi-strategy: session, access token, JWT, and anonymous strategies are combined by `AuthGuard` in `apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:17-68`; permission checking is decorator-driven through `PermissionGuard` in `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:21-129`.
- Tests are Vitest-based. Backend unit tests use SWC, tsconfig paths, Node environment, and `@teable/source` conditions in `apps/nestjs-backend/vitest.config.ts:1-43`; backend e2e tests use UTC timezone and serial file execution in `apps/nestjs-backend/vitest-e2e.config.ts:1-60`; frontend tests use Happy DOM in `apps/nextjs-app/vitest.config.ts:1-40`.

## Why These Teaching Anchors

- `apps/nextjs-app/src/pages/_app.tsx:57-100` shows global frontend wiring without diving into business logic.
- `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-110` shows route parsing, SSR prefetch, auth wrappers, and layout attachment.
- `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:78-123` shows the main runtime provider stack for bases, tables, sessions, notifications, anchors, permissions, and sidebars.
- `apps/nextjs-app/src/features/app/blocks/view/View.tsx:23-82` is a compact component that dispatches by domain type, making it ideal for component anatomy.
- `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:21-197` is a medium-complex component with permissions, menu composition, table defaults, and import modal state.
- `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:47-77` is a strong custom-hook anchor because it bundles translations, SDK model call, unique naming, routing, and table default fields.
- `packages/openapi/src/table/create.ts:69-166` is the clearest contract anchor: Zod schema, OpenAPI route registration, and axios call live together.
- `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160` shows route validation, permission, v2 feature gating, and service dispatch in one small controller method.
- `packages/v2/core/src/commands/CreateTableHandler.ts:75-229` is the best ownership-level anchor because it shows command execution, domain building, plugins, meta/data transactions, schema lifecycle, records, events, and failure compensation.

## Where a Junior Might Get Confused

- The frontend has both Next pages and many feature folders. The page file is often thin and the real UI is under `features/app`, as shown by `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:7-21`.
- Creating a table can mean "create a table resource" or "create a table node in the base tree." The menu creates a base node with `resourceType: Table` in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:58-70`, and the backend then creates the table itself in `apps/nestjs-backend/src/features/base-node/base-node.service.ts:495-506`.
- The app has two databases in practice: metadata models like `Base`, `TableMeta`, and `Field` in `packages/db-main-prisma/prisma/postgres/schema.prisma:112-160` and dynamic record/data structures under `packages/db-data-prisma/prisma/schema.prisma:1-149`.
- The v2 packages are source-visible through a custom `@teable/source` condition in tests, but some `exports.import` entries still point at `dist`, as shown in `packages/v2/core/package.json:11-18`.

## Where a Mid-Level Engineer Should Slow Down

- Study how SSR prefetch populates React Query before the UI renders. The base page fetches the base, permission, and feature-specific props in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:47-104`, while `BaseLayout` passes `dehydratedState` into `AppProvider` in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`.
- Slow down at permissions. Route decorators like `@Permissions('table|create')` on table creation in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-155` only matter because global guards are registered in `apps/nestjs-backend/src/global/global.module.ts:96-105`.
- Treat v2 adapters and contracts as a boundary system, not just folders. The v2 HTTP handler validates into a command in `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:10-30`, and the command handler persists through injected ports in `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`.

## Where a Senior Engineer Should Be Skeptical

- The old create-table path has manual cleanup after data-table creation failures in `apps/nestjs-backend/src/features/table/table.service.ts:54-67` and `apps/nestjs-backend/src/features/table/table.service.ts:155-177`; that is a risk-heavy consistency boundary.
- The v2 package source-visibility convention is partly honored by `types` and `@teable/source`, but `exports["."].import` points to `./dist/index.js` in `packages/v2/core/package.json:11-18`, which conflicts with the local agent guide requirement to point `import` at source.
- `_app.tsx` injects serialized environment into `window.__TE__` in `apps/nextjs-app/src/pages/_app.tsx:81-88`; every value added to `IServerEnv` should be reviewed as public browser data.
- The router uses both legacy REST paths such as `/base/{baseId}/table/` in `packages/openapi/src/table/create.ts:131-166` and v2 action-style contracts such as `/tables/createTables` in `packages/v2/contract-http/src/contract.ts:79-155`; compatibility is useful but doubles review load.

## How to Use Checkpoints

For each checkpoint, write an answer without looking at the rubric. Then compare against "How to self-grade." Strong answers cite the same files and line ranges, identify the system boundary being tested, and name at least one failure mode. If your answer only describes what happens but not why it is arranged that way, reread the referenced code.

