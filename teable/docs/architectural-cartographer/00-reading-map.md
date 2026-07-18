# Reading Map

## Mental Model

Teable is a collaborative database builder where users organize data into spaces, bases, base nodes, tables, fields, views, and records. The frontend is a Next.js pages app that wraps pages in provider-heavy layouts, server-prefetches data with React Query, and calls typed SDK/OpenAPI functions. The backend is a Nest app that composes many feature modules, enforces auth and permissions globally, serves the Next app, and persists metadata in Prisma-managed tables while record data lives in dynamic Postgres tables. A v2 architecture is being introduced through source-visible packages with domain models, commands, ports, HTTP contracts, and adapters; the create-table path already bridges legacy APIs into v2 commands. Evidence: workspace shape in `pnpm-workspace.yaml:1-5`, frontend app bootstrap in `apps/nextjs-app/src/pages/_app.tsx:57-100`, backend bootstrap in `apps/nestjs-backend/src/bootstrap.ts:46-88`, metadata models in `packages/db-main-prisma/prisma/postgres/schema.prisma:112-160`, and v2 handler flow in `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`.

## Top 10 Files To Read In Order

1. `package.json:1-42`
   Why read it now: it names the repo, workspace scripts, engines, package manager, and v2 build commands.
   Understand first: this is a pnpm monorepo, not one app.
   Explain after reading: how `dev:v2`, `build:v2`, `g:test`, and `g:typecheck` differ.

2. `README.md:113-159`
   Why read it now: it gives the human setup path and app structure.
   Understand first: the backend starts the frontend during local dev.
   Explain after reading: why `apps/nextjs-app/README.md:1-4` says the frontend is not started separately.

3. `apps/nestjs-backend/src/index.ts:1-46`
   Why read it now: it is the backend process entry.
   Understand first: instrumentation/tracing are imported before bootstrap.
   Explain after reading: how HMR disposal tries to close the app.

4. `apps/nestjs-backend/src/bootstrap.ts:21-88`
   Why read it now: it shows global filters, validation, helmet, body limits, CORS, Swagger, port selection, and logging.
   Understand first: middleware and global pipes shape every controller.
   Explain after reading: what happens before a controller method receives a request.

5. `apps/nestjs-backend/src/app.module.ts:62-150`
   Why read it now: it reveals backend feature boundaries.
   Understand first: Nest modules are composition units.
   Explain after reading: which modules probably own table, base, auth, share, and v2 behavior.

6. `apps/nextjs-app/src/pages/_app.tsx:57-100`
   Why read it now: it shows the global frontend wrapper.
   Understand first: page-level `getLayout` controls layout composition.
   Explain after reading: where env, user, analytics, Sentry, theme, guide, and route progress enter the UI.

7. `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-110`
   Why read it now: it is the main base/table route.
   Understand first: `slug` determines whether the page shows a table, dashboard, workflow, or community page.
   Explain after reading: how server-side auth, env injection, base loading, permission prefetch, and layout attachment cooperate.

8. `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:78-123`
   Why read it now: most base/table components depend on these providers.
   Understand first: providers are dependency scopes in React.
   Explain after reading: how `AppProvider`, `SessionProvider`, `AnchorContext`, `BaseProvider`, `BaseNodeProvider`, and `TableProvider` form a runtime shell.

9. `packages/openapi/src/table/create.ts:69-166`
   Why read it now: it shows the typed API contract and client call in one file.
   Understand first: Zod schemas are both validation and type source.
   Explain after reading: why table creation has a request schema, route registration, and axios call together.

10. `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`
    Why read it now: it is a small controller with permission, validation, and v2 switching.
    Understand first: decorators add behavior outside the method body.
    Explain after reading: when the request uses v2 and when it uses the legacy service.

11. `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-506`
    Why read it now: it shows the difference between creating a table resource and creating a node in the base tree.
    Understand first: a base node is navigation/organization metadata.
    Explain after reading: why `resource.id` and `baseNode.resourceId` are separate.

12. `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:10-55`
    Why read it now: it translates HTTP-ish input into a v2 command execution result.
    Understand first: `neverthrow` results replace thrown exceptions inside v2.
    Explain after reading: where validation, command execution, and DTO mapping happen.

13. `packages/v2/core/src/commands/CreateTableCommand.ts:123-180`
    Why read it now: it turns raw input into value objects and specs.
    Understand first: commands validate before handlers mutate anything.
    Explain after reading: how `baseId`, `tableId`, `dbTableName`, table name, fields, views, and records become typed domain inputs.

