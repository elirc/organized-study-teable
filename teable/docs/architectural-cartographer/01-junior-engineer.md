# Junior Engineer Guide

## Local Setup

The documented local setup is:

```sh
# README.md:133-141
corepack enable
pnpm install

# README.md:143-147
make switch-db-mode

# README.md:154-159
cd apps/nestjs-backend
pnpm dev
```

What this means:

- Node must be at least 22 and pnpm at least 9.13.0 because the root package declares `"node": ">=22.0.0`, `"pnpm": ">=9.13.0"`, and `"packageManager": "pnpm@9.13.0"` in `package.json:39-42`.
- The backend dev server is the main local command. The web app README says the Next app is started by the Nest backend in `apps/nextjs-app/README.md:1-4`.
- Optional env customization happens by copying `apps/nextjs-app/.env.development` to `.env.development.local`, as described in `README.md:149-153`.
- Test commands exist but are split by package. Backend unit/e2e scripts are in `apps/nestjs-backend/package.json:11-31`; frontend unit scripts are in `apps/nextjs-app/package.json:17-24`; root aggregate scripts are in `package.json:16-33`.

No single "seed dev data" guide beyond `make switch-db-mode` was found in the inspected docs. Backend e2e tests seed data through `pnpm -F @teable/db-main-prisma prisma-db-seed -- --e2e` in `apps/nestjs-backend/package.json:22-24`, so a senior would ask whether local manual development also needs a named seed command.

## Folder Orientation

Top level:

- `apps/nextjs-app`: Next.js frontend. It owns pages, feature UI, providers, layouts, stores, themes, and browser-facing behavior; its package depends on React, Next, React Query, Zustand, `@teable/openapi`, `@teable/sdk`, and `@teable/ui-lib` in `apps/nextjs-app/package.json:84-190`.
- `apps/nestjs-backend`: NestJS backend. It owns controllers, modules, auth, database services, websocket/sharedb, workers, middleware, and feature services; its package depends on Nest, Prisma, Knex, Passport, BullMQ, OpenTelemetry, Sentry, and v2 packages in `apps/nestjs-backend/package.json:74-214`.
- `packages/openapi`: typed REST contracts and axios clients; table creation demonstrates schema plus route plus client in `packages/openapi/src/table/create.ts:69-166`.
- `packages/sdk`: frontend model/context/hooks layer; the `Base` model wraps OpenAPI table operations in `packages/sdk/src/model/base.ts:10-57`.
- `packages/core`: shared v1 core types, field definitions, permissions, IDs, and utilities; the create-table frontend imports field/view constants from `@teable/core` in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:1-3`.
- `packages/db-main-prisma`: metadata schema/client. `Space`, `Base`, `TableMeta`, `Field`, `User`, and `BaseNode` are defined in `packages/db-main-prisma/prisma/postgres/schema.prisma:45-160`, `packages/db-main-prisma/prisma/postgres/schema.prisma:192-229`, `packages/db-main-prisma/prisma/postgres/schema.prisma:388-426`, and `packages/db-main-prisma/prisma/postgres/schema.prisma:918-950`.
- `packages/db-data-prisma`: data-plane schema/client for record history/trash and computed update queues, visible in `packages/db-data-prisma/prisma/schema.prisma:1-149`.
- `packages/v2/*`: newer v2 packages. `@teable/v2-core` uses commands/domain/ports and has scripts in `packages/v2/core/package.json:24-32`; HTTP contract and implementation packages wrap the v2 command flow in `packages/v2/contract-http/src/table/createTable.ts:18-49` and `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:10-55`.

Important frontend folders:

- `apps/nextjs-app/src/pages`: route files. `_app.tsx` is global app wrapper in `apps/nextjs-app/src/pages/_app.tsx:57-100`; the base catch-all page is in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-110`.
- `apps/nextjs-app/src/features/app/layouts`: page shells and provider stacks. `BaseLayout` establishes base/table/session providers in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:78-123`.
- `apps/nextjs-app/src/features/app/blocks`: product UI blocks. The main view dispatcher is `apps/nextjs-app/src/features/app/blocks/view/View.tsx:23-82`, and the base sidebar resource menu is `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:21-197`.

Important backend folders:

- `apps/nestjs-backend/src/features`: feature modules/controllers/services. `AppModule` imports feature modules in `apps/nestjs-backend/src/app.module.ts:62-109`.
- `apps/nestjs-backend/src/features/auth`: authentication, decorators, guards, permission service, sessions, and strategies. `AuthGuard` combines strategies in `apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:17-68`.
- `apps/nestjs-backend/src/features/table` and `apps/nestjs-backend/src/features/base-node`: table API, table service, base-node tree, and create-table compatibility. The create table controller is in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`; base-node creation is in `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-506`.

## Frontend Entry Point Walkthrough

```tsx
// apps/nextjs-app/src/pages/_app.tsx:57-62
const MyApp = (appProps: AppPropsWithLayout) => {
  const { Component, err: nextJsError, pageProps } = appProps;
  const { user, env = {}, err: pageError, httpError } = pageProps;
  const appBuildVersion = env.buildVersion ?? process.env.APP_VERSION ?? 'develop';
  const getLayout = Component.getLayout ?? ((page) => page); // page files can choose their own shell

  // apps/nextjs-app/src/pages/_app.tsx:63-65
  useEffect(() => {
    Sentry.setUser(user ? { id: user.id, email: user.email } : null); // browser error reports get user context
  }, [user]);

  // apps/nextjs-app/src/pages/_app.tsx:67-100
  return (
    <>
      <AppProviders env={env}>        {/* app-wide theme/env/modal/toast providers */}
        <Head>
          <meta name="viewport" content="width=device-width,viewport-fit=cover, initial-scale=1.0, minimum-scale=1.0, maximum-scale=1.0, user-scalable=no" />
          <style>{getColorsCssVariablesText(colors)}</style> {/* runtime CSS variables */}
        </Head>
        <MicrosoftClarity clarityId={env.microsoftClarityId} user={user} />
        <Umami umamiWebSiteId={env.umamiWebSiteId} umamiUrl={env.umamiUrl} user={user} />
        <GoogleAnalytics gaId={env.gaId} user={user} />
        <SideBarScript />
        <script dangerouslySetInnerHTML={{ __html: `window.version=${JSON.stringify(appBuildVersion)}; window.__TE__=${JSON.stringify(env)};` }} />
        {httpError && [402, 403].includes(httpError.status)
          ? <HttpErrorPage httpError={httpError} />
          : getLayout(<Component {...pageProps} err={nextJsError || pageError} />, { ...pageProps })}
      </AppProviders>
      {user && <Guide user={user} />}
      <RouterProgressBar />
    </>
  );
};
```

Key idea: `_app.tsx` is the tea tray. Every page sits on it, and layout-specific tools are added later by `Component.getLayout`. Evidence: layout fallback at `apps/nextjs-app/src/pages/_app.tsx:61-62` and base page layout assignment at `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:106-108`.

## Backend Entry Point Walkthrough

```ts
// apps/nestjs-backend/src/index.ts:1-15
import './instrument';           // observability setup happens before Nest starts
import './tracing';              // tracing setup is loaded before the app exists
import type { INestApplication } from '@nestjs/common';
import { bootstrap } from './bootstrap';

