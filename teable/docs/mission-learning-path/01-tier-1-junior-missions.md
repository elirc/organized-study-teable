# Tier 1: Junior Missions

### Mission 1: The App's Heartbeat
**Tier:** Junior
**Time Estimate:** 35 minutes
**Goal:** Trace how the backend process starts and becomes an HTTP server.
**The Concept:** Entry points are the heartbeat. In Teable terms, `index.ts` is the first base you open; `bootstrap.ts` loads the fields, views, permissions, and table data around it.
**Design Intent Before You Read the Code:** Read `apps/nestjs-backend/src/index.ts` and `apps/nestjs-backend/src/bootstrap.ts`. `index.ts` should stay thin; `bootstrap.ts` should wire global app behavior. If this is messy, every request becomes harder to reason about.
**Find It In The Code:** Open `apps/nestjs-backend/src/index.ts:1-46` and `apps/nestjs-backend/src/bootstrap.ts:21-88`.

```ts
// apps/nestjs-backend/src/index.ts:1-15
import './instrument';      // load observability before Nest exists
import './tracing';         // tracing must be active before app creation
import { bootstrap } from './bootstrap';

let app: INestApplication | undefined;

async function main() {
  app = await bootstrap();  // delegate all real startup work
}

main();                     // process heartbeat starts here
```

```ts
// apps/nestjs-backend/src/bootstrap.ts:21-44
app.useGlobalFilters(new GlobalExceptionFilter(...)); // every thrown error is shaped consistently
app.useGlobalPipes(new ValidationPipe(...));          // DTO/class validation runs globally
app.use(helmet({ hsts: false }));                     // security headers, with HSTS delegated to WAF
app.use(json({ limit: '50mb' }));                     // upload/import-shaped requests need larger JSON
if (securityWebConfig?.cors.enabled) app.enableCors();// config controls cross-origin behavior
```

**The Aha Moment:** A controller method is never the real beginning of a request; global bootstrap code has already shaped it.
**Socratic Checkpoint:** 1. Why import tracing before `bootstrap()`? 2. What does `ValidationPipe` do globally? 3. Why is HSTS disabled here? 4. Where is the port chosen? 5. What would you inspect if Swagger disappeared?
How to self-grade: Strong answers cite `apps/nestjs-backend/src/index.ts:1-15`, `apps/nestjs-backend/src/bootstrap.ts:21-44`, and `apps/nestjs-backend/src/bootstrap.ts:67-75`.
**Connects To:** Mission 5, because routes only make sense after global bootstrap; Mission 13, because middleware and guards are part of the request chain.

### Mission 2: The Folder Mental Map
**Tier:** Junior
**Time Estimate:** 40 minutes
**Goal:** Build a map of the monorepo's major responsibilities.
**The Concept:** A monorepo is a base with many tables. Each package is a table; imports are links between them.
**Design Intent Before You Read the Code:** Start with workspace declarations, then read app package files. Apps own running products; packages own shared contracts, SDK, database schemas, UI, and v2 architecture.
**Find It In The Code:** Open `pnpm-workspace.yaml:1-5`, `package.json:7-33`, `apps/nextjs-app/package.json:17-190`, and `apps/nestjs-backend/package.json:11-214`.

```yaml
# pnpm-workspace.yaml:1-5
packages:
  - 'apps/*'          # runnable applications
  - 'packages/*'      # shared packages
  - 'packages/v2/*'   # newer v2 package family
  - 'plugins'         # plugin workspace
  - '!apps/electron'  # excluded workspace
```

```json
// package.json:16-23
"dev:v2": "pnpm -r --parallel --stream -F @teable/formula -F './packages/v2/*' dev",
"build:v2": "pnpm -r --parallel --stream -F @teable/formula -F './packages/v2/*' build",
"g:test": "pnpm g:test-e2e && pnpm g:test-unit"
```

**The Aha Moment:** The repo is not organized by file type; it is organized by running apps and reusable system boundaries.
**Socratic Checkpoint:** 1. Which folders are runnable apps? 2. Which packages define API contracts? 3. Where are v2 packages declared? 4. Which scripts run all tests? 5. Why exclude `apps/electron`?
How to self-grade: Strong answers cite workspace and package files and can explain why `apps/nextjs-app` depends on `@teable/openapi`, `@teable/sdk`, and `@teable/ui-lib` from `apps/nextjs-app/package.json:84-190`.
**Connects To:** Mission 3, because shared packages define typed contracts; Mission 12, because API boundaries live in packages.

### Mission 3: TypeScript Is a Contract
**Tier:** Junior
**Time Estimate:** 45 minutes
**Goal:** Understand how request schemas become TypeScript types.
**The Concept:** A schema is the table design before any records are allowed in. Teable uses Zod schemas as both runtime validation and type source.
**Design Intent Before You Read the Code:** The table create contract should describe output shape, request shape, route metadata, and client call. If these drift, frontend/backend agreement weakens.
**Find It In The Code:** Open `packages/openapi/src/table/create.ts:69-166`.

