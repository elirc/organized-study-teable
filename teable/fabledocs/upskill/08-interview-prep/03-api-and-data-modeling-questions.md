# API & Data Modeling Q-Cards

Twelve cards. These are the highest-yield for a backend-leaning mid-level loop. Anchor every answer.

---

## Q1: REST vs RPC — how is this API shaped?
Testing: API design vocabulary.
Anchor: resource routes like `api/table/:tableId/record/:recordId` ([record-open-api.controller.ts L74](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L72-L76)).
Junior: "REST uses HTTP verbs on resources."
Mid adds: Teable is resource-oriented REST (nested resources, verbs = methods) with contracts in [openapi](../../../packages/openapi/src); some actions (button click, form submit) are RPC-ish POSTs because they're not CRUD.
Senior includes: pure REST gets awkward for actions and cross-resource ops; a pragmatic API mixes resource CRUD with action endpoints — and that's fine when each is deliberate.
Follow-up: how would you model "archive" — verb, sub-resource, or field?
Drill: classify three Teable endpoints as CRUD vs action.

---

## Q2: How do you validate request input?
Testing: boundary discipline.
Anchor: [ZodValidationPipe](../../../apps/nestjs-backend/src/zod.validation.pipe.ts) + typecast ([typecast.validate.ts](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts)).
Junior: "Check required fields."
Mid adds: shape validation (Zod, at the pipe) is separate from business validation (typecast against field types) — both run, they catch different things.
Senior includes: validate at the boundary because types are erased at runtime; keep the schema as the single source (`z.infer`); coercion rules that change data (string→number) are business logic and need their own tests.
Follow-up: where does shape validation stop and business validation start?
Drill: give an example that passes Zod but fails typecast.

---

