# Fake-Code Contrasts

Each pair shows a novice instinct (bad) and a better shape, tied to a real pattern in this repo. **All code below is illustrative and not from this repo** unless it links to a file. The learning is recognizing the bad shape in your own PRs before a reviewer does.

---

## 1. Coupling UI shape to DB shape

```ts
// Illustrative fake code: not from this repo — BAD
function RecordRow({ record }) {
  return <div>{record.__version} {record.__last_modified_by}</div>; // physical columns leak to UI
}
```
```ts
// Illustrative fake code: not from this repo — BETTER
// Map physical -> domain -> view model at the boundary; UI sees IRecord, not __columns.
```
Real anchor: physical columns (`__id`, `__version`) live behind the record service ([batch.service.ts L231](../../../apps/nestjs-backend/src/features/calculation/batch.service.ts#L231)); the API returns `IRecord` view objects, not raw rows. Interview line: "DB schema is not API schema."

---

## 2. Missing permission filter on a list query

```ts
// Illustrative fake code: not from this repo — BAD
const records = await db.record.findMany({ where: { tableId } }); // any authenticated user, any table
```
```ts
// Illustrative fake code: not from this repo — BETTER
// Authorize first (resource = tableId's base), THEN query, scoped to the caller's resource.
```
Real anchor: authorization is enforced by [permission.guard.ts](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts) against the route's resourceId *before* the handler queries. The bad version is the IDOR class ([03/03](../03-architecture-and-patterns/03-validation-auth-and-permissions.md)).

---

## 3. N+1 across links

```ts
// Illustrative fake code: not from this repo — BAD
for (const record of records) {
  record.linked = await db.record.findMany({ where: { id: { in: record.linkIds } } }); // 1 query per record
}
```
```ts
// Illustrative fake code: not from this repo — BETTER
// Batch: collect all linkIds, one query, then group in memory (DataLoader pattern).
```
Real anchor: the repo has a [DataLoaderService](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts) dependency exactly to batch these; link recalculation plans fan-out in bulk ([record-update.service.ts L119-145](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L119-L145)). Interview line: "N+1 is the default outcome of looping queries; batch or join."

---

## 4. Stale cache key after rename

```ts
// Illustrative fake code: not from this repo — BAD
await renameAttachment(token, newName); // presigned URL cache still keyed to old name -> stale download filename
```
```ts
// Illustrative fake code: not from this repo — BETTER
await renameAttachment(token, newName);
await invalidatePresignedUrlCache(token);
```
Real anchor: this is done for real — [record-update.service.ts L149-154](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L149-L154) invalidates the presigned-URL cache *before* reading the snapshot so responses carry fresh URLs. Cache invalidation is a first-class step, not an afterthought.

---

## 5. Side effect inside the transaction

```ts
// Illustrative fake code: not from this repo — BAD
await db.$transaction(async (tx) => {
  await tx.order.create(...);
  await emailService.send(...); // network call inside tx: can't roll back, holds locks during SMTP
});
```
```ts
// Illustrative fake code: not from this repo — BETTER
await db.$transaction(async (tx) => {
  await tx.order.create(...);
  await tx.outbox.create({ type: 'send-email', ... }); // enqueue durably, in-tx
}); // worker drains outbox after commit
```
Real anchor: the outbox ([schema L231-266](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L266)); ephemeral effects use the post-commit hook instead ([share-db.service.ts L80](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L80-L100)). Never put non-transactional effects inside a transaction.

---

## 6. Swallowed error

```ts
// Illustrative fake code: not from this repo — BAD
try { await recompute(job); } catch (e) { /* ignore */ } // job silently lost
```
```ts
// Illustrative fake code: not from this repo — BETTER
// Record failure as data: attempts++, lastError, backoff; dead-letter after maxAttempts.
```
Real anchor: outbox stores `attempts`, `lastError`, and dead-letters poison jobs with `traceData` ([schema L240-245, L280-314](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L240-L246)). Errors you can query beat errors you can't see.

---

## 7. `any` to dodge a library's weak types

```ts
// Illustrative fake code: not from this repo — BAD
function getStream(agent: any) { return agent.stream.write ? agent.stream : null; } // crashes on odd shapes
```
Real anchor — the BETTER version exists in-repo: [`hasClientStream`](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L25-L41) narrows `unknown` with `typeof`/`in` guards. Use `unknown` + narrowing, not `any`.

---

## 8. Forgetting the soft-delete filter

```ts
// Illustrative fake code: not from this repo — BAD
const fields = await db.field.findMany({ where: { tableId } }); // includes deleted fields
```
```ts
// Illustrative fake code: not from this repo — BETTER
const fields = await db.field.findMany({ where: { tableId, deletedTime: null } });
```
Real anchor: `deletedTime` + indexes like `@@index([tableId, deletedTime])` on [Field](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L226-L228). A forgotten filter resurrects deleted data — a real bug class here.

---

## 9. Casual public-contract change

```ts
// Illustrative fake code: not from this repo — BAD
// Rename a Zod field to be "cleaner":
- name: z.string()
+ title: z.string()   // breaks every existing client of packages/openapi
```
```ts
// Illustrative fake code: not from this repo — BETTER
// Add the new field, deprecate the old, support both, migrate clients, remove later.
```
Real anchor: [packages/openapi](../../../packages/openapi/src) is the shared contract; changing it is a public API change with wide blast radius. Additive/versioned change only.

---

## 10. Parallelizing dependent steps

```ts
// Illustrative fake code: not from this repo — BAD
await Promise.all([validateAndTypecast(), computeDerived()]); // computeDerived needs typecast output
```
```ts
// Illustrative fake code: not from this repo — BETTER
const typed = await validateAndTypecast();
await computeDerived(typed); // serial because dependent + shares the transaction
```
Real anchor: the update flow is deliberately serial ([record-update.service.ts L96-145](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L96-L145)); parallel is reserved for independent IO like cache clears ([share-db.service.ts L98](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L96-L100)).

---

## Drill

For each pair, (1) state the one-sentence rule, (2) find one place in the repo that follows the *better* shape, (3) write a review comment you'd leave if you saw the *bad* shape in a PR — specific and kind (see [04-review-katas.md](04-review-katas.md) for tone). Self-grade — Strong: your review comment names the failure scenario, not just "this is wrong."
