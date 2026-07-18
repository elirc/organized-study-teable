# Key Flows

Seven end-to-end traces. Each later module reuses a *different* one of these — learn them all. Trace tables list only load-bearing steps; open the anchors and fill in the rest yourself.

---

## Flow 1: Update a record (UI → API → persistence → recalculation → realtime)

Why this flow matters: it is the product's hot path and touches every layer: contract, authz, validation, transaction, dependency recalculation, realtime broadcast.

Open these files first:
- [record-open-api.controller.ts L138-L150](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L138-L150) — the PATCH endpoint
- [record-update.service.ts L61-L180](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L61-L180) — the whole write choreography
- [share-db.service.ts L80-L100](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L80-L100) — post-commit broadcast

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | HTTP | controller L138-150 | `@Permissions('record|update')` + Zod pipe + `x-window-id` header; canary branch to v2 | `IUpdateRecordRo` | authz gap if decorator missing |
| 2 | Guard | [permission.guard.ts](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts#L105-L135) | resolve resourceId from route → role → allowed actions | `Action[]` | wrong resource inference |
| 3 | Service | record-update.service.ts L86 | `prismaService.$tx(...)` opens the transaction | — | long tx holds locks |
| 4 | Validation | L96-L101 → [typecast.validate.ts](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts) | validate against Field defs; optional typecast coercion | typed cell values | silent coercion surprises |
| 5 | Calc | L119-L145 | computed orchestrator wraps the write; link derivation plans FK changes + symmetric ops | `IOpsMap` | fan-out cost on link-heavy bases |
| 6 | Persist | [batch.service.ts](../../../apps/nestjs-backend/src/features/calculation/batch.service.ts) | ops applied to physical table + `ops` table rows (versioned) | SQL + op JSON | version conflict |
| 7 | Post-commit | share-db.service.ts L80-L100 | `bindAfterTransaction`: publish ops, emit events, clear perf-cache keys | `IRawOpMap[]` | broadcast lost if process dies between commit and publish |
| 8 | Undo | [record-open-api.controller.ts L145](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L145) + [undo-redo-stack.service.ts](../../../apps/nestjs-backend/src/features/undo-redo/stack/undo-redo-stack.service.ts#L19-L48) | operation pushed to per-window undo stack in cache (TTL) | `IUndoRedoOperation` | undo lost on cache eviction |

Validation and authorization: steps 1–2 and 4 (three distinct layers: route contract, permission guard, field-level typecast).
Persistence and side effects: steps 5–7. Note the deliberate ordering — side effects (broadcast, events) fire **after** commit, not inside the transaction.
Tests that cover it: [record.e2e-spec.ts](../../../apps/nestjs-backend/test/record.e2e-spec.ts) and dozens of siblings (`record-*.e2e-spec.ts`, `computed-*.e2e-spec.ts`).

What juniors usually miss: the write is *op-based* — the REST call is converted into the same op format the realtime path uses, so both paths converge.
What seniors notice: `bindAfterTransaction` is a homegrown post-commit hook. If the process crashes after commit but before publish, clients miss an update until refetch — acceptable for UI sync; the *durable* recalculation went through the outbox instead.
Interview angle: "walk me through a write path" and "where do you put side effects relative to a transaction?" — this flow answers both.
Drill: predict what happens if two users PATCH the same cell simultaneously, then find the mechanism that decides (op versioning, `@@unique([collection, docId, version])` on [Ops](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L361-L374)).
Self-grade — Basic: name the layers in order. Solid: explain typecast vs Zod validation difference. Strong: explain why broadcast is post-commit and what's lost on crash.

---

## Flow 2: Sign-in and session (auth boundary)

Why this flow matters: session auth + the anonymous-access override pattern are reused everywhere; misunderstanding `@AllowAnonymous` is a real security foot-gun.

Open these files first:
- [auth.controller.ts](../../../apps/nestjs-backend/src/features/auth/auth.controller.ts#L32-L40) — signout via SessionService
- [features/auth/session](../../../apps/nestjs-backend/src/features/auth/session) — express-session integration
- [auth.guard.ts](../../../apps/nestjs-backend/src/features/auth/guard/auth.guard.ts) — global authn gate
- [strategies](../../../apps/nestjs-backend/src/features/auth/strategies) — passport local/jwt/api-key strategies

Trace: browser POST credentials → passport local strategy validates (bcrypt) → session persisted (cookie) → subsequent requests hydrate `cls.get('user.id')` via middleware → guards read CLS, not the request directly. The websocket path authenticates separately via [share-db/auth.middleware.ts](../../../apps/nestjs-backend/src/share-db/auth.middleware.ts) using the same session.

What juniors usually miss: `@AllowAnonymous()` on a *controller class* ([record-open-api.controller.ts L75](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L75)) doesn't mean "no auth" — it means "authn optional, authz still enforced per-route via permissions," enabling share-link access.
What seniors notice: session state in CLS (`nestjs-cls`) is request-scoped async context — the Node equivalent of thread-locals, with the same testing and implicit-dependency costs.
Interview angle: sessions vs JWT; where anonymous access should clamp permissions.
Drill: find where a share-link user's permissions get restricted. Answer: `SHARE_EXCLUDED_PERMISSIONS` at [permission.service.ts L31-L41](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L31-L41).
Self-grade — Basic: locate strategy + guard. Solid: explain CLS hydration. Strong: articulate the AllowAnonymous + per-route permission design and its failure mode (route added without `@Permissions`).

---

## Flow 3: Realtime sync (ShareDB OT)

Why this flow matters: this is the collaboration engine — the reason Teable isn't "just CRUD." OT concepts (doc versions, transform, presence) are senior interview material.

Open these files first:
- [share-db.service.ts L43-L100](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L43-L100) — server setup: `maxSubmitRetries: 3`, presence on, Redis pub/sub when cache provider is redis
- [share-db.adapter.ts](../../../apps/nestjs-backend/src/share-db/share-db.adapter.ts) — custom DB adapter mapping ShareDB collections to Prisma
- [Ops model](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L361-L374) — `@@unique([collection, docId, version])`

Trace: client (sdk) opens websocket → auth middleware validates session → client subscribes to docs (records/fields/views) → any committed write (REST or ws) produces raw ops → after commit, `publishOpsMap` pushes to subscribers (via Redis pub/sub across instances) → clients transform/apply.

What juniors usually miss: REST writes and realtime writes converge on the same op stream; there is one source of truth for "what changed."
What seniors notice: the unique constraint on `(collection, docId, version)` is the optimistic-concurrency backbone; `maxSubmitRetries: 3` is the bounded retry on transform conflicts. Multi-instance correctness depends on Redis pub/sub being configured — memory pub/sub on two replicas silently partitions realtime ([share-db.service.ts L65-L74](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L65-L74)).
Interview angle: "how would you build collaborative editing?" — you can describe OT with doc versions and a concrete schema.
Drill: write down what happens when two clients submit ops against the same doc version; verify against ShareDB's submit/retry semantics.
Self-grade — Basic: name the tables and transport. Solid: explain version conflict handling. Strong: explain the multi-instance pub/sub requirement and the failure mode without it.

---

## Flow 4: Attachment upload (3-phase, storage adapters)

Why this flow matters: presigned upload is a canonical pattern (interviews love it), and the adapter factory is textbook ports-and-adapters.

Open these files first:
- [attachments.controller.ts L35-L88](../../../apps/nestjs-backend/src/features/attachments/attachments.controller.ts#L35-L88) — `POST /signature` → `POST /upload/:token` → `POST /notify/:token`
- [plugins/storage.ts L19-L41](../../../apps/nestjs-backend/src/features/attachments/plugins/storage.ts#L19-L41) — provider switch: local/minio/s3/aliyun
- [attachments-storage.service.ts](../../../apps/nestjs-backend/src/features/attachments/attachments-storage.service.ts) — signed read URLs, cache

Trace: client asks for signature (gets token + target) → uploads bytes (direct to object storage, or through the server for `local`) → notifies server, which records metadata in [Attachments](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L428) → cell values store attachment references → reads go through presigned URLs with cached signatures (invalidated on rename — see [record-update.service.ts L149-L154](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L149-L154)).

What juniors usually miss: the upload is *not* one POST with bytes; the 3-phase design keeps large payloads off the API server when a real object store is configured.
What seniors notice: `notify` is client-driven — investigate what happens when a client uploads but never notifies (orphaned blobs) or notifies for a token it didn't upload (integrity check?). That's a review-question generator.
Interview angle: "design file uploads" — presign, direct-to-storage, metadata commit, signed reads.
Drill: map each phase to its authorization check; find the guard on `/upload/:token` ([attachments/guard](../../../apps/nestjs-backend/src/features/attachments/guard)).
Self-grade — Basic: name the 3 phases. Solid: explain why presign exists. Strong: name two orphan/abuse scenarios and where you'd add cleanup.

---

## Flow 5: Computed-field recalculation via the outbox (async reliability)

Why this flow matters: this is the repo's most senior subsystem — a durable outbox with claim locks, retries, dead-lettering, and pause scopes. If you internalize one async pattern this year, make it this one.

Open these files first:
- [ComputedUpdateOutbox model L231-L266](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L266) — status, attempts/maxAttempts, nextRunAt, lockedAt/lockedBy, planHash, runId
- [ComputedUpdatePollingService.ts](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L49-L117) — hybrid (inline push + polling fallback) vs external (poll-only) modes; `FOR UPDATE SKIP LOCKED`
- [ComputedUpdateDrainService.ts](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/ComputedUpdateDrainService.ts) — the drain logic
- [computed-outbox-recovery.e2e.spec.ts](../../../packages/v2/e2e/src/computed-outbox-recovery.e2e.spec.ts) — crash-recovery tests

Trace:

| Step | Owner | What happens | Risk handled |
| --- | --- | --- | --- |
| 1 | Write tx | outbox row inserted **in the same transaction** as the data change (seed records + plan) | atomicity: job can't be lost if commit succeeds |
| 2 | Hybrid push | inline attempt right after commit for low latency | latency |
| 3 | Poller | claims batches with `FOR UPDATE SKIP LOCKED` (multi-worker safe), `lockedBy` = workerId | double-processing |
| 4 | Execute | recompute affected fields level by level (`syncMaxLevel`, steps/edges from the dependency graph) | ordering |
| 5 | Failure | `attempts++`, backoff via `nextRunAt`; at `maxAttempts` → [ComputedUpdateDeadLetter](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L280-L314) with `traceData` | poison messages |
| 6 | Operations | [ComputedUpdatePauseScope](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L316-L330) pauses a base/table during incidents | blast-radius control |

What juniors usually miss: why not "just recalculate in the request"? Because link fan-out can touch millions of rows; the request would time out and a crash would lose work.
What seniors notice: dedup via `planHash` (+ a pending-unique index added in migration [20260129203000](../../../packages/db-main-prisma/prisma/postgres/migrations/20260129203000_add_outbox_pending_unique_index/migration.sql)); run tracking (`runId`, `runTotalSteps`) for progress observability. This is what "designed for operations" looks like.
Interview angle: the textbook answer to "how do you guarantee side effects happen if the transaction commits?" — transactional outbox. You can cite a production-shaped implementation, including the parts most textbook answers omit (dead letter, pause scopes, dedup).
Drill: read the recovery e2e spec and list which crash points it simulates; then name one it doesn't.
Self-grade — Basic: define outbox. Solid: explain SKIP LOCKED claiming + retries. Strong: explain hybrid mode's latency/durability tradeoff and the dedup strategy.

---

## Flow 6: Shared view (anonymous security boundary)

Why this flow matters: it's the clearest security boundary in the repo — anonymous internet users reading (and sometimes writing) tenant data through a deliberately narrow aperture.

Open these files first:
- [share.controller.ts](../../../apps/nestjs-backend/src/features/share/share.controller.ts#L81-L152) — `/:shareId/view/auth` (password → token), then records/aggregations/row-count/form-submit endpoints
- [share-auth.service.ts](../../../apps/nestjs-backend/src/features/share/share-auth.service.ts) — share token issuance
- [View.shareId / shareMeta](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L346-L348)
- [permission.service.ts L31-L41](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L31-L41) — permissions that can never flow through a share

Trace: visitor hits `/share/:shareId` page → optional password auth issues a share-scoped JWT cookie → share endpoints resolve the view, **clamp all reads to that view's filters/column visibility**, and expose only whitelisted operations (form submit, copy) → `SHARE_EXCLUDED_PERMISSIONS` blocks re-sharing/inviting even if `allowEdit` is on.

What juniors usually miss: the share boundary is enforced server-side per request — hiding columns in the UI is decoration; the filter/projection in the share service is the actual control.
What seniors notice: every new share endpoint is an IDOR risk; the deny-list of excluded permissions is a *second* defense assuming the first (role clamp) fails. Defense in depth, expressed in 7 lines.
Interview angle: "design public sharing for a multi-tenant app" — scoped token, server-side projection, deny-list for privilege escalation.
Drill: pick one share endpoint and trace exactly where the view's filter is applied to the query. Note whether record-level data outside the view could leak via aggregations.
Self-grade — Basic: describe token flow. Solid: locate the clamp. Strong: propose a test that would catch a leak (e.g., hidden-column values in aggregation responses).

---

## Flow 7: Undo/redo (client-correlated server state)

Why this flow matters: undo across a collaborative, computed system is genuinely hard; the design choices here (per-window stacks, cache TTL) are a masterclass in pragmatic scoping.

Open these files first:
- [undo-redo-stack.service.ts L19-L48](../../../apps/nestjs-backend/src/features/undo-redo/stack/undo-redo-stack.service.ts#L19-L48) — stacks keyed `operations:undo:{userId}:{tableId}:{windowId}` in cache with TTL
- [undo-redo/operations](../../../apps/nestjs-backend/src/features/undo-redo/operations) — one reversible-operation class per action type (create/delete/update records, fields, views, paste)
- [record-open-api.controller.ts L145](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L145) — `x-window-id` header ties HTTP writes to a window's stack

Trace: mutating endpoints receive `x-window-id` → after success, an operation object (with inverse data) is pushed to that window's undo stack → `POST undo` pops, executes the inverse through the same services (so recalculation and broadcast happen again), pushes onto redo stack.

What juniors usually miss: undo is not "restore a snapshot" — it's "apply the inverse operation through the normal write path," so permissions, recalculation, and realtime all still apply.
What seniors notice: stacks live in cache with expiration ([L33-L38](../../../apps/nestjs-backend/src/features/undo-redo/stack/undo-redo-stack.service.ts#L33-L38)) — undo history is deliberately *not durable*. Cheap, self-cleaning, acceptable loss. Scoping by windowId avoids cross-tab confusion but means "undo" in another tab can't see your change. Every one of these is a tradeoff you can narrate.
Interview angle: "how would you implement undo?" — command pattern with inverse operations; discuss durability scoping.
Drill: open [update-records.operation.ts](../../../apps/nestjs-backend/src/features/undo-redo/operations/update-records.operation.ts) and identify what data is captured at do-time to enable undo.
Self-grade — Basic: locate stack + header. Solid: explain inverse-through-the-write-path. Strong: argue for/against durable undo stacks and name the migration cost.
