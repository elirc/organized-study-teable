# Language & Runtime Model (Node/JS)

## 1. Event loop and why a spreadsheet backend cares

Node runs one JS thread per process; long synchronous work freezes *every* request and every websocket heartbeat. Teable's backend serves REST **and** ShareDB websockets from the same process ([bootstrap.ts](../../../apps/nestjs-backend/src/bootstrap.ts)), so a CPU-heavy recalculation would stall realtime collaboration for all connected users.

Where this repo respects it:
- Heavy recalculation is *deferred to the outbox worker* rather than executed inline ([ComputedUpdatePollingService.ts](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L49-L73)) — the "hybrid" mode does a bounded inline attempt, then hands off.
- The polling worker uses `setImmediate(() => this.start())` in its constructor ([L114-L116](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L107-L117)) — a classic "don't do IO in a constructor; yield to the loop first" move. Know why: constructor runs during DI container wiring; starting a poll loop there would race initialization.

Pitfall checklist: unbounded `JSON.parse` of huge op payloads; synchronous crypto/bcrypt on the request path (look at where password hashing happens); `Array.sort` over ~100k records in one tick.

## 2. Promises: serial vs parallel, and where each is right

Real example of deliberate *serial* work: [record-update.service.ts L86-L147](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L86-L147) — order updates, then typecast, then system fields, then computed orchestration. Each step consumes the previous step's output *and* they share one transaction; parallelizing would corrupt ordering.

Real example of deliberate *parallel* work: cache-key invalidation in [share-db.service.ts L96-L99](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L96-L100) — `Promise.all(clearCacheKeys.map(...))`; deletions are independent, so fan out.

```ts
// Illustrative fake code: not from this repo
// Junior habit: awaiting in a loop when items are independent
for (const key of keys) await cache.del(key);       // N round trips, serial
// Better when independent:
await Promise.all(keys.map((k) => cache.del(k)));   // N round trips, concurrent
// But NOT inside a DB transaction with dependent steps — order is the contract.
```

Rule worth memorizing: **parallelize independent IO; serialize anything that shares a transaction, a version counter, or ordering semantics.** In this repo, op version numbers ([Ops model](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L361-L374)) are ordering semantics.

## 3. Async context: CLS instead of parameter drilling

Teable uses `nestjs-cls` (continuation-local storage, built on Node's `AsyncLocalStorage`) to carry the current user, transaction state, and canary decisions through the call stack without passing them as parameters — e.g. `this.cls.get('user.id')` in [permission.service.ts L71](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L70-L73), `cls.get('useV2')` in [record-open-api.controller.ts L121](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L114-L126), and raw-op accumulation `cls.get('tx.rawOpMaps')` in [share-db.service.ts L81](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L80-L100).

Mental model: `AsyncLocalStorage` is a map keyed by "the async call chain of this request." It survives `await` boundaries because Node propagates the context through the microtask queue.

Tradeoffs (say these in interviews):
- ✅ removes 10-parameter plumbing; makes cross-cutting concerns (auditing, tx state) uniform.
- ❌ implicit dependency — a service that reads CLS is lying about its inputs in its signature; harder to unit test (you must wrap tests in a CLS context); context loss bugs when work crosses to non-instrumented callbacks (queues, timers started outside the request).

**Investigate drill**: find how the outbox worker gets a user context when there is no request. (Look at how [ComputedUpdateDrainService](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/ComputedUpdateDrainService.ts) establishes execution context.) That question — "who is the actor for background work?" — is a senior reflex.

## 4. Error handling shape

- HTTP errors are typed: `CustomHttpException` with `HttpErrorCode` and i18n keys ([custom.exception.ts](../../../apps/nestjs-backend/src/custom.exception.ts), used in [permission.service.ts L80-L99](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L80-L100)). Errors carry a *localization contract*, not just a message — an underrated API-design detail.
- Zod validation errors become 400s in one place ([zod.validation.pipe.ts](../../../apps/nestjs-backend/src/zod.validation.pipe.ts)), not per-controller.
- The outbox records failures as data (`lastError`, `attempts`) instead of logs ([schema L240-L245](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L240-L246)) — errors you can query beat errors you can grep.

## Drills

1. In [record-update.service.ts L86-L147](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L86-L147), mark each `await` as "must be serial" or "could parallelize" and justify. (Most are must-serial — explain via shared tx.)
2. Grep `Promise.all` under `apps/nestjs-backend/src` and classify three uses as safe/unsafe-in-tx.
3. Write a 5-line explanation of why CLS survives `await` but would lose context inside a bare `setTimeout` registered before the store was entered.

Self-grade — Basic: correct serial/parallel labels. Solid: transaction-aware justifications. Strong: you can articulate the CLS tradeoff with a testing consequence.

## Interview angle

- "Explain the event loop / what blocks it" → answer with the one-process REST+websocket coupling here. See [08/01 Q-cards](../08-interview-prep/01-js-ts-node-deep-dive.md).
- "Promise.all vs sequential awaits" → cite the cache-invalidation vs transaction contrast above.
- "How do you carry request context in Node?" → AsyncLocalStorage/CLS with the honest downsides.
- "How do you handle errors in a large API?" → centralized pipe + typed exceptions + errors-as-data in the outbox.
