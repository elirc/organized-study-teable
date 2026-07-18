# Reference Suite

## Doc 1: Junior Onboarding Guide

Start with the repo shape: pnpm workspaces include `apps/*`, `packages/*`, `packages/v2/*`, and `plugins` in `pnpm-workspace.yaml:1-5`. The root scripts show global tasks and v2-specific tasks in `package.json:16-33`. The root README names `apps/nextjs-app` as frontend and `apps/nestjs-backend` as backend in `README.md:113-127`.

Day-one setup:

```sh
# README.md:133-159
corepack enable
pnpm install
make switch-db-mode
cd apps/nestjs-backend
pnpm dev
```

Read entry points next: backend `apps/nestjs-backend/src/index.ts:1-46`, backend bootstrap `apps/nestjs-backend/src/bootstrap.ts:21-88`, backend module graph `apps/nestjs-backend/src/app.module.ts:62-150`, frontend `_app` `apps/nextjs-app/src/pages/_app.tsx:57-100`, and base route `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-110`.

Beginner rule: when you see a hook like `useView()`, `useBase()`, or `useTables()`, look upward for providers. The base page provider stack is in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`.

## Doc 2: Mid-Level Architecture Guide

The system is a layered application:

- Browser UI: Next pages and feature components, anchored by `apps/nextjs-app/src/pages/_app.tsx:57-100`.
- SSR/data prefetch: base route creates a `QueryClient`, loads base and permissions, then dispatches by resource type in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:47-104`.
- SDK/OpenAPI: SDK `Base.createTable()` delegates to OpenAPI in `packages/sdk/src/model/base.ts:50-52`; OpenAPI defines schemas/routes/client in `packages/openapi/src/table/create.ts:69-166`.
- Backend controllers: table create validates, checks permissions, and chooses v2/legacy in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.
- Backend services: base-node create separates resource creation from tree entry creation in `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-506`.
- Persistence: metadata models live in `packages/db-main-prisma/prisma/postgres/schema.prisma:112-229`; data-plane models and queues live in `packages/db-data-prisma/prisma/schema.prisma:1-149`.
- v2 core: command validation and command handling are in `packages/v2/core/src/commands/CreateTableCommand.ts:134-180` and `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`.

## Doc 3: Senior Ownership Guide

Own the consistency boundaries. Legacy table creation creates metadata, dynamic data tables, and raw-op snapshots in one service; see `apps/nestjs-backend/src/features/table/table.service.ts:69-179` and `apps/nestjs-backend/src/features/table/table.service.ts:267-280`. v2 improves this with explicit schema operation lifecycle and meta/data transactions in `packages/v2/core/src/commands/CreateTableHandler.ts:124-221`.

Own the security boundaries. Auth identity is established by `AuthGuard` in `apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:17-68`; permissions are checked by `PermissionGuard` in `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:21-129`; session CSRF is defended in `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:19-62`.

Own the migration boundary. v2 is active behind compatibility gates like `@UseV2Feature('createTable')` in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`. Every feature moved to v2 must prove parity with legacy response shape, as `TableOpenApiV2Service` does in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:185-203`.

## Doc 4: Code Review Guide

Review order:

1. Contract: does it use shared schemas or routes like `packages/openapi/src/table/create.ts:69-166` or v2 DTO contracts like `packages/v2/contract-http/src/table/createTable.ts:18-49`?
2. Auth and permissions: does the route use decorators like `@Permissions('table|create')` in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-155`, and will `PermissionGuard` resolve the correct resource ID through `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:31-48`?
3. Provider scope: does the component assume base/table context only available inside `BaseLayout` providers in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`?
4. Persistence: does the change touch metadata, data table schema, or both? Compare with `apps/nestjs-backend/src/features/table/table.service.ts:120-179`.
5. v2 boundary: if the code is under `packages/v2/core/src/domain/**`, it should not import DI or Nest. The v2 handler demonstrates injected ports at the application layer in `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`.
6. Tests: match the risk. Frontend uses Happy DOM in `apps/nextjs-app/vitest.config.ts:27-40`; backend unit tests use Node/SWC in `apps/nestjs-backend/vitest.config.ts:17-43`; e2e tests use serial execution in `apps/nestjs-backend/vitest-e2e.config.ts:39-60`.