let app: INestApplication | undefined;

async function main() {
  app = await bootstrap();       // all Nest construction is delegated to bootstrap.ts
}

main();
```

```ts
// apps/nestjs-backend/src/bootstrap.ts:46-70
export async function bootstrap() {
  const app = await NestFactory.create(AppModule, { bufferLogs: true }); // root module graph
  const configService = app.get(ConfigService);
  const logger = app.get(Logger);
  app.useLogger(logger);
  app.flushLogs();
  app.enableShutdownHooks();
  await setUpAppMiddleware(app, configService); // filters, pipes, helmet, JSON limits, Swagger, CORS
  const port = await getAvailablePort(configService.get<string>('PORT') as string);
  process.env.PORT = port.toString();
  await app.listen(port);        // HTTP server becomes live here
  return app;
}
```

Key idea: controllers do not run in isolation. Every request has already passed global filters/pipes/security/body parsers from `apps/nestjs-backend/src/bootstrap.ts:21-44`.

## TypeScript Orientation

- Shared API types often come from Zod schemas. `ICreateTableRo` is inferred from `tableRoSchema` in `packages/openapi/src/table/create.ts:69-108`.
- UI props are explicit contracts. `BaseNodeAddResourceButtonProps` lists permissions, `createNode`, and children in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:21-30`.
- v2 commands convert raw `unknown` into domain value objects before mutation. `CreateTableCommand.create()` starts with `createTableInputSchema.safeParse(raw)` and then builds `BaseId`, `TableId`, `DbTableName`, and `TableName` in `packages/v2/core/src/commands/CreateTableCommand.ts:134-180`.
- Nest controllers type method inputs and outputs. The create-table controller returns `Promise<ITableFullVo>` and validates body through `ZodValidationPipe(tableRoSchema)` in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.

