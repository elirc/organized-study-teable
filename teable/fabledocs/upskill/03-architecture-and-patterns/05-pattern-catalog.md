# Pattern Catalog

Sixteen patterns, taught for *recognition*, not name-dropping. For each: the problem, the general shape, real anchors here, why it works, when it fails, and where else you'll meet it. Being able to say "oh, that's a transactional outbox" about unfamiliar code is exactly the mid→senior signal.

---

## Pattern 1: Contract-first API (schema as source of truth)
Problem it solves: keeping client, server, and docs in sync without drift.
General shape: one schema → runtime validation + static types + generated spec.
Real example: [packages/openapi/src/record/update.ts](../../../packages/openapi/src/record/update.ts); consumed via [ZodValidationPipe](../../../apps/nestjs-backend/src/zod.validation.pipe.ts).
Second example: every file under [packages/openapi/src/record](../../../packages/openapi/src/record).
Why it works: `z.infer` makes the runtime check the source of the type — drift is impossible by construction.
Failure modes: schemas that validate shape but not business rules; giant permissive schemas that pass junk.
Use it when: any typed API boundary. Avoid when: throwaway internal call with no external consumer.
Interview angle: "keep front/back types in sync."
Drill: find a schema that's stricter than its TypeScript type would force (a `.refine` or `.min`).

---

## Pattern 2: Transactional outbox
Problem: guarantee follow-up work happens iff the transaction commits.
General shape: write a job row in the same tx as the data; a worker drains it with retries.
Real example: [ComputedUpdateOutbox](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L266) + [ComputedUpdatePollingService.ts](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts).
Second example: conceptual — contrast the post-commit hook in [share-db.service.ts L80](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L80-L100) which deliberately does *not* use the outbox.
Why it works: atomicity between decision and record-of-work; worker isolation.
Failure modes: non-idempotent consumers; unbounded retries without dead-letter; no dedup.
Use it when: must-happen effects. Avoid when: loss-tolerant, self-healing effects.
Interview angle: "email iff order commits."
Drill: name the three companion tables and each one's job.

---