```ts
// packages/openapi/src/table/create.ts:69-108
export const tableRoSchema = tableFullVoSchema
  .omit({ id: true, lastModifiedTime: true, defaultViewId: true }) // clients do not send server-owned fields
  .partial({ name: true, dbTableName: true })                      // backend can default these
  .extend({
    fields: createFieldRoSchema.array().optional(),                // table columns
    views: viewRoSchema.array().optional(),                        // table presentations
    records: createRecordsRoSchema.shape.records.optional(),        // optional seed records
  });

export type ICreateTableRo = z.infer<typeof tableRoSchema>;         // TS follows runtime schema
```

```ts
// packages/openapi/src/table/create.ts:131-166
export const CREATE_TABLE = '/base/{baseId}/table/';
export const createTable = async (baseId: string, tableRo: ICreateTableRo = {}) => {
  return axios.post<ITableFullVo>(urlBuilder(CREATE_TABLE, { baseId }), tableRo);
};
```

**The Aha Moment:** Good TypeScript does not just describe data; it keeps frontend, backend, docs, and tests speaking the same language.
**Socratic Checkpoint:** 1. Which fields are omitted from create input? 2. Why is `name` optional? 3. What does `z.infer` buy us? 4. Where is the URL template? 5. What response type does axios expect?
How to self-grade: Strong answers cite `packages/openapi/src/table/create.ts:69-108` and `packages/openapi/src/table/create.ts:131-166`.
**Connects To:** Mission 6, because props are also contracts; Mission 12, because full API contracts build on this.

### Mission 4: Your First React Component
**Tier:** Junior
**Time Estimate:** 35 minutes
**Goal:** Read a simple component that dispatches by domain type.
**The Concept:** A view dispatcher is like choosing which table view to open: grid, form, kanban, gallery, calendar, or plugin.
**Design Intent Before You Read the Code:** The component should avoid business logic and select the correct UI from current view state. If it grows too much, each view type becomes coupled.
**Find It In The Code:** Open `apps/nextjs-app/src/features/app/blocks/view/View.tsx:23-82`.

```tsx
// apps/nextjs-app/src/features/app/blocks/view/View.tsx:23-32
export const View = (props: IViewBaseProps) => {
  const view = useView();                  // current view from provider
  const views = useViews();                // full list for empty state
  const viewType = view?.type;             // domain enum drives rendering
  const { connection } = useConnection();  // realtime query readiness
  const tableId = useTableId();            // current table anchor

// apps/nextjs-app/src/features/app/blocks/view/View.tsx:63-82
  const getViewComponent = () => {
    switch (viewType) {
      case ViewType.Grid: return <GridView {...props} />;
      case ViewType.Form: return <FormView />;
      case ViewType.Kanban: return <KanbanView />;
      case ViewType.Gallery: return <GalleryView />;
      case ViewType.Calendar: return <CalendarView />;
      case ViewType.Plugin: return <PluginView />;
      default: return null;
    }
  };
  return getViewComponent();
};
```

**The Aha Moment:** A good dispatcher is boring: it maps domain state to a component and leaves details elsewhere.
**Socratic Checkpoint:** 1. Where does `viewType` come from? 2. Why does `GridView` receive props? 3. Why might `default` return null? 4. What does the empty-state query check use? 5. Which provider probably supplies `useView()`?
How to self-grade: Strong answers cite `apps/nextjs-app/src/features/app/blocks/view/View.tsx:23-82` and provider scope in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`.
**Connects To:** Mission 9, because state has a provider home; Mission 16, because dispatching by composition is intentional.

### Mission 5: Your First Node.js Route
**Tier:** Junior
**Time Estimate:** 40 minutes
**Goal:** Read a Nest route with validation, permission, and feature switching.
**The Concept:** A backend route is a guarded gate into the base. It validates the record, checks permissions, then chooses the right service.
**Design Intent Before You Read the Code:** Controller methods should be thin. They should not perform persistence directly.
**Find It In The Code:** Open `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.

```ts
// apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160
@Post()
@UseV2Feature('createTable') // feature gate/canary can set cls.useV2
@Permissions('table|create') // PermissionGuard enforces action
async createTable(
  @Param('baseId') baseId: string,
  @Body(new ZodValidationPipe(tableRoSchema), TablePipe) createTableRo: ICreateTableWithDefault
): Promise<ITableFullVo> {
  if (this.cls.get('useV2')) {
    return await this.tableOpenApiV2Service.createTable(baseId, createTableRo); // new path
  }
  return await this.tableOpenApiService.createTable(baseId, createTableRo);     // legacy path
}
```

**The Aha Moment:** The method body is tiny because decorators and pipes carry much of the route contract.
**Socratic Checkpoint:** 1. What validates the body? 2. What fills defaults? 3. What checks permission? 4. What flips to v2? 5. Why should this method not call Prisma?
How to self-grade: Strong answers connect this controller to `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28` and `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:117-129`.
**Connects To:** Mission 13, because decorators need guards; Mission 14, because this route is in the end-to-end trace.