## React Component Anatomies

### Simple: View Dispatcher

```tsx
// apps/nextjs-app/src/features/app/blocks/view/View.tsx:23-32
export const View = (props: IViewBaseProps) => {
  const view = useView();                    // current view comes from SDK/provider context
  const views = useViews();                  // all views are needed for empty-state detection
  const viewType = view?.type;               // domain enum controls UI branch
  const { t } = useTranslation(tableConfig.i18nNamespaces);
  const { connection } = useConnection();    // realtime/sharedb connection
  const tableId = useTableId();
  const isReadOnlyPreview = useIsReadOnlyPreview();
  const isShareEditor = useShareEffectiveEdit();
  const { openPersonalView, isPersonalView } = usePersonalView();

// apps/nextjs-app/src/features/app/blocks/view/View.tsx:63-82
  const getViewComponent = () => {
    switch (viewType) {
      case ViewType.Grid: return <GridView {...props} />;      // spreadsheet-like default
      case ViewType.Form: return <FormView />;
      case ViewType.Kanban: return <KanbanView />;
      case ViewType.Gallery: return <GalleryView />;
      case ViewType.Calendar: return <CalendarView />;
      case ViewType.Plugin: return <PluginView />;
      default: return null;                                    // unknown type renders nothing
    }
  };
  return getViewComponent();
};
```

### Medium: Add Resource Menu

```tsx
// apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:21-30
interface BaseNodeAddResourceButtonProps {
  parentId?: string;
  canCreateFolder?: boolean;
  canCreateTable?: boolean;
  canCreateDashboard?: boolean;
  canCreateWorkflow?: boolean;
  canCreateApp?: boolean;
  createNode: (params: ICreateBaseNodeRo) => Promise<void>; // parent owns actual mutation
  children: React.ReactNode;                                // trigger is supplied by caller
}

// apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-79
const AddTableMenuItems = () => {
  if (!canCreateTable) return null;                         // permission controls visibility
  return (
    <DropdownMenuItem onClick={() => {
      createNode({
        resourceType: BaseNodeResourceType.Table,            // backend switch branches on this
        parentId,
        fields: fieldRos,                                   // default fields from useDefaultFields
        views: [{ name: t('view.category.table'), type: ViewType.Grid }],
        name: getUniqName(t('table:table.newTableLabel'), tables.map((table) => table.name)),
      });
    }}>
      <Button variant="ghost" size="xs" className="h-4">
        <Table2 className="size-4" />
        {t('table.operator.createBlank')}
      </Button>
    </DropdownMenuItem>
  );
};
```

### Complex Shell: Base Layout

```tsx
// apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119
return (
  <TemplateBaseLayout {...props} childrenContent={children}>
    <AppLayout>
      <AppProvider lang={i18n.language} locale={sdkLocale} dehydratedState={dehydratedState} maxSearchFieldCount={maxSearchFieldCount}>
        <SessionProvider user={user}>                         // user flows through SDK context
          <NotificationProvider>
            <AnchorContext.Provider value={{ baseId: baseId as string, tableId: tableId as string, viewId: viewId as string }}>
              <BaseProvider>                                  // base data/query context
                <BaseNodeProvider>                            // base tree context
                  <BasePermissionListener />                  // keeps permission state fresh
                  <TableProvider serverData={tableServerData}>
                    <BaseLayoutInner>{children}</BaseLayoutInner>
                  </TableProvider>
                </BaseNodeProvider>
              </BaseProvider>
            </AnchorContext.Provider>
          </NotificationProvider>
        </SessionProvider>
      </AppProvider>
    </AppLayout>
  </TemplateBaseLayout>
);
```

## Backend Route/Controller Anatomies

### Simple: Auth Me

```ts
// apps/nestjs-backend/src/features/auth/auth.controller.ts:40-47
@AllowAnonymous(AllowAnonymousType.USER) // anonymous-like user object can pass this route
@Get('/user/me')
async me(@Req() request: Express.Request) {
  return {
    ...request.user,                 // populated by auth strategy/guard
    organization: this.cls.get('organization'), // request context from nestjs-cls
  };
}
```