## Q3: Design pagination for a large list.
Testing: scalability.
Anchor: `skip`/`take` with a max page size in [get-list.ts L188-213](../../../packages/openapi/src/record/get-list.ts#L188-L213).
Junior: "LIMIT/OFFSET."
Mid adds: Teable uses `skip`/`take` capped at a max (rejects over-large `take`, negative `skip`). Offset pagination is simple but degrades deep in the list (the DB still scans skipped rows).
Senior includes: cursor/keyset pagination for deep or realtime lists (stable under inserts); the tradeoff — offset is random-access and simple, cursor is efficient but sequential. For a live grid, keyset avoids "page drift" as rows change.
Follow-up: when would you switch this to cursor-based?
Drill: state the failure mode of OFFSET at page 10,000.

---

## Q4: Prevent IDOR / enforce object-level authz.
Testing: security (high-frequency question).
Anchor: [permission.guard.ts L240-282](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts#L240-L282).
Junior: "Check the user is logged in."
Mid adds: authn ≠ authz; Teable resolves permissions against the *route's resourceId* before the handler, so changing an id in the URL still hits an ownership check.
Senior includes: safety rests on two invariants — every mutating route carries `@Permissions`, and the authorized resource is the mutated one; list/aggregation endpoints must scope by tenant too (the share-aggregation leak class). Audit method: enumerate routes, verify both.
Follow-up: how would you test for IDOR?
Drill: describe a two-tenant id-swap test.

---

## Q5: Design a permission model for multi-tenant SaaS.
Testing: authz modeling.
Anchor: [Collaborator L465](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L465), roles→actions ([permission.service.ts L60-116](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L60-L116)), `getMaxLevelRole`.
Junior: "Roles like admin/user."
Mid adds: collaborator = principal (user or department) × resource (space/base) × role; role expands to an action set (`record|update`); effective role is the max across memberships.
Senior includes: department principals for org-scale management; share links as a restricted principal with a deny-list; access tokens as least-privilege principals; hierarchy (space→base→table) with inherited resolution.
Follow-up: how do share links and tokens fit the same model?
Drill: resolve the role for a user in two departments with different roles.

---

## Q6: Guarantee a side effect happens iff the transaction commits.
Testing: reliability (senior-favorite).
Anchor: transactional outbox ([schema L231-266](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L266), [worker](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts)).
Junior: "Do it after the transaction."
Mid adds: after-commit can be lost on crash; before-commit runs for rolled-back writes. The outbox writes the job *in the same transaction*, then a worker drains it — at-least-once.
Senior includes: consumer must be idempotent (dedup via `planHash`); retries + backoff + dead-letter for poison jobs; SKIP LOCKED for multi-worker safety; pause scopes for incident control. Ephemeral effects can skip all this (post-commit hook).
Follow-up: at-least-once vs exactly-once?
Drill: name the failure each outbox column prevents.

---

## Q7: Optimistic locking with version columns.
Testing: concurrency.
Anchor: `__version` ([batch.service.ts L104-140](../../../apps/nestjs-backend/src/features/calculation/batch.service.ts#L104-L140)), unique op chain ([Ops L361-374](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L361-L374)).
Junior: "Add a version column."
Mid adds: write conditioned on unchanged version; conflict → retry/transform; Teable enforces a gap-free version chain via a unique constraint.
Senior includes: bounded retries, contention thrash, and when to prefer pessimistic (queue claiming uses SELECT FOR UPDATE SKIP LOCKED instead).
Follow-up: what happens at retry exhaustion?
Drill: trace two concurrent writes to one record.

---

## Q8: Design the schema for a flexible spreadsheet (user-defined columns).
Testing: data modeling depth.
Anchor: meta schema + dynamic physical tables ([03/02](../03-architecture-and-patterns/02-data-model-and-persistence.md)); `TableMeta.dbTableName`, `Field.dbFieldName`.
Junior: "A JSON column per row."
Mid adds: options are EAV, JSONB, or dynamic real columns. Teable creates real columns via runtime DDL so it gets real indexes/types/SQL for filter/sort/aggregate — the product's core value.
Senior includes: the cost is runtime DDL (locks, rewrites, prepared-statement cache breakage — `statement_cache_size=1`); EAV kills joins, JSONB weakens typing/aggregation. The choice follows from "the product IS a database."
Follow-up: when would JSONB be the better call?
Drill: list two costs of dynamic DDL and one mitigation.

---

## Q9: Caching and invalidation.
Testing: correctness under caching.
Anchor: cache-key clears post-commit ([share-db.service.ts L96-100](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L96-L100)); presigned-URL cache invalidation on rename ([record-update.service.ts L149-154](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L149-L154)).
Junior: "Cache reads to go faster."
Mid adds: the hard part is invalidation — Teable clears cache keys after commit and invalidates presigned URLs before returning renamed attachments so responses aren't stale.
Senior includes: invalidate on write, key by the thing that changes, invalidate *before* the read that must be fresh; cache stampede and staleness windows are the failure modes.
Follow-up: cache-aside vs write-through?
Drill: explain the rename→URL invalidation ordering.

---

## Q10: Migrations without downtime.
Testing: operational maturity.
Anchor: outbox evolution migrations ([prisma/postgres/migrations](../../../packages/db-main-prisma/prisma/postgres/migrations)); dual-provider ([template.prisma](../../../packages/db-main-prisma/prisma/template.prisma)).
Junior: "Run an ALTER."
Mid adds: expand→backfill→enforce→contract, backward-compatible at each step; Teable added outbox columns/indexes in three incremental migrations, not one rewrite.
Senior includes: both Postgres and SQLite must pass; *physical* user tables aren't in Prisma migrations, so system-column changes need custom logic; every step reversible.
Follow-up: how do you add a NOT NULL column to a huge table safely?
Drill: write the four-step plan for a column rename.

---

## Q11: Idempotency in APIs.
Testing: reliability.
Anchor: outbox `planHash` dedup ([schema L247, migration 20260129203000](../../../packages/db-main-prisma/prisma/postgres/migrations/20260129203000_add_outbox_pending_unique_index/migration.sql)).
Junior: "Don't process twice."
Mid adds: retried requests/jobs must be safe to repeat; Teable dedups pending recalculations by `planHash` + a unique index, and recomputation is idempotent by construction (output is a function of inputs).
Senior includes: idempotency keys for mutating endpoints (webhooks/payments); natural idempotency (pure recompute) vs enforced (dedup table/key).
Follow-up: how would you make record-create idempotent?
Drill: distinguish natural vs enforced idempotency with a repo example.

---

## Q12: Transactions across multiple service methods.
Testing: transaction management.
Anchor: ambient UoW via `$tx`/CLS ([prisma.service.ts L109-160](../../../packages/db-main-prisma/src/prisma.service.ts#L109-L160)).
Junior: "Wrap everything in one transaction."
Mid adds: Teable stores the tx client in async context so nested `$tx` calls join rather than nest; `txClient()` returns the ambient tx transparently — services compose without passing `tx`.
Senior includes: the failure mode — work that escapes the async chain (timers/queues) silently runs outside the tx; keep transactions short (heavy work → outbox) to avoid lock contention.
Follow-up: what's the risk of a long-running transaction?
Drill: explain why nested `$tx` doesn't open a second DB transaction.

---

## Rehearsal

Q4, Q6, Q8, Q10 are the ones panels reach for repeatedly. Drill those four until each is a fluent 90-second answer with an anchor. The [system design walkthrough](04-system-design-from-this-repo.md) chains them together.