### Mission 6: Props Are a Typed Contract
**Tier:** Junior
**Time Estimate:** 30 minutes
**Goal:** Read component props as an interface between parent and child.
**The Concept:** Props are fields on a table: if the schema says a field exists, every record must honor it.
**Design Intent Before You Read the Code:** The add-resource button should not own global permission logic; it should receive permission results and a mutation callback.
**Find It In The Code:** Open `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:21-42`.

```tsx
// apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:21-30
interface BaseNodeAddResourceButtonProps {
  parentId?: string;                                // optional folder parent
  canCreateFolder?: boolean;                       // permission-derived UI state
  canCreateTable?: boolean;
  canCreateDashboard?: boolean;
  canCreateWorkflow?: boolean;
  canCreateApp?: boolean;
  createNode: (params: ICreateBaseNodeRo) => Promise<void>; // parent performs mutation
  children: React.ReactNode;                       // caller controls trigger UI
}
```

**The Aha Moment:** Props describe what this component needs, not how the whole app works.
**Socratic Checkpoint:** 1. Which prop is the mutation boundary? 2. Which props are permission flags? 3. Why is `parentId` optional? 4. Why pass `children`? 5. What type describes create-node params?
How to self-grade: Strong answers cite `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:21-42`.
**Connects To:** Mission 7, because those props become data sent into the app; Mission 15, because diff reviews start at changed contracts.

### Mission 7: Following Data Into the App
**Tier:** Junior
**Time Estimate:** 50 minutes
**Goal:** Trace how server data enters a base page.
**The Concept:** SSR prefetch is like opening a base with important tables already loaded, so the UI does not start empty.
**Design Intent Before You Read the Code:** The base route should fetch base identity and permissions before rendering table/dashboard/workflow content.
**Find It In The Code:** Open `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:47-104`.

```tsx
// apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:47-73
export const getServerSideProps = withEnv(
  ensureLogin(
    withAuthSSR(async (context, ssrApi) => {
      const { baseId, slug, ...queryParams } = context.query;
      const queryClient = new QueryClient();        // server-side cache
      const base = await handleBase(baseId as string, ssrApi, queryClient);
      const parsed = parseBaseSlug(slug as string[]);
      await Promise.all([
        queryClient.fetchQuery({ queryKey: ReactQueryKeys.base(baseId as string), queryFn: () => base }),
        queryClient.fetchQuery({ queryKey: ReactQueryKeys.getBasePermission(baseId as string), queryFn: () => ssrApi.getBasePermission(baseId as string) }),
      ]);
```

```tsx
// apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:91-104
switch (parsed.resourceType) {
  case BaseNodeResourceType.Table: return getTableServerSideProps(ctx, parsed, queryParams);
  case BaseNodeResourceType.Dashboard: return getDashboardServerSideProps(ctx, parsed);
  case BaseNodeResourceType.Workflow: return getWorkflowServerSideProps(ctx, parsed);
  default: return { notFound: true };
}
```

**The Aha Moment:** The route does not render a table immediately; it builds enough context to choose the correct resource path.
**Socratic Checkpoint:** 1. What wrappers surround SSR? 2. What data is fetched before dispatch? 3. What parses the slug? 4. Which resource types are supported? 5. Where does layout attach?
How to self-grade: Strong answers cite `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:47-110`.
**Connects To:** Mission 8, because navigation depends on slug parsing; Mission 9, because fetched data becomes provider state.

### Mission 8: Navigation Is the App's Skeleton
**Tier:** Junior
**Time Estimate:** 45 minutes
**Goal:** Understand page-level routing and layout attachment.
**The Concept:** Navigation is the base tree. If the path points to the wrong resource type, the UI opens the wrong view.
**Design Intent Before You Read the Code:** The base route should convert URL slug into resource type and choose the matching page component.
**Find It In The Code:** Open `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-45` and `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:106-110`.

```tsx
// apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-45
const UnifiedBasePage = (props) => {
  const { resourceType } = useBaseResource(); // parsed from route/context
  switch (resourceType) {
    case BaseNodeResourceType.Table: return <TablePage {...props} />;
    case BaseNodeResourceType.Dashboard: return <DashBoardPage />;
    case BaseNodeResourceType.Workflow: return <WorkflowPage />;
    case BaseNodeResourceType.App: return <div>App Page</div>;
    default: return <CommunityPage />;
  }
};

// apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:106-110
UnifiedBasePage.getLayout = function getLayout(page, pageProps) {
  return <BaseLayout {...pageProps}>{page}</BaseLayout>; // route content enters base shell
};
```

**The Aha Moment:** Routing picks the resource; layout supplies the working environment.
**Socratic Checkpoint:** 1. Which hook gives `resourceType`? 2. Which route types render custom pages? 3. Why is `BaseLayout` attached at page level? 4. What renders for unknown resource types? 5. Why does `TablePage` receive props?
How to self-grade: Strong answers cite `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-45` and `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:106-110`.
**Connects To:** Mission 14, because create-table navigation must produce a URL this route understands.

