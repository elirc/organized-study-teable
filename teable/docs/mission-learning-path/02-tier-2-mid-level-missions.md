# Tier 2: Mid-Level Missions

### Mission 9: State Has a Home and a Reason
**Tier:** Mid-Level
**Time Estimate:** 55 minutes
**Goal:** Identify where server state, provider state, and local UI state live.
**The Concept:** In Teable, not every value belongs in the same table. Some data is server truth, some is route context, some is a user preference.
**Design Intent Before You Read the Code:** Server data should enter through React Query/SSR and SDK providers; local preferences can use Zustand.
**Find It In The Code:** Open `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:52-73`, `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`, and `apps/nextjs-app/src/features/app/components/sidebar/useSidebarStore.ts:1-22`.

```tsx
// apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:52-73
const queryClient = new QueryClient();           // server-side cache container
await Promise.all([
  queryClient.fetchQuery({ queryKey: ReactQueryKeys.base(baseIdStr), queryFn: () => base }),
  queryClient.fetchQuery({ queryKey: ReactQueryKeys.getBasePermission(baseIdStr), queryFn: () => ssrApi.getBasePermission(baseIdStr) }),
]);

// apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:93-119
<AppProvider dehydratedState={dehydratedState}>  // hydrates server cache into client app
  <SessionProvider user={user}>
    <BaseProvider>
      <BaseNodeProvider>
        <TableProvider serverData={tableServerData}>{children}</TableProvider>
      </BaseNodeProvider>
    </BaseProvider>
  </SessionProvider>
</AppProvider>
```

**The Aha Moment:** State placement is an architectural decision, not a convenience choice.
**Socratic Checkpoint:** 1. What data is server-prefetched? 2. Which provider receives `dehydratedState`? 3. Which provider owns user context? 4. What state should not live in Zustand? 5. Why persist sidebar visibility locally?
How to self-grade: Strong answers cite SSR and provider lines plus Zustand persistence in `apps/nextjs-app/src/features/app/components/sidebar/useSidebarStore.ts:1-22`.
**Connects To:** Mission 10, because hooks are state access doors; Mission 14, because full-stack traces depend on knowing state homes.

### Mission 10: The Custom Hook Ecosystem
**Tier:** Mid-Level
**Time Estimate:** 60 minutes
**Goal:** Read a custom hook that combines translations, SDK state, naming, API call, and navigation.
**The Concept:** A custom hook is a reusable recipe. In Teable terms, it is a saved view over several linked tables.
**Design Intent Before You Read the Code:** Hooks should hide reusable orchestration without hiding too much domain behavior.
**Find It In The Code:** Open `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:10-77`.

```tsx
// apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:47-77
export function useAddTable() {
  const base = useBase();                       // SDK model for current base
  const baseId = useBaseId() as string;         // routing/domain anchor
  const tables = useTables();                   // existing names for uniqueness
  const router = useRouter();
  const fieldRos = useDefaultFields();          // default field recipe
  return useCallback(async () => {
    const uniqueName = getUniqName(t('table.newTableLabel'), tables.map((table) => table.name));
    const tableData = (await base.createTable({ name: uniqueName, views: [{ name: t('view.category.table'), type: ViewType.Grid }], fields: fieldRos })).data;
    const url = getNodeUrl({ baseId, resourceType: BaseNodeResourceType.Table, resourceId: tableData.id, viewId: tableData.defaultViewId });
    if (url) router.push(url, undefined, { shallow: true });
  }, [t, tables, base, fieldRos, router, baseId]);
}
```

