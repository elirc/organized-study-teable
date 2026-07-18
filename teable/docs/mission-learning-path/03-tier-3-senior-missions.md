# Tier 3: Senior Missions

### Mission 18: Reverse-Engineer the Architecture Decisions
**Tier:** Senior
**Time Estimate:** 75 minutes
**Goal:** Infer why v2 uses commands, contracts, ports, and adapters.
**The Concept:** Architecture decisions are the hidden formulas in a base. You see the output, then infer the formula.
**Design Intent Before You Read the Code:** v2 should keep domain logic framework-independent and move Nest/database details outward.
**Find It In The Code:** Open `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`, `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:10-55`, and `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:62-85`.

```ts
// packages/v2/core/src/commands/CreateTableHandler.ts:47-73
constructor(
  @inject(v2CoreTokens.tableRepository) private readonly tableRepository: ITableRepository,
  @inject(v2CoreTokens.tableSchemaRepository) private readonly tableSchemaRepository: ITableSchemaRepository,
  @inject(v2CoreTokens.tableRecordRepository) private readonly tableRecordRepository: ITableRecordRepository,
  @inject(v2CoreTokens.eventBus) private readonly eventBus: IEventBus,
  @inject(v2CoreTokens.unitOfWork) private readonly unitOfWork: IUnitOfWork,
) {}
```

**The Aha Moment:** v2 core is designed to know what must happen, not which framework or database performs it.
**Socratic Checkpoint:** 1. Which dependencies are ports? 2. Where does HTTP mapping live? 3. Where does Nest compatibility live? 4. What would violate this design? 5. Why is this useful for tests?
How to self-grade: Strong answers cite all three ranges and explicitly say core should not import Nest/Prisma.
**Connects To:** Mission 19, because architecture reveals likely bug boundaries; Mission 23, because ports make tests easier.

### Mission 19: Find the Bugs Before They Happen
**Tier:** Senior
**Time Estimate:** 70 minutes
**Goal:** Predict bugs from boundaries and invariants.
**The Concept:** Bug prediction is looking for fields with weak validation before bad records arrive.
**Design Intent Before You Read the Code:** Inspect consistency, permissions, defaults, and response mapping.
**Find It In The Code:** Open `apps/nestjs-backend/src/features/table/table.service.ts:54-67`, `apps/nestjs-backend/src/features/table/table.service.ts:155-177`, `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28`, and `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:225-263`.

```ts
// apps/nestjs-backend/src/features/table/table.service.ts:155-177
try {
  for (const sql of createTableSchema.toSQL()) {
    await dataPrisma.$executeRawUnsafe(sql.sql); // data DDL side effect
  }
  await this.prismaService.txClient().tableMeta.update({ data: { provisionState: ProvisionState.ready } });
} catch (error) {
  await this.cleanupCreatedDataTable(dbTableName, error); // compensation path
  await this.prismaService.txClient().tableMeta.update({ data: { provisionState: ProvisionState.error } });
  throw error;
}
```

**The Aha Moment:** The riskiest bugs live where one user action mutates multiple systems.
**Socratic Checkpoint:** 1. What happens if cleanup fails? 2. What if default fields are empty? 3. What if v2 response records are out of order? 4. What if permissions are checked on wrong resource? 5. Which test catches each?
How to self-grade: Strong answers identify one failure mode per referenced boundary and propose a concrete test.
**Connects To:** Mission 20, because bug injection turns predictions into scenarios; Mission 23, because tests prove predictions.

### Mission 20: The Bug Injection Challenge
**Tier:** Senior
**Time Estimate:** 80 minutes
**Goal:** Design failing tests from user-visible symptoms without editing production code.
**The Concept:** You are adding bad records to a copy of the base, not corrupting the real base.
**Design Intent Before You Read the Code:** Each bug scenario should start from user-visible behavior and trace to a likely invariant.
**Find It In The Code:** Open `apps/nestjs-backend/src/features/base-node/base-node.service.ts:459-464`, `apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:31-40`, and `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:19-62`.

```ts
// apps/nestjs-backend/src/features/base-node/base-node.service.ts:459-464
this.presenceHandler(baseId, (presence) => {
  presence.submit({
    event: 'create',        // user symptom if missing: sidebar does not update live
    data: { ...vo },
  });
});
```

**The Aha Moment:** A useful bug test starts with what the user sees and ends with the smallest invariant that explains it.
**Socratic Checkpoint:** 1. How would a missing presence event appear? 2. How would anonymous auth leakage appear? 3. How would CSRF failure appear? 4. What would you mock? 5. What assertion proves the bug?
How to self-grade: Strong answers write test names and exact assertions, not just descriptions.
**Connects To:** Mission 23, because one scenario should become a real test; Mission 24, because bugs often explain commit history.

