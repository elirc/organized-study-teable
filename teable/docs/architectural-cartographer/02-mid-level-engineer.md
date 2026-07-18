# Mid-Level Engineer Guide

## Architecture Diagram

```text
Browser
  |
  | Next pages and React feature components
  | refs: apps/nextjs-app/src/pages/_app.tsx:57-100,
  |       apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-110
  v
Frontend provider/runtime shell
  |
  | AppProvider, SessionProvider, BaseProvider, BaseNodeProvider, TableProvider
  | refs: apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119
  v
SDK + OpenAPI client
  |
  | Base.createTable -> createTable axios
  | refs: packages/sdk/src/model/base.ts:50-52,
  |       packages/openapi/src/table/create.ts:164-166
  v
Nest controllers and guards
  |
  | AuthGuard + PermissionGuard + ZodValidationPipe + feature flags
  | refs: apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:17-68,
  |       apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160
  v
Services and v2 compatibility layer
  |
  | legacy service or TableOpenApiV2Service
  | refs: apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:62-85
  v
v2 command/core or legacy persistence
  |
  | CreateTableCommand -> CreateTableHandler -> ports/repositories/unit of work
  | refs: packages/v2/core/src/commands/CreateTableCommand.ts:134-180,
  |       packages/v2/core/src/commands/CreateTableHandler.ts:75-229
  v
Postgres
  |
  | metadata: Space/Base/TableMeta/Field/BaseNode
  | data: generated physical tables and data-plane models
  | refs: packages/db-main-prisma/prisma/postgres/schema.prisma:112-229,
  |       apps/nestjs-backend/src/features/table/table.service.ts:145-159
```

## TypeScript Type System Deep Dive

Teable uses TypeScript at several contract levels:

- Runtime validation plus inferred request types: `tableRoSchema` is a Zod object, and `ICreateTableRo` is inferred from it in `packages/openapi/src/table/create.ts:69-108`.
- Component props: `BaseNodeAddResourceButtonProps` forces callers to provide permissions and a `createNode` function in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:21-30`.
- Domain value objects: `CreateTableCommand.create()` turns strings into `BaseId`, `TableId`, `DbTableName`, `TableName`, fields, views, and records through `Result` composition in `packages/v2/core/src/commands/CreateTableCommand.ts:134-180`.
- Dependency inversion: `CreateTableHandler` depends on interfaces registered by tokens, not concrete database classes, in `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`.

The pattern is: raw request -> Zod schema -> TypeScript inferred shape -> domain value objects -> port-based persistence. Like a table import, each stage validates the columns before the data is allowed into the next sheet.

## State Management Deep Dive

One important state home is the base/table provider stack:

- SSR fetches the base and permission into a `QueryClient` in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:52-73`.
- The page attaches `BaseLayout` through `getLayout` in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:106-108`.
- `BaseLayout` passes `dehydratedState` into `AppProvider` and wraps the UI in `SessionProvider`, `BaseProvider`, `BaseNodeProvider`, and `TableProvider` in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`.
- Local UI state still uses Zustand for smaller preferences. For example, sidebar visibility is persisted with `create` and `persist` in `apps/nextjs-app/src/features/app/components/sidebar/useSidebarStore.ts:1-22`.

Strong mental model: React Query owns server cache, SDK providers expose app-specific context, and Zustand stores small UI preferences. Do not put server truth into a local store unless there is an explicit sync path.

## API Contract Map

- Legacy REST table create: `CREATE_TABLE = '/base/{baseId}/table/'` plus route registration and axios call live in `packages/openapi/src/table/create.ts:131-166`.
- Legacy controller: `@Post()` on the base table controller validates `tableRoSchema`, applies `TablePipe`, and dispatches v2 or legacy in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.
- v2 DTO contract: `ICreateTableRequestDto`, response DTO, schema, and mapper live in `packages/v2/contract-http/src/table/createTable.ts:18-49`.
- v2 endpoint executor: raw body -> `CreateTableCommand.create()` -> command bus -> DTO mapping in `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:10-55`.
- v2 action-style route constants exist in the v2 contract: `/tables/createTables` is defined in `packages/v2/contract-http/src/contract.ts:79-155`. This coexists with legacy REST-like paths.

## Component Interaction Map

```text
_app.tsx
  AppProviders
    page.getLayout
      BaseLayout
        AppProvider
          SessionProvider
            BaseProvider
              BaseNodeProvider
                TableProvider
                  BaseLayoutInner
                    Sidebar
                      BaseSideBar
                        BaseNodeTree
                          BaseNodeAddResourceButton
                    page content
                      TablePage
                        View
                          GridView/FormView/KanbanView/GalleryView/CalendarView/PluginView
```