**The Aha Moment:** A hook can be the cleanest place for cross-cutting UI orchestration, but its dependencies reveal performance and correctness risks.
**Socratic Checkpoint:** 1. What does this hook read from SDK context? 2. What does it send to backend? 3. Why use `getUniqName`? 4. Where does navigation happen? 5. Which dependency might be unstable?
How to self-grade: Strong answers cite `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:47-77` and note `fieldRos` is produced by `useDefaultFields()` in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:10-45`.
**Connects To:** Mission 11, because hooks often perform side effects; Mission 21, because unstable dependencies can affect performance.

### Mission 11: Side Effects Are Promises to the System
**Tier:** Mid-Level
**Time Estimate:** 50 minutes
**Goal:** Identify side effects in UI and backend flows.
**The Concept:** A side effect is a promise that something outside the current function changes: URL, DB, cache, realtime presence, or browser globals.
**Design Intent Before You Read the Code:** Side effects must be intentional and visible.
**Find It In The Code:** Open `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:59-76`, `apps/nestjs-backend/src/features/base-node/base-node.service.ts:445-464`, and `apps/nextjs-app/src/pages/_app.tsx:81-88`.

```tsx
// apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:59-76
const tableData = (await base.createTable(...)).data; // network side effect
const url = getNodeUrl(...);                          // route calculation
if (url) router.push(url, undefined, { shallow: true }); // browser navigation side effect
```

```ts
// apps/nestjs-backend/src/features/base-node/base-node.service.ts:445-464
const entry = await this.prismaService.baseNode.create({ data: {...} }); // DB write
this.presenceHandler(baseId, (presence) => {
  presence.submit({ event: 'create', data: { ...vo } });                 // realtime side effect
});
```

**The Aha Moment:** Side effects are not bad; untracked side effects are bad.
**Socratic Checkpoint:** 1. Which side effects happen in `useAddTable`? 2. Which side effects happen in base-node create? 3. Why is `window.__TE__` a side effect? 4. How would you test navigation? 5. How would you test presence submission?
How to self-grade: Strong answers cite all three referenced ranges and identify network, DB, realtime, navigation, and global browser writes.
**Connects To:** Mission 14, because full-stack tracing is side-effect tracing; Mission 19, because bugs often hide in side effects.

### Mission 12: The Full API Contract
**Tier:** Mid-Level
**Time Estimate:** 65 minutes
**Goal:** Compare legacy OpenAPI and v2 HTTP contract styles.
**The Concept:** API contracts are the shared menu between frontend and backend. Legacy paths are like table-specific tabs; v2 action paths are named commands.
**Design Intent Before You Read the Code:** Contracts must define input, output, error shape, and route names without depending on a specific server framework.
**Find It In The Code:** Open `packages/openapi/src/table/create.ts:131-166`, `packages/v2/contract-http/src/table/createTable.ts:18-49`, and `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:10-55`.

```ts
// packages/openapi/src/table/create.ts:131-166
export const CREATE_TABLE = '/base/{baseId}/table/';       // legacy REST-ish route
export const createTable = async (baseId: string, tableRo: ICreateTableRo = {}) => {
  return axios.post<ITableFullVo>(urlBuilder(CREATE_TABLE, { baseId }), tableRo);
};

// packages/v2/contract-http/src/table/createTable.ts:18-49
export type ICreateTableRequestDto = ICreateTableCommandInput; // command-shaped input
export interface ICreateTableResponseDataDto {
  table: ITableDto;                                           // domain DTO, not legacy full VO
  events: Array<IDomainEventDto>;
}
```

**The Aha Moment:** v2 contracts describe actions and domain results; legacy OpenAPI describes existing REST/VO compatibility.
**Socratic Checkpoint:** 1. What is the legacy path? 2. What does v2 return besides table? 3. Where are errors mapped? 4. Why is v2 framework-independent? 5. What compatibility work remains in Nest?
How to self-grade: Strong answers cite `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:19-55` for validation/execution/error mapping and `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:185-203` for compatibility response rebuilding.
**Connects To:** Mission 14, because the trace crosses both contract styles; Mission 18, because contract style reveals architecture decisions.

### Mission 13: The Middleware Chain
**Tier:** Mid-Level
**Time Estimate:** 60 minutes
**Goal:** Trace request protection before business logic.
**The Concept:** Middleware and guards are the locked doors before a base opens. Some check origin, some check identity, some check permissions.
**Design Intent Before You Read the Code:** Unsafe session requests need CSRF protection, identities need authentication, and actions need permission checks.
**Find It In The Code:** Open `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:19-62`, `apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:17-68`, and `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:21-129`.

```ts
// apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:36-62
if (!UNSAFE_METHODS.has(req.method.toUpperCase())) return false; // read methods skip CSRF
if (!req.originalUrl.startsWith('/api/')) return false;          // only API routes
if (!this.hasSessionCookie(req)) return false;                   // only browser session auth
return !this.hasBearerAuth(req);                                 // token clients are separate

// apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:17-23
export class AuthGuard extends PassportAuthGuard([
  'session', ACCESS_TOKEN_STRATEGY_NAME, JWT_TOKEN_STRATEGY_NAME, ANONYMOUS_STRATEGY_NAME,
]) {}
```

**The Aha Moment:** Security is layered; no single guard owns every risk.
**Socratic Checkpoint:** 1. Which methods are unsafe? 2. Why skip bearer auth in CSRF middleware? 3. Which strategies does AuthGuard try? 4. How does PermissionGuard find a resource ID? 5. What decorator supplies required actions?
How to self-grade: Strong answers cite CSRF conditions, AuthGuard strategies, and `PERMISSIONS_KEY` lookup in `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:117-129`.
**Connects To:** Mission 22, because security audit starts here; Mission 14, because create table passes through these doors.

### Mission 14: End-to-End Feature Trace
**Tier:** Mid-Level
**Time Estimate:** 90 minutes
**Goal:** Trace create table from UI to database and response.
**The Concept:** An end-to-end trace is following one record across linked tables until it comes back to the screen.
**Design Intent Before You Read the Code:** Each layer should have a narrow job: UI intent, typed client, controller, service, command, persistence, response, UI update.
**Find It In The Code:** Open `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-79`, `apps/nestjs-backend/src/features/base-node/base-node.controller.ts:145-157`, `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-506`, `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:62-85`, `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:10-55`, and `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`.

```tsx
// UI intent: apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:58-70
createNode({
  resourceType: BaseNodeResourceType.Table, // tells backend to create a table resource
  parentId,
  fields: fieldRos,
  views: [{ name: t('view.category.table'), type: ViewType.Grid }],
  name: getUniqName(...),
});

// Backend resource branch: apps/nestjs-backend/src/features/base-node/base-node.service.ts:495-506
const preparedRo = prepareCreateTableRo(ro as ICreateTableRo); // defaults and primary field
const table = this.cls.get('useV2')
  ? await this.tableOpenApiV2Service.createTable(baseId, preparedRo)
  : await this.tableOpenApiService.createTable(baseId, preparedRo);
return { id: table.id, name: table.name, icon: table.icon, defaultViewId: table.defaultViewId };
```

**The Aha Moment:** The "create table" feature is actually two creations: table resource plus base-node tree entry.
**Socratic Checkpoint:** 1. What does the UI send? 2. What does the controller add before service call? 3. Where are defaults applied? 4. What switches v2 on? 5. Where are domain events published?
How to self-grade: Strong answers cite all six ranges and mention `eventBus.publishMany` in `packages/v2/core/src/commands/CreateTableHandler.ts:223-229`.
**Connects To:** Mission 15, because diff reading uses the same trace; Mission 23, because missing tests should target this path.

### Mission 15: Read the Diff Like an Engineer
**Tier:** Mid-Level
**Time Estimate:** 55 minutes
**Goal:** Practice reviewing a hypothetical create-table change.
**The Concept:** A diff is a proposed edit to the base schema. You must check every linked field that could break.
**Design Intent Before You Read the Code:** Review behavior, contracts, security, tests, and compatibility before style.
**Find It In The Code:** Open `packages/openapi/src/table/create.ts:69-166`, `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28`, and `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.

```ts
// Review anchor: apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28
const fieldRos = tableRo.fields && tableRo.fields.length ? tableRo.fields : DEFAULT_FIELDS;
(fieldRos[0] as IFieldVo).isPrimary = true;          // invariant: table has a primary field
if (!PRIMARY_SUPPORTED_TYPES.has(fieldRos[0].type)) { // invariant: primary type is allowed
  throw new CustomHttpException(...);
}
return { ...tableRo, fields: fieldRos, views: ..., records: ... };
```

