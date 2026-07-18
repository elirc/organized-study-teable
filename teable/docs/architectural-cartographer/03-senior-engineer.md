# Senior Engineer Guide

## Architectural Critique

Scores are 1-5 where 5 is strongest.

- Scalability: 4. The system separates metadata from dynamic data tables (`TableMeta` in `packages/db-main-prisma/prisma/postgres/schema.prisma:134-160`, generated physical tables in `apps/nestjs-backend/src/features/table/table.service.ts:145-159`) and has computed update outbox models in `packages/db-data-prisma/prisma/schema.prisma:11-58`. Risk: dynamic DDL and cross-plane consistency are operationally heavy.
- TypeScript discipline: 4. API schemas infer types in `packages/openapi/src/table/create.ts:69-108`, v2 commands build value objects in `packages/v2/core/src/commands/CreateTableCommand.ts:134-180`, and v2 DI imports from `@teable/v2-di` in `packages/v2/core/src/commands/CreateTableHandler.ts:1-2`. Risk: v2 package `exports.import` still points to dist in `packages/v2/core/package.json:11-18`.
- Separation of concerns: 4. v2 core depends on ports in `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`, while Nest-specific compatibility lives in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:33-44`. Risk: legacy services still mix metadata, DDL, batch ops, and cleanup in `apps/nestjs-backend/src/features/table/table.service.ts:69-179`.
- Testability: 4. Unit/e2e Vitest configs are explicit in `apps/nestjs-backend/vitest.config.ts:1-43`, `apps/nestjs-backend/vitest-e2e.config.ts:1-60`, and `apps/nextjs-app/vitest.config.ts:1-40`. There is targeted v2 compatibility coverage in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.spec.ts:84-150`.
- Maintainability: 3. The code has strong modular boundaries, but dual legacy/v2 paths require reviewers to understand both `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160` and `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`.
- Security posture: 4. There is global auth strategy composition in `apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:17-68`, permission guard machinery in `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:21-129`, and session CSRF origin checks in `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:19-62`. Risk: public env injection in `_app.tsx` must remain curated in `apps/nextjs-app/src/pages/_app.tsx:81-88`.
- Performance: 3. SSR prefetch is deliberate in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:52-73`; v2 handlers use transactions and plugins. Risk: large create-table record seeding can touch many records, although the legacy response fetch chunks IDs by 1000 in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:225-263`.

## Performance Audit

Finding 1: `useDefaultFields()` returns a new array each render, and `useAddTable()` includes `fieldRos` in the callback dependency list in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:10-45` and `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:47-77`. This can recreate the callback more often than needed.

Corrected pattern:

```tsx
// Based on apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:10-45
export const useDefaultFields = (): IFieldRo[] => {
  const { t } = useTranslation('table');
  return useMemo(                         // cache translated default field descriptors per language/t
    () => [
      { name: t('field.default.singleLineText.title'), type: FieldType.SingleLineText },
      { name: t('field.default.number.title'), type: FieldType.Number, options: { formatting: { precision: 0, type: NumberFormattingType.Decimal } } },
      { name: t('field.default.singleSelect.title'), type: FieldType.SingleSelect, options: { choices: [
        { name: t('field.default.singleSelect.options.todo'), color: Colors.OrangeDark1 },
        { name: t('field.default.singleSelect.options.inProgress'), color: Colors.CyanBright },
        { name: t('field.default.singleSelect.options.done'), color: Colors.Teal },
      ] } },
    ],
    [t]
  );
};
```

Finding 2: `TableOpenApiV2Service.getCreatedRecords()` pages record IDs in chunks of 1000 and then bulk loads snapshots in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:225-263`. This is safer than one huge ID query, but returning all seeded records can still be expensive for large imports.

Corrected pattern:

```ts
// Based on apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:225-263
private async getCreatedRecords(table: ITableVo, createTableRo: ICreateTableWithDefault): Promise<IRecord[]> {
  const requested = createTableRo.records?.length ?? 0;
  const responseLimit = Math.min(requested, 1000); // cap legacy response payload size
  if (responseLimit === 0) return [];
  const { ids } = await this.recordService.getDocIdsByQuery(table.id, {
    viewId: table.defaultViewId,
    skip: 0,
    take: responseLimit,
  });
  // Existing bulk snapshot behavior remains, but response size is bounded.
}
```

## Security Audit

Finding 1: Public environment injection is powerful. `_app.tsx` serializes `env` into `window.__TE__` in `apps/nextjs-app/src/pages/_app.tsx:81-88`. This is acceptable only if `IServerEnv` contains browser-safe values.

Corrected pattern:

```tsx
// Based on apps/nextjs-app/src/pages/_app.tsx:81-88
const publicEnv = pick(env, [
  'buildVersion',
  'gaId',
  'umamiWebSiteId',
  'umamiUrl',
  'microsoftClarityId',
]); // whitelist browser-safe keys before JSON.stringify

<script dangerouslySetInnerHTML={{ __html: `window.__TE__=${JSON.stringify(publicEnv)};` }} />
```

Finding 2: Session-origin protection is present and should be preserved. Unsafe API methods with a session cookie and no bearer token are checked in `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:36-62`. Any new auth bypass must be reviewed against this middleware.

Corrected pattern:

```ts
// Based on apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:36-62
private shouldValidate(req: Request) {
  if (!UNSAFE_METHODS.has(req.method.toUpperCase())) return false;
  if (!req.originalUrl.startsWith('/api/')) return false;
  if (!this.hasSessionCookie(req)) return false;
  if (this.hasBearerAuth(req)) return false; // bearer clients use token auth, not browser session CSRF
  return this.configService.get<ISecurityWebConfig>('security.web')?.sessionOriginCheck.enabled === true;
}
```

## TypeScript Discipline Review

Strengths:

- Zod schemas infer OpenAPI request/response types in `packages/openapi/src/table/create.ts:69-108`.
- Domain command creation accepts `unknown`, validates, and returns `Result<CreateTableCommand, DomainError>` in `packages/v2/core/src/commands/CreateTableCommand.ts:134-180`.
- Dependency tokens and constructor injection appear in v2 handlers in `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`.

Weak spots:

- v2 source visibility is partly inconsistent with the local agent guide. `types` points to `src/index.ts`, but `exports["."].import` points to `./dist/index.js` in `packages/v2/core/package.json:10-18` and `packages/v2/contract-http/package.json:10-18`.
- Legacy services necessarily carry broad types and raw SQL boundaries, such as `$executeRawUnsafe(sql.sql)` in `apps/nestjs-backend/src/features/table/table.service.ts:155-159`. Reviewers should demand upstream validation and DB-provider escaping at those boundaries.

## Custom Abstractions Inventory

- `withEnv`, `ensureLogin`, `withAuthSSR`: SSR wrappers used by base and space pages in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:47-104` and `apps/nextjs-app/src/pages/space/[spaceId].tsx:18-104`.
- `AppProvider`, `BaseProvider`, `TableProvider`: SDK context providers used by `BaseLayout` in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`.
- `ZodValidationPipe`: Nest request validation pipe used by table and base-node controllers in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-155` and `apps/nestjs-backend/src/features/base-node/base-node.controller.ts:145-156`.
- `UseV2Feature`: compatibility gate visible on create table in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-157`.
- v2 `CommandHandler` plus command bus: v2 endpoint executes commands through the bus in `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:27-30`.
- v2 ports/tokens: persistence and side effects are injected into core in `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`.

## Testing Assessment

Existing coverage is strong around unit/e2e infrastructure and v2 create-table compatibility. For example, `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.spec.ts:84-150` checks legacy link lookup field normalization and DB table name prefixing before v2 execution. A risky behavior still worth pinning down is the base-node create-table path: when `resourceType` is `Table`, it must prepare defaults and call v2 when `cls.useV2` is true.

Complete runnable test proposal:

```ts
// apps/nestjs-backend/src/features/base-node/base-node.service.spec.ts
// This follows the existing Vitest backend setup in apps/nestjs-backend/vitest.config.ts:1-43.
it('creates table resources through v2 when createTable canary sets cls.useV2', async () => {
  const tableOpenApiV2Service = { createTable: vi.fn().mockResolvedValue({ id: 'tbl1', name: 'Tasks', icon: null, defaultViewId: 'viw1' }) };
  const tableOpenApiService = { createTable: vi.fn() };
  const cls = { get: vi.fn((key) => (key === 'useV2' ? true : 'usr1')), set: vi.fn() };

  // Build BaseNodeService with mocked collaborators as in existing base-node service specs.
  // Then call createResource('bse1', { resourceType: BaseNodeResourceType.Table, name: 'Tasks' }).

  expect(tableOpenApiV2Service.createTable).toHaveBeenCalled();
  expect(tableOpenApiService.createTable).not.toHaveBeenCalled();
});
```

## Bug Injection Exercise

Do not modify production code. Write a failing test or manual scenario for each symptom.

1. Symptom: clicking "create blank table" creates the table but it does not appear in the sidebar until refresh. Test scenario: assert `presence.submit({ event: 'create' })` is called after `baseNode.create`; anchor `apps/nestjs-backend/src/features/base-node/base-node.service.ts:459-464`.
2. Symptom: creating a table with no fields succeeds but later grid view crashes. Test scenario: assert `prepareCreateTableRo` always supplies default fields and primary field; anchor `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28`.
3. Symptom: a v2-created table response misses records after import. Test scenario: seed records and assert `getCreatedRecords()` preserves order from `recordIds`; anchor `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:225-263`.
4. Symptom: anonymous user can call a non-public route. Test scenario: ensure `AuthGuard` throws when `isAllowAnonymous` is false and `cls.get('user.id')` is anonymous; anchor `apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:31-40`.
5. Symptom: cross-site POST with session cookie works unexpectedly. Test scenario: pass unsafe method, `/api/` URL, session cookie, cross-site header, and no bearer auth to `SessionCsrfMiddleware`; anchor `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:19-62`.

## Git History Learning Exercise

Realistic commit messages and what they imply:

1. `feat(v2-table): route legacy create table through v2 command handler` implies a compatibility boundary like `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160` and `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:62-85`.
2. `fix(table): clean up physical table when metadata provisioning fails` implies production incidents around `apps/nestjs-backend/src/features/table/table.service.ts:54-67` and `apps/nestjs-backend/src/features/table/table.service.ts:155-177`.
3. `test(auth): enforce lockout attempts atomically` implies security pressure around `cacheService.incr` in `apps/nestjs-backend/src/features/auth/strategies/local.strategy.ts:65-109`.
4. `refactor(frontend): centralize base page provider stack` implies components were depending on scattered context before `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`.
5. `chore(v2): expose source condition for Vitest` implies test tooling needed `@teable/source`, as configured in `apps/nestjs-backend/vitest.config.ts:7-15`.

## If I Owned This Codebase

- Align v2 package exports with source visibility. Effort: small. Impact: high for dev/test ergonomics. Evidence of current mismatch: `packages/v2/core/package.json:10-18`.
- Add integration test coverage for base-node table creation through v2. Effort: medium. Impact: high because sidebar table creation uses `apps/nestjs-backend/src/features/base-node/base-node.service.ts:495-506`.
- Create a documented local seed/dev-data path. Effort: small-medium. Impact: high for onboarding. Current docs stop at `make switch-db-mode` in `README.md:143-147`.
- Reduce legacy service responsibility by extracting DDL/provisioning helper. Effort: large. Impact: medium-high. Current responsibility cluster is `apps/nestjs-backend/src/features/table/table.service.ts:69-179`.
- Audit all browser-exposed env fields. Effort: small. Impact: high security hygiene. Injection point is `apps/nextjs-app/src/pages/_app.tsx:81-88`.

