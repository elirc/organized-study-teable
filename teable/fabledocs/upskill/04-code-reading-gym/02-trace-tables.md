# Trace Tables

Fill each table in yourself first (cover the "Answer" column), then check. Columns: step, file/line, value shape, owner, transformation, risk. These build the muscle of following data across boundaries — the thing you do live in a debugging interview.

---

## Trace 1 (UI → API): editing a cell in the grid

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | grid component ([sdk/components/grid](../../../packages/sdk/src/components/grid)) | edited cell value | UI | local optimistic apply | user sees value before server confirms |
| 2 | record hook ([use-record-operations.ts](../../../packages/sdk/src/hooks/use-record-operations.ts)) | `IUpdateRecordRo` | SDK | build request incl. `x-window-id` | wrong windowId → undo lands elsewhere |
| 3 | PATCH `/api/table/:tableId/record/:recordId` ([controller L138-150](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L138-L150)) | validated Ro | HTTP | Zod validation, permission guard, canary branch | missing `@Permissions` = authz hole |
| 4 | [record-update.service.ts L96-101](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L96-L101) | typed cell values | domain | typecast to field types | silent coercion |
| 5 | [batch.service.ts L104-140](../../../apps/nestjs-backend/src/features/calculation/batch.service.ts#L104-L140) | ops + `__version` | persistence | write physical row + op | version conflict |
| 6 | [share-db.service.ts L80-100](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L80-L100) | `IRawOpMap[]` | realtime | post-commit publish | at-most-once broadcast |
| 7 | subscriber clients | op delta | UI (others) | transform + apply | partition if no redis pub/sub |

Your job: add the *authorization* step between 3 and 4 (which guard, what resourceId) and the *undo-capture* step after 5.

---

## Trace 2 (persistence): adding a Number field to an existing table

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | field create endpoint ([features/field/open-api](../../../apps/nestjs-backend/src/features/field/open-api)) | `ICreateFieldRo` | HTTP | validate | — |
| 2 | field service | Field domain object | domain | assign `dbFieldName`, `dbFieldType` | naming collision |
| 3 | [db-provider/create-database-column-query](../../../apps/nestjs-backend/src/db-provider) | SQL `ALTER TABLE ... ADD COLUMN` | persistence | DDL on physical table | **lock / rewrite on large table** |
| 4 | Field row insert ([schema L192](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L192)) | meta row | persistence | metadata commit | meta/physical drift if step 3 fails |
| 5 | ops broadcast | field-create op | realtime | publish | clients rebuild schema |

Fill: what makes steps 3 and 4 atomic (or not)? What does `statement_cache_size=1` ([Makefile L47](../../../Makefile#L47)) prevent here?

---

## Trace 3 (auth): anonymous user opening a shared view

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | `/share/[shareId]` page ([pages/share](../../../apps/nextjs-app/src/pages/share)) | shareId | UI | route param | — |
| 2 | `/:shareId/view/auth` ([share.controller.ts L81-95](../../../apps/nestjs-backend/src/features/share/share.controller.ts#L81-L95)) | password | HTTP | issue share token | brute force → needs rate limit |
| 3 | share endpoints ([L96-152](../../../apps/nestjs-backend/src/features/share/share.controller.ts#L96-L152)) | share token | HTTP | validate + resolve view | — |
| 4 | permission resolution ([permission.service.ts L31-41](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L31-L41)) | Action set minus exclusions | authz | clamp to view + deny escalation | leak if projection not applied |
| 5 | record read | filtered records | domain | apply view filter/columns | **hidden-column leak via aggregation** |

Fill: at which exact step is the view's column visibility enforced on records? On aggregations? (If you can't find aggregation enforcement, that's risk R7 — log it.)

---

## Trace 4 (async): a computed field recalculating after a link change

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | record update tx | changed cell | domain | detect computed dependents | — |
| 2 | outbox insert ([schema L231-266](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L266)) | outbox row (in same tx) | persistence | enqueue plan + seeds | lost if not in-tx |
| 3 | claim ([polling worker L75-91](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L75-L91)) | locked rows | worker | `FOR UPDATE SKIP LOCKED` | double-run without lock |
| 4 | evaluate ([computed/services](../../../apps/nestjs-backend/src/features/record/computed/services)) | new derived values | worker | topo-order via `Reference` | wrong order = wrong value |
| 5 | on failure | attempts++, backoff | worker | reschedule / dead-letter | poison loop without maxAttempts |

Fill: where does dedup happen (`planHash`)? Where does progress get recorded (`runId`, `runTotalSteps`)?

---

## Trace 5 (error): a validation failure on record create

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | POST record | raw body | HTTP | — | — |
| 2 | [ZodValidationPipe](../../../apps/nestjs-backend/src/zod.validation.pipe.ts) | parse result | HTTP | throw on invalid | error shape consistency |
| 3 | error → HTTP | `CustomHttpException` | filter | map to status + i18n key | leaking internals in message |
| 4 | client | typed error | UI | show localized message | untranslated key fallback |

Fill: contrast this with a *typecast* failure (business-level) — different layer ([typecast.validate.ts](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts), `BadRequestException`), same HTTP status? Different message contract?

---

## Trace 6 (undo): pressing Ctrl-Z after a bulk update

| Step | File/line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | POST undo (with `x-window-id`) | window id | HTTP | locate stack | wrong window → nothing to undo |
| 2 | [undo-redo-stack.service.ts L19-25](../../../apps/nestjs-backend/src/features/undo-redo/stack/undo-redo-stack.service.ts#L19-L25) | operation array | domain | pop last op | empty stack (evicted) |
| 3 | [operations/update-records.operation.ts](../../../apps/nestjs-backend/src/features/undo-redo/operations/update-records.operation.ts) | inverse op | domain | apply inverse via write path | recalculation + broadcast re-run |
| 4 | push to redo stack | operation | domain | cache set with TTL | — |

Fill: what state must the operation have captured at *do*-time for step 3 to work? What if a field it references was deleted meanwhile?

---

## Self-grade (all traces)

Basic: you filled the value-shape and owner columns. Solid: you added the missing steps each trace asks for. Strong: for at least one trace you identified a step with *no test coverage* and wrote the test name you'd add. Cross-check coverage against [apps/nestjs-backend/test](../../../apps/nestjs-backend/test).