**The Aha Moment:** A review is not "does the code run"; it is "which invariant did this change move?"
**Socratic Checkpoint:** 1. Which contract changed? 2. Which invariant could break? 3. Which route permissions apply? 4. Which tests should exist? 5. Does the change affect legacy and v2?
How to self-grade: Strong answers identify schema, defaults, route permission, v2 gate, and at least one test file or test strategy.
**Connects To:** Mission 19, because bug prediction is review skill; Mission 23, because tests enforce review findings.

### Mission 16: Composition Over Inheritance
**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Recognize provider and component composition patterns.
**The Concept:** Teable builds screens by nesting contexts and components like linked views, not by subclassing pages.
**Design Intent Before You Read the Code:** Shared runtime concerns should be composed around pages and components.
**Find It In The Code:** Open `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:50-74` and `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`.

```tsx
// apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:50-74
<ExpandRecordNavigationContext.Provider value={expandRecordNavValue}>
  <div id="portal">
    <Sidebar headerLeft={<BaseSidebarHeaderLeft />} headerRight={<QuickAction />}>
      <BaseSideBar />          // navigation composed into shell
      <SideBarFooter />
    </Sidebar>
    <div>{children}</div>      // route content plugs into shell
  </div>
  <UploadProgressPanel />
  <UsageLimitModal />
</ExpandRecordNavigationContext.Provider>
```

**The Aha Moment:** Composition lets features share a shell without forcing page classes or inheritance chains.
**Socratic Checkpoint:** 1. What is passed as `children`? 2. Which components are shell-level? 3. Which providers wrap feature content? 4. Why is this preferable to every page rendering its own sidebar? 5. What could go wrong if a page skipped `BaseLayout`?
How to self-grade: Strong answers cite `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:50-119`.
**Connects To:** Mission 17, because TypeScript props/context make composition safe; Mission 18, because architecture decisions show in composition.

### Mission 17: TypeScript's Hidden Work
**Tier:** Mid-Level
**Time Estimate:** 60 minutes
**Goal:** See how TypeScript prevents invalid domain operations before runtime mutation.
**The Concept:** Types are hidden validation columns. They do not show in the UI, but every record depends on them.
**Design Intent Before You Read the Code:** v2 command creation should convert raw inputs into domain values and return errors instead of letting invalid data reach handlers.
**Find It In The Code:** Open `packages/v2/core/src/commands/CreateTableCommand.ts:123-180` and `packages/v2/core/src/commands/CreateTableHandler.ts:47-79`.

```ts
// packages/v2/core/src/commands/CreateTableCommand.ts:134-180
static create(raw: unknown, options?: CreateTableCommandOptions): Result<CreateTableCommand, DomainError> {
  const parsed = createTableInputSchema.safeParse(raw); // raw data must pass schema first
  if (!parsed.success) return err(domainError.validation(...));
  const tableIdResult = parsed.data.tableId ? TableId.create(parsed.data.tableId) : ok(undefined);
  const dbTableNameResult = parsed.data.dbTableName ? DbTableName.rehydrate(parsed.data.dbTableName) : ok(undefined);
  return BaseId.create(parsed.data.baseId)
    .andThen(...)
    .map(({ fields, views, records }) => new CreateTableCommand(...)); // handler receives valid command
}
```

**The Aha Moment:** The handler can focus on behavior because the command constructor already filtered invalid shape.
**Socratic Checkpoint:** 1. Why is `raw` typed `unknown`? 2. What does `safeParse` protect? 3. Why use value objects like `BaseId`? 4. Why return `Result`? 5. What does the handler inject instead of concrete classes?
How to self-grade: Strong answers cite command validation and handler constructor injection in `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`.
**Connects To:** Mission 18, because this reveals v2 architectural intent; Mission 23, because tests should assert invalid input errors.