## Doc 5: Debugging Guide

Create-table bug trace:

1. Reproduce from UI. If it is sidebar create, start at `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-79`. If it is direct add-table behavior, start at `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:47-77`.
2. Confirm client contract. SDK delegates in `packages/sdk/src/model/base.ts:50-52`; OpenAPI posts in `packages/openapi/src/table/create.ts:164-166`.
3. Check backend route. Controller v2/legacy choice is `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`; base-node resource create is `apps/nestjs-backend/src/features/base-node/base-node.service.ts:469-506`.
4. Check defaults. `prepareCreateTableRo` supplies fields/views/records and primary field in `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28`.
5. Check persistence. Legacy DDL is `apps/nestjs-backend/src/features/table/table.service.ts:145-159`; v2 transactions are `packages/v2/core/src/commands/CreateTableHandler.ts:124-196`.
6. Check response rebuild. v2 legacy response assembly is `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:185-263`.
7. Check UI refresh/navigation. Direct hook pushes the new URL in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:66-76`; base-node create submits presence in `apps/nestjs-backend/src/features/base-node/base-node.service.ts:459-464`.

## Doc 6: Change Playbook

Adding a feature end-to-end:

1. Name the user-facing object in domain terms: space, base, base node, table, field, view, record, plugin, dashboard, workflow, share, or permission. Schema anchors are `packages/db-main-prisma/prisma/postgres/schema.prisma:45-229` and `packages/db-main-prisma/prisma/postgres/schema.prisma:918-950`.
2. Find the current UI route and layout. Base features usually enter through `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-110` and `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`.
3. Use or extend shared contracts. Legacy REST contracts live in `packages/openapi/src`; v2 contracts live in `packages/v2/contract-http/src`, with create table as a model in `packages/openapi/src/table/create.ts:69-166` and `packages/v2/contract-http/src/table/createTable.ts:18-49`.
4. Add backend controller/service behavior with decorators and validation, following `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.
5. If v2/core is involved, create command/domain behavior under v2 packages and keep database details behind ports, as in `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`.
6. Add tests at the narrowest useful level, using package scripts from `apps/nestjs-backend/package.json:16-31` or `apps/nextjs-app/package.json:17-24`.

## Doc 7: Interview Walkthrough

Talk track:

"Teable is a collaborative spreadsheet-like database builder. The frontend is a Next.js pages app, globally wrapped in `_app.tsx`, where app providers, env, analytics, Sentry, guide, and route progress are installed (`apps/nextjs-app/src/pages/_app.tsx:57-100`). Base pages server-prefetch data and route by resource type (`apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:47-104`). The backend is NestJS; bootstrap installs global filters, validation, helmet, body limits, Swagger, and CORS (`apps/nestjs-backend/src/bootstrap.ts:21-44`), and `AppModule` composes feature modules (`apps/nestjs-backend/src/app.module.ts:62-109`). Metadata is Prisma-managed with models like `Base`, `TableMeta`, and `Field` (`packages/db-main-prisma/prisma/postgres/schema.prisma:112-229`), while data tables are dynamically created (`apps/nestjs-backend/src/features/table/table.service.ts:145-159`). The newer v2 architecture uses contracts, commands, domain objects, ports, and adapters; create-table shows the full path from v2 HTTP executor to command handler (`packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:10-55`, `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`)."

Pressure answer for "how do you debug a create-table bug?": "I start at the UI path, check whether it used base-node create or direct SDK create, follow OpenAPI or SDK into the Nest controller, confirm permissions/defaults/v2 gate, then inspect either legacy `TableService` or v2 `CreateTableHandler`, and finally check the response rebuild and sidebar presence update." Anchors: `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-79`, `packages/openapi/src/table/create.ts:164-166`, `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`, `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-506`, and `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`.