### Mission 21: Performance X-Ray
**Tier:** Senior
**Time Estimate:** 65 minutes
**Goal:** Review create-table and render paths for performance pressure.
**The Concept:** Performance is checking which views scan too many records or rebuild too many formulas.
**Design Intent Before You Read the Code:** Look for repeated object creation, unbounded response payloads, and heavy SSR fetches.
**Find It In The Code:** Open `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:10-77`, `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:225-263`, and `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:64-73`.

```tsx
// apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:10-77
const fieldRos = useDefaultFields();             // new array unless memoized
return useCallback(async () => { ... }, [fieldRos, tables, base, router, baseId]); // dependency churn risk
```

**The Aha Moment:** Performance issues often start as innocent helper functions.
**Socratic Checkpoint:** 1. Which dependencies can churn? 2. Which backend response can grow large? 3. Which SSR queries are parallelized? 4. What would you profile first? 5. What test prevents regression?
How to self-grade: Strong answers cite specific line ranges and propose bounded changes, not vague "optimize it."
**Connects To:** Mission 22, because performance and security both review boundaries; Mission 23, because performance expectations can be tested.

### Mission 22: The Security Audit
**Tier:** Senior
**Time Estimate:** 75 minutes
**Goal:** Audit auth, permission, CSRF, and public env boundaries.
**The Concept:** Security is controlling who can edit which cells and which formulas can leak data.
**Design Intent Before You Read the Code:** Identity, action permission, origin, and public browser data must be separately reviewed.
**Find It In The Code:** Open `apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:17-68`, `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:21-129`, `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:19-62`, and `apps/nextjs-app/src/pages/_app.tsx:81-88`.

```tsx
// apps/nextjs-app/src/pages/_app.tsx:81-88
<script
  dangerouslySetInnerHTML={{
    __html: `window.version=${JSON.stringify(appBuildVersion)}; window.__TE__=${JSON.stringify(env)};`,
  }}
/>
```

**The Aha Moment:** Anything serialized into the browser should be treated as public.
**Socratic Checkpoint:** 1. Which auth strategies are accepted? 2. Which guard checks permissions? 3. Which requests get CSRF validation? 4. What data reaches `window.__TE__`? 5. What would you whitelist?
How to self-grade: Strong answers cite strategy list, permission lookup, CSRF conditions, and public env injection.
**Connects To:** Mission 23, because security tests are often missing; Mission 24, because security changes deserve careful commit messages.

### Mission 23: Write the Test That Doesn't Exist
**Tier:** Senior
**Time Estimate:** 90 minutes
**Goal:** Specify a missing high-value test for the create-table path.
**The Concept:** A test is a saved view over an invariant. If the invariant matters, save the view.
**Design Intent Before You Read the Code:** Target the narrowest boundary with the highest risk: base-node create table through v2 and sidebar presence.
**Find It In The Code:** Open `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-506`, `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.spec.ts:84-150`, and `apps/nestjs-backend/vitest.config.ts:1-43`.

```ts
// Test skeleton based on apps/nestjs-backend/src/features/base-node/base-node.service.ts:495-506
it('creates a table resource through v2 when cls.useV2 is true', async () => {
  // arrange cls.get('useV2') -> true
  // arrange tableOpenApiV2Service.createTable -> table response
  // act: create resource with BaseNodeResourceType.Table
  // assert: v2 service called, legacy service not called, returned meta includes defaultViewId
});
```

**The Aha Moment:** The best missing test protects a boundary multiple teams might accidentally break.
**Socratic Checkpoint:** 1. What is the invariant? 2. Which service should be mocked? 3. Which legacy call should not happen? 4. What output proves sidebar can navigate? 5. Which config runs the test?
How to self-grade: Strong answers include arrange/act/assert and line anchors for the behavior under test.
**Connects To:** Mission 24, because test additions should tell an evolution story; Mission 25, because workflow docs should include test expectations.

### Mission 24: The Git History Tells a Story
**Tier:** Senior
**Time Estimate:** 50 minutes
**Goal:** Infer system evolution from realistic commit messages.
**The Concept:** Git history is a base audit log. It explains why strange columns exist.
**Design Intent Before You Read the Code:** Commit messages should reveal boundaries, migrations, fixes, and risk.
**Find It In The Code:** Open `packages/v2/core/package.json:10-32`, `apps/nestjs-backend/src/features/table/table.service.ts:54-67`, and `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.

```text
feat(v2-table): route legacy create table through v2 command handler
fix(table): clean up physical table when metadata provisioning fails
test(auth): enforce lockout attempts atomically
refactor(frontend): centralize base page provider stack
chore(v2): expose source condition for Vitest
```

**The Aha Moment:** Good history teaches future maintainers where the system was fragile.
**Socratic Checkpoint:** 1. Which commit implies a migration? 2. Which implies a production bug? 3. Which implies security hardening? 4. Which implies frontend architecture cleanup? 5. Which implies tooling pain?
How to self-grade: Strong answers cite the code anchor each commit would likely touch, such as `apps/nestjs-backend/src/features/table/table.service.ts:155-177` for cleanup.
**Connects To:** Mission 25, because docs should preserve the same reasoning history for future engineers.

