# Annotation Drills

For each excerpt, write down: **Inputs** (and their trust level), **Outputs**, **Dependencies** (incl. hidden ones like CLS), **Invariants** it protects, **Side effects**, **Failure modes**. Then compare to the rubric. Open the file — don't work from the excerpt alone.

Grading for every drill: **Basic** = you named inputs/outputs. **Solid** = you found the hidden dependency and one invariant. **Strong** = you named a failure mode the code doesn't currently handle and how you'd test it.

---

## Drill 1 — `hasClientStream` type guard
File: [share-db.service.ts L25-L41](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L25-L41)
Focus: narrowing `unknown` without casts.
Rubric: Input is `unknown` (fully untrusted — a ShareDB agent). Output is a type predicate. No side effects. Invariant: never touches `.stream` unless it's proven present. Failure mode it prevents: `TypeError` on a malformed agent. Strong: note it only checks `'write' in stream || 'send' in stream` — a stream with neither is treated as no-stream; is that always right?

---

## Drill 2 — post-commit broadcast
File: [share-db.service.ts L80-L102](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L80-L102)
Focus: effect placement + context handoff.
Rubric: Inputs from CLS (`tx.rawOpMaps`, `clearCacheKeys`) — hidden dependency. Side effects: update table meta, publish ops, emit events, clear cache. Invariant: runs only *after* commit (registered via `bindAfterTransaction`). Failure mode: crash after commit, before publish → clients miss the update until refetch (at-most-once); cache keys not cleared → stale reads. Strong: it clears CLS keys first (L81-L82) so a later tx can't double-publish — why order matters.

---

## Drill 3 — deriving tableIds from op collection keys
File: [share-db.service.ts L108-L129](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L108-L129)
Focus: parsing structured ids.
Rubric: Input is `IRawOpMap[]`; collection keys look like `{prefix}_{tableId}`. Output: bulk `updateMany` of `lastModifiedTime`. Invariant: only Record/View/Field collections bump table meta. Failure mode: `c.split('_')[1]` assumes id format — a collection key without that shape yields `undefined` in the `in` list. Strong: propose a test with a malformed collection key; is `undefined` filtered before the query?

---

## Drill 4 — the record update choreography
File: [record-update.service.ts L86-L147](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L86-L147)
Focus: transaction scope and step ordering.
Rubric: Inputs: table, scoped records, order, typecast flag. Hidden deps: CLS (windowId, user), many injected services. Invariants: all steps share one `$tx`; computed orchestration wraps the base write so derived ops publish together. Side effects: physical write, op rows, FK changes, link symmetric ops. Failure modes: long tx holds locks; a throw anywhere rolls back everything (good). Strong: identify why link derivation must happen *inside* the same tx as the base write (symmetric consistency).

---

## Drill 5 — `$tx` join-or-open
File: [prisma.service.ts L109-L149](../../../packages/db-main-prisma/src/prisma.service.ts#L109-L149)
Focus: ambient unit-of-work.
Rubric: Input: a function; optional tx options. Behavior: if a tx client exists in CLS, join it (L118-L121); else open one, stash client in CLS, run, clean up in `finally`, then fire `afterTxCb`. Invariant: no nested DB transactions; CLS client always cleared. Failure mode: `fn` schedules async work that resolves after `finally` → runs without the tx client. Strong: explain why `afterTxCb` is outside `super.$transaction` (must run post-commit, not pre-commit).

---

## Drill 6 — permission decision tree
File: [permission.guard.ts L240-L282](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts#L240-L282)
Focus: authorization branching.
Rubric: Inputs: required `Action[]` (from metadata), `resourceId` (from route), `accessTokenId` (CLS). Invariant: token requests without permission metadata are rejected unless token-flagged (L246-L254). Side effect: caches resolved permissions in CLS (L206). Failure mode: a mutating route with no `@Permissions` returns `true` (L256-L258) — safe only if authn already gated it. Strong: articulate the IDOR dependency on `resourceId` being the mutated resource.

---

## Drill 7 — share permission exclusions
File: [permission.service.ts L31-L41](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L31-L41)
Focus: deny-list as defense in depth.
Rubric: A `Set<Action>` of permissions never granted via shares. No inputs/outputs — it's a policy constant. Invariant: even with `allowEdit` + a logged-in user, these five actions are blocked. Failure mode it guards: privilege escalation through a share link. Strong: what new action would you add here before shipping a "share can add comments" feature, and why is a deny-list safer than an allow-list here (fail-closed for *new* actions vs fail-open)?

---

## Drill 8 — user typecast coercion
File: [typecast.validate.ts L52-L76](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts#L52-L76)
Focus: coercing untrusted input.
Rubric: Input: `unknown` (string | array | object). Output: `string | undefined`. Invariant: object identity resolved by priority `id ?? email ?? title ?? name`. Side effects: none (pure). Failure mode: array of names silently `join()`ed — a user could get surprising multi-user assignment. Strong: is there any input that produces a valid-looking but wrong user reference? Design the test.

---

## Drill 9 — outbox polling config modes
File: [ComputedUpdatePollingService.ts L49-L117](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L49-L117)
Focus: config-as-strategy + lifecycle.
Rubric: Inputs: worker + config + logger (DI). Invariant: auto-start only if `config.enabled`, and via `setImmediate` (don't block the constructor). Side effect: starts a polling loop. Failure modes: enabling on every replica without external mode → duplicated inline work (mitigated by SKIP LOCKED at claim time); constructor throwing would break DI. Strong: explain hybrid vs external mode's latency/durability tradeoff from the config alone.

---

## Drill 10 — undo stack cache keys
File: [undo-redo-stack.service.ts L19-L48](../../../apps/nestjs-backend/src/features/undo-redo/stack/undo-redo-stack.service.ts#L19-L48)
Focus: scoping + durability choice.
Rubric: Inputs: userId, tableId, windowId. Output: undo/redo arrays. Key shape `operations:undo:{userId}:{tableId}:{windowId}`. Invariant: stacks are per-window; TTL bounds growth. Side effect: cache writes with expiration. Failure mode: eviction/restart loses history (chosen tradeoff). Strong: what breaks if two browser tabs share a windowId? What if they don't (current design)?

---

## Meta-exercise

After all ten, list the recurring hidden dependency you kept discovering. (Answer: CLS. Nearly every backend unit secretly depends on request context.) That realization — "this codebase's real dependency graph includes an invisible context object" — is a senior-level insight you can state in an interview about implicit dependencies.
