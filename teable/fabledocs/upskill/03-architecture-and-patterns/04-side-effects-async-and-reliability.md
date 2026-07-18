# Side Effects, Async, and Reliability

A **side effect** is anything that outlives the request: a DB row in another table, an email, a webhook, a cache mutation, a queued job, a realtime broadcast. Reliability engineering is mostly about *where* effects fire relative to a transaction and *what happens when they fail*. This repo is unusually rich here.

## The three effect-placement strategies used here

| Strategy | When | Example | Guarantee |
| --- | --- | --- | --- |
| Inside the transaction | effect *is* the data | writing ops + physical rows | atomic with the write |
| Post-commit hook (`afterTxCb`) | ephemeral, loss-tolerant | ShareDB broadcast, cache-key clear ([share-db.service.ts L80-L100](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L80-L100)) | at-most-once |
| Transactional outbox | durable, must-happen | computed-field recalculation ([schema L231-L266](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L266)) | at-least-once |

The senior skill is choosing the right row. Broadcast in the outbox would be over-engineered (a missed pixel-update self-heals on refetch); recalculation via a post-commit hook would be a bug (a crashed recalculation would leave stale computed values forever). **They chose differently for each — on purpose.**

## The transactional outbox, in depth

Problem it solves: "if the transaction commits, the follow-up work *must* eventually run, exactly the parts that matter, even across crashes and multiple workers." A plain queue can't promise this — you'd enqueue after commit and lose the job if the process dies in between; enqueue before commit and you might run work for a rolled-back write. The outbox writes the job **in the same transaction as the data**, then a separate worker drains it.

Schema as design ([ComputedUpdateOutbox L231-L266](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L266)):
- `status`, `attempts`/`maxAttempts` (default 8), `nextRunAt` — retry state machine.
- `lockedAt`/`lockedBy` — claim ownership so two workers don't run the same job.
- `planHash` + a pending-unique index ([migration 20260129203000](../../../packages/db-main-prisma/prisma/postgres/migrations/20260129203000_add_outbox_pending_unique_index/migration.sql)) — **idempotency/dedup**: identical pending plans collapse.
- `runId`, `originRunIds`, `runTotalSteps`, `runCompletedStepsBefore` — progress + lineage tracking across chained recalculations.
- `steps`, `edges`, `syncMaxLevel`, `estimatedComplexity` — the dependency-graph work plan and cost estimate.
- Companions: [`ComputedUpdateOutboxSeed`](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L268-L278) (which records seeded the run), [`ComputedUpdateDeadLetter`](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L280-L314) (poison jobs + `traceData`), [`ComputedUpdatePauseScope`](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L316-L330) (operational kill-switch per base/table).

The worker ([ComputedUpdatePollingService.ts](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts)):
- Claims batches with `FOR UPDATE SKIP LOCKED` — the canonical safe multi-consumer queue query; locked rows are skipped, not blocked, so N workers scale linearly.
- Three modes ([L49-L73](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L49-L73)): default (off), **hybrid** (inline push for latency + polling fallback for durability), **external** (poll-only, aggressive 500ms — for a dedicated worker process).
- Backoff on consecutive errors ([L40-L46](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L36-L47)).

**Idempotency requirement**: at-least-once delivery means the recompute may run twice. It must be safe to. Verify (don't assume): recomputation writes derived values as a function of inputs, so re-running yields the same result — idempotent by construction. That property is *why* at-least-once is acceptable here.

Crash recovery is *tested*: [computed-outbox-recovery.e2e.spec.ts](../../../packages/v2/e2e/src/computed-outbox-recovery.e2e.spec.ts). Reading which crash points it simulates is the single best async-reliability lesson in the repo.

## Why recalculation is hard here (the dependency graph)

Computed fields (formula/lookup/rollup) form a DAG; a link field causes a single record change to **fan out** to many records in other tables. The original design notes ([calculation/README.md](../../../apps/nestjs-backend/src/features/calculation/README.md)) work through the topological-sort-with-fission problem. The `Reference` table ([schema L376-L386](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L376-L386)) stores the edges; recalculation walks them in dependency order (`syncMaxLevel` bounds depth). Cycles must be rejected at field-creation time — find where (*investigate* [calculation/reference.service.ts](../../../apps/nestjs-backend/src/features/calculation/reference.service.ts)).

## Other async surfaces

- **BullMQ** (Redis) for jobs like attachment cropping ([attachments-crop.processor.ts](../../../apps/nestjs-backend/src/features/attachments/attachments-crop.processor.ts)); `BullModule` wired in [app.module.ts L2](../../../apps/nestjs-backend/src/app.module.ts#L2).
- **Event emitter** for in-process fan-out ([event-emitter](../../../apps/nestjs-backend/src/event-emitter), e.g. `emitAsync(Events.OPERATION_RECORDS_UPDATE, …)` in [record-update.service.ts L161](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L161-L170)) — used to decouple undo-capture from the write.
- **Redis pub/sub** for cross-instance realtime ([sharedb-redis.pubsub.ts](../../../apps/nestjs-backend/src/share-db/sharedb-redis.pubsub.ts)).
- **Mail** via [features/mail-sender](../../../apps/nestjs-backend/src/features/mail-sender) — an external effect; ask "is it retried? idempotent?".

## Failure modes checklist (carry to any system)

- Effect enqueued after commit with no outbox → lost on crash.
- Effect inside the transaction that calls an external API → the API call can't be rolled back; the transaction can. Never put non-transactional effects inside a transaction.
- At-least-once consumer that isn't idempotent → duplicate emails, double charges.
- Post-commit hook doing heavy work → blocks the response.
- Multi-worker queue without `SKIP LOCKED` or a lock column → double processing.

## Drills

1. For each of the five failure modes above, find the repo's answer (or confirm it's not applicable). At least three have concrete anchors on this page.
2. Read the dead-letter model. Design the operator runbook: how would you inspect, fix, and replay a dead-lettered recalculation? What does `traceData` give you?
3. In [record-update.service.ts](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts), list every side effect and classify it (in-tx / post-commit / outbox / event). Is any misplaced? Argue it.

Self-grade — Basic: define outbox and name the three placement strategies. Solid: explain SKIP LOCKED + dedup + at-least-once/idempotency. Strong: you can defend each effect's placement in the update flow and design a dead-letter replay runbook.

## Interview angle

- "Guarantee an email sends iff the order commits" → transactional outbox; cite this implementation including dead-letter and pause scopes. ([08/03](../08-interview-prep/03-api-and-data-modeling-questions.md), [08/04](../08-interview-prep/04-system-design-from-this-repo.md))
- "At-least-once vs exactly-once" → exactly-once is a myth on unreliable networks; you get at-least-once + idempotency. Point at `planHash` dedup and idempotent recompute.
- "How do you drain a queue with multiple workers safely?" → `FOR UPDATE SKIP LOCKED` + lock columns.