### Medium: Table Create

```ts
// apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160
@Post()
@UseV2Feature('createTable')          // canary/feature flag decides whether cls.useV2 is set
@Permissions('table|create')          // PermissionGuard checks this action
async createTable(
  @Param('baseId') baseId: string,
  @Body(new ZodValidationPipe(tableRoSchema), TablePipe) createTableRo: ICreateTableWithDefault
): Promise<ITableFullVo> {
  if (this.cls.get('useV2')) {
    return await this.tableOpenApiV2Service.createTable(baseId, createTableRo);
  }
  return await this.tableOpenApiService.createTable(baseId, createTableRo);
}
```

### Complex: Base Node Create

```ts
// apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-467
async create(baseId: string, ro: ICreateBaseNodeRo): Promise<IBaseNodeVo> {
  this.setIgnoreBaseNodeListener();                  // avoid duplicate listener behavior
  const { resourceType, parentId } = ro;
  const resource = await this.createResource(baseId, ro); // table/folder/dashboard/etc created first
  const resourceId = resource.id;
  const maxOrder = await this.getMaxOrder(baseId);
  const entry = await this.prismaService.baseNode.create({
    data: { id: generateBaseNodeId(), baseId, resourceType, resourceId, order: maxOrder + 1, parentId, createdBy: this.userId },
    select: this.getSelect(),
  });
  const vo = await this.entry2vo(entry, omit(resource, 'id'));
  this.presenceHandler(baseId, (presence) => {
    presence.submit({ event: 'create', data: { ...vo } }); // realtime sidebar update
  });
  return vo;
}
```

## Domain Glossary

- Space: top-level collaboration container; persisted as `Space` with `baseGroup Base[]` in `packages/db-main-prisma/prisma/postgres/schema.prisma:45-60`.
- Base: a database app inside a space; persisted with `spaceId`, `name`, `v2Enabled`, and `tables` in `packages/db-main-prisma/prisma/postgres/schema.prisma:112-131`.
- Base node: navigation/tree entry for resources inside a base; persisted with `parentId`, `baseId`, `resourceType`, and `resourceId` in `packages/db-main-prisma/prisma/postgres/schema.prisma:918-936`.
- Table: user-visible dataset; metadata is `TableMeta` in `packages/db-main-prisma/prisma/postgres/schema.prisma:134-160`, while its physical rows live in a generated data table created by `apps/nestjs-backend/src/features/table/table.service.ts:145-159`.
- Field: column-like definition with UI type, cell type, DB field type/name, lookup flags, and relation to table in `packages/db-main-prisma/prisma/postgres/schema.prisma:192-229`.
- View: presentation of table data; UI dispatches among grid/form/kanban/gallery/calendar/plugin in `apps/nextjs-app/src/features/app/blocks/view/View.tsx:63-82`.
- Record: row-like data item; v2 table aggregate creates records from field values in `packages/v2/core/src/commands/CreateTableHandler.ts:166-190`.
- OpenAPI package: shared typed REST layer; table creation schema and axios client live in `packages/openapi/src/table/create.ts:69-166`.
- SDK Base model: frontend object that delegates table mutations to OpenAPI in `packages/sdk/src/model/base.ts:50-57`.
- v2 command: validated domain operation. `CreateTableCommand.create()` parses raw input and constructs value objects in `packages/v2/core/src/commands/CreateTableCommand.ts:134-180`.
- Port: v2 dependency interface injected into core. `CreateTableHandler` receives repositories, event bus, unit of work, and plugin runners through tokens in `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`.

## Junior Socratic Checkpoint

1. Why does the frontend base route need server-side data fetching before rendering?
2. What is the difference between a table and a base node?
3. Where is the typed contract for creating a table?
4. Why does the backend controller not directly write Prisma rows?
5. What providers must exist before most base/table UI can work?
6. What happens if the first field in a create-table request is not primary-compatible?
7. Why does auth use both `AuthGuard` and `PermissionGuard`?

How to self-grade:

- Strong answers cite `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:47-104` for SSR, `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-506` for base-node/table split, and `packages/openapi/src/table/create.ts:69-166` for contracts.
- Strong answers explain that providers in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119` supply runtime context, not just visual layout.
- Strong answers mention `prepareCreateTableRo` marking the first field primary and rejecting unsupported primary types in `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28`.
- Strong answers distinguish authentication identity checks in `apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:17-68` from permission/action checks in `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:21-129`.