Line anchors: `_app.tsx` layout call in `apps/nextjs-app/src/pages/_app.tsx:61-97`, `BaseLayout` providers in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`, sidebar placement in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:50-74`, resource menu in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:177-195`, and view dispatch in `apps/nextjs-app/src/features/app/blocks/view/View.tsx:63-82`.

## Full-Stack Feature Trace: Create Table

1. User opens the base sidebar menu. The button receives permission booleans and `createNode` from its parent in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:21-42`.
2. The "create blank" menu item builds a base-node request with `resourceType: Table`, default fields, grid view, and a unique name in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-79`.
3. Nest receives `POST /base/:baseId/node` in `apps/nestjs-backend/src/features/base-node/base-node.controller.ts:145-157`; it checks `base|read`, base-node create permissions, prepares v2 canary headers for table nodes, then calls the service.
4. The service creates the underlying resource first. For tables, it prepares defaults and chooses v2 or legacy table service in `apps/nestjs-backend/src/features/base-node/base-node.service.ts:469-506`.
5. If v2 is active, `TableOpenApiV2Service.createTable()` gets the v2 container, command bus, execution context, normalizes legacy request shape, calls `executeCreateTableEndpoint`, and rebuilds a legacy response in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:62-85`.
6. The v2 endpoint validates and executes a command in `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:10-55`.
7. `CreateTableCommand.create()` validates raw input and builds domain types/specs in `packages/v2/core/src/commands/CreateTableCommand.ts:134-180`.
8. `CreateTableHandler` loads foreign references, builds the table aggregate, runs plugins, writes metadata, begins schema operation lifecycle, writes data schema/records, handles failure, completes lifecycle, publishes domain events, and returns the result in `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`.
9. The base-node service writes the base tree entry with `resourceId`, order, parent, and creator, then submits a presence event in `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-467`.
10. The UI sees the new node/table through SDK data and realtime/presence paths; the direct `useAddTable` flow also navigates to the new table URL after receiving `defaultViewId` in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:59-76`.

## Diff Reading Exercise

Hypothetical change: a PR adds a "create table from CSV" button that directly calls `axios.post('/api/base/' + baseId + '/table')` from a React component.

Review it like this:

1. Contract check: ask why it bypasses the shared OpenAPI client in `packages/openapi/src/table/create.ts:164-166`.
2. Schema/default check: verify it still goes through `TablePipe` and `prepareCreateTableRo`, because defaults and primary-field validation live in `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28`.
3. Permission check: ensure the backend route has `@Permissions('table|create')` like `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-155`.
4. v2 compatibility check: ensure it does not accidentally skip `@UseV2Feature('createTable')` in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.
5. UI state check: if it creates a base node, ensure it uses the base-node path so the resource appears in the sidebar tree, matching `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-467`.

## Non-Obvious Patterns

- Legacy compatibility wrapper: v2 create-table returns a domain DTO, but the legacy API expects fields/views/records. `TableOpenApiV2Service` rebuilds that shape in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:185-203`.
- Two-step table creation: metadata and data schema are not one simple DB insert. Legacy `TableService` writes `TableMeta`, creates a physical data table, and updates provision state in `apps/nestjs-backend/src/features/table/table.service.ts:120-179`.
- Provider-heavy UI: base/table pages depend on nested providers in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`, so components often pull context through SDK hooks rather than receiving everything as props.
- Permission decorators are declarative; global guards do the work. Route annotations in `apps/nestjs-backend/src/features/base-node/base-node.controller.ts:145-157` only matter because guards inspect metadata, as shown in `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:117-129`.

## Mid-Level Socratic Checkpoint

1. Why does the app have both legacy OpenAPI and v2 contract-http layers?
2. What would break if table creation wrote the base node before creating the table resource?
3. Why are default fields/views/records applied in a backend pipe/helper instead of only in the UI?
4. How does React Query SSR hydration relate to `AppProvider`?
5. What is the difference between validation at `tableRoSchema` and validation in `CreateTableCommand.create()`?
6. Why does v2 core depend on ports instead of Prisma services?
7. What risks exist at the metadata/data-table consistency boundary?
8. How would you trace a permission failure on create table?

How to self-grade:

- Strong answers cite the contract and handler layers: `packages/openapi/src/table/create.ts:131-166`, `packages/v2/contract-http/src/table/createTable.ts:18-49`, and `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:10-55`.
- Strong answers identify base-node creation order from `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-467`.
- Strong answers connect backend defaults to `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28`.
- Strong answers explain port injection with `packages/v2/core/src/commands/CreateTableHandler.ts:47-73` and consistency risks with `apps/nestjs-backend/src/features/table/table.service.ts:155-177`.

