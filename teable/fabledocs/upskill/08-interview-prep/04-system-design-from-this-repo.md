# System Design: "Design Airtable" (from this repo)

The full whiteboard exercise, reverse-engineered from Teable. At each step: what to say, what *this repo actually chose* (with anchors), and what a stronger/simpler alternative looks like. Interviewers grade structure and tradeoff-reasoning, not a single right answer.

## The prompt

*"Design a no-code database like Airtable: users create tables with typed columns, add rows, define relationships and computed fields, filter/sort into views, collaborate in real time, and share views publicly."*

## Step 0: Clarify and scope (always do this first)

Ask: read-heavy or write-heavy? scale (rows per table, concurrent editors)? real-time required? multi-tenant? self-host? Junior skips this and starts drawing boxes. Mid-level bounds the problem. State assumptions: multi-tenant SaaS, real-time collaboration, up to ~millions of rows per table, Postgres.

## Step 1: Requirements

- Functional: CRUD tables/fields/records; field types incl. links + computed (formula/lookup/rollup); views (filter/sort/group); realtime; sharing; permissions.
- Non-functional: low-latency edits, collaborative consistency, tenant isolation, durability of derived data, operability.

## Step 2: API sketch

Resource REST: `/api/table/:tableId/record/:recordId` etc., contracts as schemas.
- Repo: [record-open-api.controller.ts](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts), Zod contracts in [openapi](../../../packages/openapi/src).
- Junior: lists endpoints. Mid: adds validation + auth per route + pagination caps. Senior: notes action endpoints (form submit, button) don't fit CRUD and that the contract is the shared source of truth for the client.

## Step 3: Data model — the crux

The central decision: how to store user-defined typed columns.
- Options: (a) EAV, (b) JSONB blob per row, (c) **dynamic real columns via runtime DDL**.
- Repo chose (c): meta schema (`TableMeta.dbTableName`, `Field.dbFieldName`, [schema L134-229](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L134)) + physical tables with system columns `__id`/`__version`.
- Say the tradeoff out loud: (c) gets real indexes/types/SQL for filter/sort/aggregate (the product's value) at the cost of runtime DDL — locks, rewrites, prepared-statement cache breakage ([Makefile L47](../../../Makefile#L47)). (a) avoids DDL but joins are miserable; (b) is flexible but weakly typed and awkward to aggregate.
- Answer levels: Junior proposes JSONB. Mid weighs all three. Senior picks (c) *because* the product is a database and justifies the operational cost, then names the mitigation (size-aware DDL — senior project P5).

Relationships & computed fields: a `Reference` edge table ([schema L376-386](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L376-L386)) forms a DAG; link fields fan out one change to many records ([calculation/README.md](../../../apps/nestjs-backend/src/features/calculation/README.md)).

## Step 4: The write path

Wrap validation → typecast → persistence → link derivation in one transaction; recalculate computed fields; broadcast.
- Repo: [record-update.service.ts L86-147](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L86-L147).
- Key tradeoff to volunteer: heavy recalculation is *not* done inline — it goes to a transactional outbox ([schema L231-266](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L266)) so the request stays fast and work survives crashes. Broadcast is post-commit (at-most-once, self-healing).

## Step 5: Realtime

Operational transformation over websockets; versioned ops; cross-instance via Redis pub/sub.
- Repo: [share-db.service.ts](../../../apps/nestjs-backend/src/share-db/share-db.service.ts), [Ops unique(collection,docId,version)](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L361-L374).
- Junior: "use websockets." Mid: OT with doc versions, optimistic concurrency, bounded retries. Senior: multi-instance requires shared pub/sub or realtime partitions (risk R2); alternative is CRDT — heavier, avoids central transform.

## Step 6: Permissions & sharing

Role→action model; resource-scoped guard; anonymous shares with server-side projection + escalation deny-list.
- Repo: [permission.guard.ts](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts), [permission.service.ts L31-116](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L31-L116).
- Senior flags the leak risk: every share response path must apply the view clamp (risk R7).

## Step 7: Scaling concerns

- Reads: caching + view-scoped queries + pagination caps.
- Writes: short transactions, async fan-out via outbox, SKIP LOCKED workers scale horizontally.
- DDL under load: size-aware path.
- Realtime: Redis pub/sub; shard by base.
- Say what breaks first: computed fan-out on link-heavy bases; runtime DDL on huge tables.

## Whole-answer arc (say this shape)

Clarify → requirements → data model (spend the most time here, it's the crux) → write path → realtime → permissions → scaling → "what breaks first + how I'd de-risk." Lead with tradeoffs, cite what a real system (this one) chose, and always name the alternative.

---

## Variation prompts (interviewers pivot mid-design)

### V1: "Now add strict multi-tenancy / data isolation."
Discuss: per-tenant schema vs shared-schema-with-scoping (Teable is shared-schema, scoped by resource + collaborator). Row-level security as defense-in-depth. Blast radius of a missing tenant filter. What changes in the query layer and the guard.

### V2: "Now support 10x write traffic."
Discuss: the write transaction becomes the bottleneck (locks); shrink it, push more to the outbox; partition/shard bases; batch ops; read replicas for aggregations; back-pressure on realtime. Where optimistic-concurrency retries thrash under contention.

### V3: "Now make computed fields update in <100ms."
Discuss: hybrid mode (inline push + polling, [ComputedUpdatePollingService L61-64](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L61-L64)); bound fan-out depth (`syncMaxLevel`); incremental recomputation via the `Reference` DAG (only dirty subgraph); the latency/throughput/consistency tradeoff.

### V4: "Now add offline editing."
Discuss: this pushes toward CRDTs over OT (offline merge without a central server); local op log + sync on reconnect; conflict resolution; how the current version-chain model would struggle offline.

### V5: "A tenant's recalculation is stuck and lagging everyone."
Discuss: pause scope to isolate the blast radius ([ComputedUpdatePauseScope](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L316-L330)); dead-letter inspection; per-tenant worker fairness/quotas; this is an *operations* answer, which seniors give and juniors don't.

---

## Self-grade

Basic: you covered API + data model + realtime. Solid: you spent the most time on the data-model decision and named alternatives at each step. Strong: you led with clarifying questions, volunteered tradeoffs before being asked, cited what a real system chose, and answered a variation by naming what breaks first and the reversible mitigation. Rehearse the full arc once against a timer; then do two variations cold.
