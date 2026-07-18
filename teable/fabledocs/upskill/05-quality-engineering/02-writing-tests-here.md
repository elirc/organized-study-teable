# Writing Tests Here

Eight recipes using this repo's *actual* helpers. Snippets marked illustrative are shaped like the real specs but simplified; the helper names and signatures are real. Run backend tests with (all __inferred__):

```bash
cd apps/nestjs-backend
pnpm pre-test-e2e            # seed the DB (NODE_ENV=test)
pnpm test-e2e record        # run specs matching "record"
pnpm test-unit typecast     # run unit specs matching "typecast"
```

Real helper reference: [test/utils/init-app.ts](../../../apps/nestjs-backend/test/utils/init-app.ts) (`initApp`, `createTable`, `createRecords`, `updateRecordByApi`, `createField`, `convertField`, `runWithTestUser`, `getCookie`), [test/utils/wait.ts](../../../apps/nestjs-backend/test/utils/wait.ts) (`waitFor`), [test/utils/event-promise.ts](../../../apps/nestjs-backend/test/utils/event-promise.ts) (`createAwaitWithEvent`).

---

## Recipe 1: Happy path (create + read a record)

```ts
// Illustrative fake code: not from this repo — shaped like test/record.e2e-spec.ts
const table = await createTable(baseId, { name: 'T', fields: [textField] });
const created = await createRecords(table.id, { records: [{ fields: { Name: 'Ada' } }] });
const fetched = await getRecords(table.id);
expect(fetched.records[0].fields.Name).toBe('Ada');
```
Point: go through the real API so validation + authz run. See setup in [record.e2e-spec.ts L30-L40](../../../apps/nestjs-backend/test/record.e2e-spec.ts#L30-L40).

---

## Recipe 2: Validation failure (schema rejects)

```ts
// Illustrative fake code: not from this repo
// updateRecordByApi takes an expectStatus arg — assert the 4xx directly.
await updateRecordByApi(table.id, recordId, 'Name', { bad: 'shape' } as any, undefined, 400);
```
Point: the helper's `expectStatus` param ([init-app.ts L267](../../../apps/nestjs-backend/test/utils/init-app.ts#L267)) encodes the expected HTTP status — assert rejections, not just successes. Also unit-test the schema directly ([record.schema.spec.ts](../../../packages/openapi/src/record/record.schema.spec.ts)).

---

## Recipe 3: Permission failure (viewer can't update)

```ts
// Illustrative fake code: not from this repo
const viewerCookie = await getCookie(viewerEmail, viewerPassword); // init-app.ts L259
// ...issue an update as the viewer and expect 403.
```
Point: authz is an e2e concern. Create a low-role collaborator, act as them, assert 403. Look for existing precedent in [collaboration.e2e-spec.ts](../../../apps/nestjs-backend/test/collaboration.e2e-spec.ts).

---

## Recipe 4: Cross-tenant rejection (IDOR guard)

```ts
// Illustrative fake code: not from this repo
// User A owns spaceA/tableA; user B owns spaceB. B attempts to read tableA's records by id.
// Expect 403/404 — never A's data.
```
Point: this is the highest-value security test. Two isolated tenants, id-swap attempt, assert denial. If no such test exists for a route you care about, that's a finding for [09-reference/risk-register.md](../09-reference/risk-register.md).

---

## Recipe 5: Async side effect (computed field updates) — await, don't sleep

```ts
// Illustrative fake code: not from this repo — uses the real createAwaitWithEvent helper
const runWithEvent = createAwaitWithEvent(eventEmitterService, Events.OPERATION_RECORDS_UPDATE);
await runWithEvent(() => updateRecordByApi(table.id, linkRecordId, 'Amount', 100));
// now the dependent rollup has recalculated — assert it
const rolled = await getRecord(otherTable.id, summaryRecordId);
expect(rolled.fields.Total).toBe(100);
```
Point: bind the assertion to the domain event ([event-promise.ts](../../../apps/nestjs-backend/test/utils/event-promise.ts)) or `waitFor(() => predicate)` ([wait.ts](../../../apps/nestjs-backend/test/utils/wait.ts)). Never `sleep`.

---

## Recipe 6: Cache invalidation (attachment rename returns fresh URL)

```ts
// Illustrative fake code: not from this repo
// Rename an attachment cell, then re-read; assert the presigned URL reflects the new filename.
```
Point: mirrors real behavior at [record-update.service.ts L149-154](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L149-L154). Regression test for "stale URL after rename."

---

## Recipe 7: Field conversion / migration behavior

```ts
// Illustrative fake code: not from this repo
const field = await createField(table.id, numberFieldRo);
await convertField(table.id, field.id, textFieldRo); // convertField: init-app.ts L504
// assert existing cell values were coerced sensibly and no data lost unexpectedly
```
Point: field conversion runs DDL + value coercion — a rich correctness surface. Precedent: search `convert-field` specs in [test](../../../apps/nestjs-backend/test).

---

## Recipe 8: Unit test with injected CLS context (`runWithTestUser`)

```ts
// Illustrative fake code: not from this repo — runWithTestUser is real (init-app.ts L163)
await runWithTestUser(clsService, async () => {
  // code under test reads cls.get('user.id'); provide it here instead of a real request
}, { isAdmin: true }); // override to test the admin branch
```
Point: services depending on CLS ([permission.service.ts](../../../apps/nestjs-backend/src/features/auth/permission.service.ts)) are untestable without a context — `runWithTestUser` supplies one and lets you override the user to hit specific branches (admin, different roles). This is the concrete answer to "CLS makes testing harder" from [02/01](../02-stack-and-language-mastery/01-language-runtime-model.md).

---

## Drill

Pick one recipe and write a *complete, runnable* version against a table you create in the test. Run it. Then deliberately break the production code it covers and confirm your test fails (a test that can't fail proves nothing). Self-grade — Strong: your test awaits a real signal (not sleep) and fails for the right reason when you inject the bug.