14. `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`
    Why read it now: it is the richest create-table architecture anchor.
    Understand first: injected ports hide persistence details from core.
    Explain after reading: why meta and data transactions are separated, where plugins guard behavior, and how events are published.

15. `packages/db-main-prisma/prisma/postgres/schema.prisma:112-160`
    Why read it now: it shows Base and TableMeta persistence.
    Understand first: metadata describes the user's database app.
    Explain after reading: how `Base` owns many `TableMeta` rows.

16. `packages/db-main-prisma/prisma/postgres/schema.prisma:192-229`
    Why read it now: fields are central to Teable's product.
    Understand first: a field is both UI config and database-column metadata.
    Explain after reading: why `type`, `cellValueType`, `dbFieldType`, `dbFieldName`, lookup flags, and table relation coexist.

## Three Most Important Data Flows

1. Base page load: a request to `/base/[baseId]/[[...slug]]` goes through `withEnv`, `ensureLogin`, and `withAuthSSR`, loads base data and permissions, then dispatches by parsed resource type in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:47-104`; `BaseLayout` then establishes runtime providers in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`.

2. Create table from UI: the sidebar menu creates a table node request with default fields/views in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-79`; the backend route handles `POST /base/:baseId/node` in `apps/nestjs-backend/src/features/base-node/base-node.controller.ts:145-157`; the service creates the table resource and base node in `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-506`; v2 create-table uses `TableOpenApiV2Service` in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:62-85`.

3. Legacy direct table creation: `useAddTable` calls `base.createTable()` and navigates to the new table URL in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:47-77`; SDK `Base.createTable()` delegates to OpenAPI in `packages/sdk/src/model/base.ts:50-52`; OpenAPI posts to `/base/{baseId}/table/` in `packages/openapi/src/table/create.ts:131-166`; the controller chooses v2 or legacy in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.

## Pre-Reading Checklist

1. Can I explain what a pnpm workspace is using `pnpm-workspace.yaml:1-5`?
2. Can I name the frontend and backend apps from `README.md:113-127`?
3. Can I explain why `apps/nextjs-app/README.md:1-4` says the backend starts the web app?
4. Can I distinguish a Teable space, base, table, field, view, and record using schema anchors in `packages/db-main-prisma/prisma/postgres/schema.prisma:45-229`?
5. Can I identify the main backend module list in `apps/nestjs-backend/src/app.module.ts:62-109`?
6. Can I explain what `_app.tsx` wraps globally in `apps/nextjs-app/src/pages/_app.tsx:57-100`?
7. Can I identify where React Query server data is prefetched in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:52-73`?
8. Can I explain why permissions appear as decorators in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-155` but execute in guards like `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:21-129`?
9. Can I describe why `packages/openapi/src/table/create.ts:69-166` contains both schema and client call?
10. Can I point to where v2 commands use injected ports instead of direct Prisma imports in `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`?

## Red Flags Checklist

1. A new frontend feature bypasses `@teable/openapi`/`@teable/sdk` and hand-builds axios paths, even though table creation uses shared contracts in `packages/openapi/src/table/create.ts:131-166`.
2. A route adds permissions in comments but not through decorators like `@Permissions('table|create')` in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-155`.
3. A v2 core file imports Prisma, Knex, or Nest directly instead of relying on ports like those injected in `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`.
4. A change mutates data tables but does not consider table schema lifecycle/failure states like `beginTableSchemaOperation`, `failTableSchemaOperation`, and `completeTableSchemaOperation` in `packages/v2/core/src/commands/CreateTableHandler.ts:124-221`.
5. A frontend page assumes providers exist without checking `BaseLayout` provider scope in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`.
6. A change adds public env data without reviewing `window.__TE__` injection in `apps/nextjs-app/src/pages/_app.tsx:81-88`.
7. A test imports v2 package `dist` output accidentally, despite Vitest source conditions in `apps/nestjs-backend/vitest.config.ts:7-15` and `apps/nextjs-app/vitest.config.ts:7-15`.
8. A database change updates `TableMeta` but forgets the dynamic data table behavior visible in `apps/nestjs-backend/src/features/table/table.service.ts:145-159`.
9. A create-table change forgets default fields/views/records prepared in `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28`.
10. A security-sensitive endpoint uses session cookies but ignores cross-site protections enforced for unsafe `/api/` requests in `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:36-62`.