## Pattern 3: Ambient unit-of-work (transaction via context)
Problem: compose services in one transaction without threading a `tx` parameter.
General shape: store the tx client in async-local context; helpers join it if present.
Real example: [prisma.service.ts $tx L109-L149](../../../packages/db-main-prisma/src/prisma.service.ts#L109-L149) + `txClient()`.
Why it works: nested `$tx` joins rather than nests; call sites stay clean.
Failure modes: work escaping the context (timers/queues) silently runs outside the tx.
Use it when: deep call graphs share a tx. Avoid when: you need explicit, testable tx scope.
Interview angle: "transactions across service methods."
Drill: prove a nested `$tx` doesn't open a second DB transaction (read L118-L121).

---

## Pattern 4: Operational transformation for realtime
Problem: concurrent edits to shared documents without lost updates.
General shape: versioned ops per document; transform conflicting ops; broadcast.
Real example: [share-db.service.ts](../../../apps/nestjs-backend/src/share-db/share-db.service.ts) + [Ops model unique(collection,docId,version)](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L361-L374).
Why it works: version chain gives optimistic concurrency; bounded retries resolve races.
Failure modes: multi-instance without shared pub/sub → partitioned realtime; op explosion on huge docs.
Use it when: collaborative editing. Avoid when: single-writer data (use plain optimistic locking).
Interview angle: "build Google-Docs-style collab."
Drill: what enforces no duplicate version for a doc?

---

## Pattern 5: Ports and adapters (hexagonal)
Problem: keep domain logic independent of frameworks and IO.
General shape: core defines interfaces (ports); infrastructure implements them (adapters); dependencies point inward.
Real example: [packages/v2/core/src/ports](../../../packages/v2/core/src/ports) implemented by [packages/v2/adapter-*](../../../packages/v2).
Second example: storage adapters ([storage.ts L19-L41](../../../apps/nestjs-backend/src/features/attachments/plugins/storage.ts#L19-L41)) — a smaller hexagon.
Why it works: swap Postgres/pglite/pg drivers or logger without touching domain.
Failure modes: over-abstraction (ports with one impl forever); anemic domain behind fat adapters.
Use it when: multiple IO backends or long-lived core. Avoid when: a script.
Interview angle: "what is clean/hexagonal architecture?"
Drill: pick a port and list its adapters in `packages/v2/adapter-*`.

---

## Pattern 6: Strategy via provider factory
Problem: choose an implementation at boot from config.
General shape: a factory returns one of N implementations behind a shared interface.
Real example: [storage.ts L29-L41](../../../apps/nestjs-backend/src/features/attachments/plugins/storage.ts#L29-L41) (local/minio/s3/aliyun); cache provider selection in [share-db.service.ts L65-L74](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L65-L74) (memory vs redis pub/sub).
Why it works: consumers depend on the interface, not the choice.
Failure modes: leaky abstraction (one impl exposes behavior others can't honor); config typo → wrong impl silently.
Use it when: deployment-time variation. Interview angle: "open/closed principle in practice."
Drill: add a hypothetical "gcs" branch — what interface must it satisfy?

---

## Pattern 7: Command pattern with inverse (undo/redo)
Problem: reversible user actions in a complex system.
General shape: each action captures enough state to produce its inverse; a stack replays inverses.
Real example: [undo-redo/operations/*.operation.ts](../../../apps/nestjs-backend/src/features/undo-redo/operations) + [undo-redo-stack.service.ts](../../../apps/nestjs-backend/src/features/undo-redo/stack/undo-redo-stack.service.ts#L19-L48).
Why it works: undo flows through the normal write path, so recalculation/authz/broadcast still apply.
Failure modes: capturing too little at do-time; non-invertible side effects; unbounded stacks (here: cache TTL bounds them).
Use it when: editors. Interview angle: "implement undo."
Drill: what does [update-records.operation.ts](../../../apps/nestjs-backend/src/features/undo-redo/operations/update-records.operation.ts) capture at do-time?

---

## Pattern 8: Optimistic concurrency with version columns
Problem: prevent lost updates without locking rows for a user's think-time.
General shape: read version, write conditioned on version unchanged, retry on conflict.
Real example: `__version` per record ([batch.service.ts L104-L140](../../../apps/nestjs-backend/src/features/calculation/batch.service.ts#L104-L140)); `version` on [Field](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L218)/[View](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L343).
Why it works: no long locks; conflicts are explicit and retryable.
Failure modes: high-contention rows thrash on retries; forgetting the version check = silent overwrite.
Interview angle: "optimistic vs pessimistic locking."
Drill: find where a version mismatch is detected.

---

## Pattern 9: Post-commit hook (deferred side effect)
Problem: run ephemeral effects only after the tx durably commits, without blocking it.
General shape: register a callback fired after commit.
Real example: `bindAfterTransaction` / `afterTxCb` ([prisma.service.ts L97-L99, L145](../../../packages/db-main-prisma/src/prisma.service.ts#L97-L99); [share-db.service.ts L80-L100](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L80-L100)).
Why it works: no dirty reads by subscribers; broadcast reflects committed state.
Failure modes: at-most-once (crash loses it); heavy work here blocks response.
Use it when: loss-tolerant notifications. Avoid when: must-happen (use outbox).
Interview angle: "where do you put side effects around a transaction?"
Drill: list every effect fired in the after-tx callback.

---

## Pattern 10: Claim-with-SKIP-LOCKED (safe multi-consumer queue)
Problem: many workers, one queue, no double processing, no blocking.
General shape: `SELECT ... FOR UPDATE SKIP LOCKED LIMIT n` to claim, mark locked, process.
Real example: [ComputedUpdatePollingService.ts L75-L79](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L75-L91); also [PostgresSchemaOperationRepository.ts](../../../packages/v2/adapter-repository-postgres/src/repositories/PostgresSchemaOperationRepository.ts).
Why it works: DB row locks provide mutual exclusion; skipped rows keep throughput up.
Failure modes: forgetting to release/advance locks (stuck jobs); claiming too many per poll (uneven load).
Interview angle: "build a job queue on Postgres."
Drill: what column records the claimer, and how is a stale claim reclaimed?

---

## Pattern 11: Soft delete + restore staging
Problem: recoverable deletion, audit, and "trash" UX.
General shape: `deletedTime` column + a trash table; queries filter deleted.
Real example: `deletedTime` across meta models; [Trash/TableTrash/RecordTrash](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L645-L679).
Why it works: reversible, auditable.
Failure modes: a query that forgets `deletedTime: null` leaks/duplicates; unique constraints must tolerate deleted rows.
Interview angle: "implement trash/restore."
Drill: find a partial index or where-clause that excludes deleted rows.

---

## Pattern 12: Canary routing / strangler fig
Problem: replace a live subsystem incrementally, reversibly.
General shape: per-request flag chooses old vs new implementation; expand coverage gradually.
Real example: [V2FeatureGuard](../../../apps/nestjs-backend/src/features/canary/guards/v2-feature.guard.ts) + `cls.get('useV2')` branch in [record-open-api.controller.ts L114-L126](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L114-L126).
Why it works: blast radius = one space/feature; instant rollback by flag.
Failure modes: dual maintenance cost; behavioral drift between paths; flag sprawl.
Interview angle: "rewrite a live system without a big bang."
Drill: find one feature that has both a v1 and v2 service and diff their entry points.

---

## Pattern 13: Isomorphic shared package
Problem: share logic/types between browser and server without duplication.
General shape: a package with no runtime-specific imports, consumed by both.
Real example: [packages/core](../../../packages/core/src), [packages/openapi](../../../packages/openapi/src), [packages/formula](../../../packages/formula).
Failure modes: sneaking a Node-only import breaks the browser build; bundle bloat.
Interview angle: "code sharing in a fullstack monorepo."
Drill: verify `core` imports nothing from `fs`/Prisma.

---

## Pattern 14: Discriminated-union domain model
Problem: many variants (field types) with per-variant data and behavior.
General shape: a `type` discriminant + per-type options + per-type class.
Real example: field cores in [packages/core](../../../packages/core/src) with DTOs in [features/field/model/field-dto](../../../apps/nestjs-backend/src/features/field/model/field-dto).
Failure modes: storing options as unvalidated JSON string erases the union at the DB edge.
Interview angle: "model heterogeneous entities."
Drill: count the field-dto subclasses; pick one and find its options schema.

---

## Pattern 15: Dialect provider (abstract the SQL backend)
Problem: support Postgres and SQLite from one codebase.
General shape: an interface of query builders with per-dialect implementations.
Real example: [db-provider/db.provider.interface.ts](../../../apps/nestjs-backend/src/db-provider/db.provider.interface.ts) + [postgres.provider.ts](../../../apps/nestjs-backend/src/db-provider/postgres.provider.ts); dual Prisma schemas from [template.prisma](../../../packages/db-main-prisma/prisma/template.prisma).
Failure modes: lowest-common-denominator SQL; doubled migration testing; dialect-specific bugs slipping through one path.
Interview angle: "cost of multi-database support."
Drill: find one place the two dialects diverge.

---

## Pattern 16: Async context propagation (CLS/AsyncLocalStorage)
Problem: carry request identity/tx/flags through deep call graphs without params.
General shape: enter a store per request; read it anywhere downstream.
Real example: `ClsService<IClsStore>` throughout ([permission.service.ts L71](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L70-L73), [share-db.service.ts L81](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L80-L100)); typed by [types/cls.ts](../../../apps/nestjs-backend/src/types/cls.ts).
Failure modes: implicit dependencies; context loss across non-instrumented async; test setup overhead.
Interview angle: "request-scoped state in Node."
Drill: list four distinct keys read from CLS across the codebase.

---

## Meta-drill

Pick any file you haven't read in `features/` and name every pattern from this catalog it uses. If you can do that in under five minutes, you've built the recognition muscle these cards exist to train. Basic: 1 pattern. Solid: 3 with anchors. Strong: you also spot a *missing* pattern that would improve it and can justify the change.
