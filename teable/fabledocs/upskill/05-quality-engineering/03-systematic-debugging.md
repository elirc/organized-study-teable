# Systematic Debugging

The method, then five repo-specific scenarios. The method is the transferable skill; interviewers in debugging rounds are grading the method, not whether you happen to know the bug.

## The loop

1. **Reproduce** deterministically. A bug you can't reproduce, you can't fix — you can only guess.
2. **Narrow** with a bisection question: "is it in layer A or layer B?" Halve the search space each step.
3. **Hypothesize** one cause, cheaply testable.
4. **Test the hypothesis** with the cheapest probe (a log, a breakpoint, a query) — not by rewriting code.
5. **Fix the root cause**, not the symptom.
6. **Add regression coverage** so it can't silently return.

Tools in this repo: Node debugger (`pnpm start-debug`, [apps/nestjs-backend/package.json L40](../../../apps/nestjs-backend/package.json#L36-L42)), query logging (Prisma), the outbox/dead-letter tables as *built-in observability* for async bugs, CI logs, browser devtools + React DevTools for the SDK, ShareDB op inspection.

---

## Scenario 1: "A computed rollup shows a stale value"
Reproduction: update a linked record's number; the rollup in the other table doesn't change (or lags).
First question: did the recalculation **fail** or **never get enqueued**?
Narrowing path:
1. Query the outbox: is there a row for this change? No → enqueue path failed (was it in the same tx? did the write commit?). Yes → drain path.
2. Row present but old `status`/high `attempts` → check `lastError`; is it in [ComputedUpdateDeadLetter](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L280-L314)?
3. No worker draining → is the poller enabled/running ([ComputedUpdatePollingService](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L107-L117))?
Useful probes: `SELECT status, attempts, last_error FROM computed_update_outbox WHERE ...`; dead-letter `trace_data`.
Likely root causes: enqueue outside the tx; cycle/order bug in `Reference`; worker not running; poison job dead-lettered.
Regression test: recipe 5 in [02-writing-tests-here.md](02-writing-tests-here.md) — await the update event, assert the derived value.
Senior lesson: the schema *is* the debugger here — errors are queryable data, not lost logs.

---

## Scenario 2: "Two users edited the same cell; one edit vanished"
Reproduction: concurrent PATCH to one record.
First question: was it a lost **write** or a lost **broadcast**?
Narrowing path:
1. Read the physical row + `ops` table: are both versions present? If the second write is absent → concurrency, not realtime.
2. Check for a unique-violation retry exhaustion (`maxSubmitRetries: 3`, [share-db.service.ts L58-63](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L58-L63)).
3. Both writes present but a client shows old value → broadcast/pub-sub issue (multi-instance, no Redis → risk R2).
Useful probes: `ops` rows for the doc; instance count + cache provider config.
Likely root causes: transform-retry exhaustion under contention; memory pub/sub across replicas.
Regression test: an e2e simulating two submits at the same version.
Senior lesson: distinguish "data is wrong" from "one client's view is wrong" *before* touching code.

---

## Scenario 3: "Anonymous share leaks a hidden column"
Reproduction: open a shared view whose config hides column X; hit the aggregation endpoint; see X's stats.
First question: is the clamp applied to **records** but not **aggregations**?
Narrowing path:
1. Confirm record reads exclude X ([share.controller.ts L129](../../../apps/nestjs-backend/src/features/share/share.controller.ts#L129)).
2. Inspect the aggregation endpoint ([L103-116](../../../apps/nestjs-backend/src/features/share/share.controller.ts#L103-L116)) — is the same view projection applied to the aggregation query?
3. If not → the projection is enforced per-endpoint, not centrally (the leak).
Useful probes: diff the WHERE/SELECT of records vs aggregation for a share.
Likely root cause: projection duplicated per endpoint; one path forgot it.
Regression test: a share e2e asserting hidden-column values never appear in any share response (records, aggregations, group counts).
Senior lesson: security controls enforced *per endpoint* rot as endpoints multiply — this is why risk R7 exists. Fix = centralize the clamp.

---

## Scenario 4: "Adding a field to a big table times out"
Reproduction: add a column to a table with millions of rows under load.
First question: is it the **DDL** (ALTER TABLE) or the **metadata**/broadcast?
Narrowing path:
1. Time the `ALTER TABLE` alone ([db-provider/create-database-column-query](../../../apps/nestjs-backend/src/db-provider)).
2. Check lock waits (`pg_locks`, blocked queries).
3. If the ALTER rewrites the table (certain type changes) → that's the cost; a plain nullable add should be fast.
Useful probes: `EXPLAIN`, `pg_stat_activity`, the `statement_cache_size=1` note ([Makefile L47](../../../Makefile#L47)).
Likely root cause: table-rewriting DDL, or lock contention with concurrent writes.
Regression/verification: the benchmark workflow ([v2-benchmark-tests.yml](../../../.github/workflows/v2-benchmark-tests.yml)).
Senior lesson: runtime DDL is a scaling boundary; measure the ALTER before blaming the app.

---

## Scenario 5: "A background job runs but its DB write isn't atomic with the request"
Reproduction: a timer/queue handler mutates data; occasionally the change isn't inside the expected transaction.
First question: is the work running **inside** the CLS-scoped tx or after it escaped?
Narrowing path:
1. Check whether the effect is scheduled via `setTimeout`/queue *after* `$tx` returns (context lost — [prisma.service.ts L118-146](../../../packages/db-main-prisma/src/prisma.service.ts#L109-L149)).
2. Confirm `txClient()` returns the base client (no ambient tx) in that path.
3. If so → the write is its own transaction; partial failures aren't rolled back with the request.
Useful probes: log `cls.get('tx.id')` at the effect site; is it defined?
Likely root cause: effect scheduled outside the async chain that holds the tx.
Fix: move the effect into the tx (if it must be atomic) or into the outbox (if it's a durable follow-up).
Senior lesson: ambient transactions are convenient until work leaves the async chain — then atomicity silently disappears (risk R5).

---

## Drill

Take Scenario 1 or 3. Write the exact SQL/probe you'd run at each narrowing step, predict the two most likely outcomes, and state which fix each points to. Then find the closest existing test. Self-grade — Basic: you reproduce + narrow to a layer. Solid: cheap probe before any code change. Strong: root-cause fix + a regression test name, and you resisted the urge to fix the symptom.

## Interview angle

Debugging rounds want narration: "First I'd reproduce, then I'd ask whether it's the write or the broadcast, because that halves the search space…" Rehearse Scenario 2 aloud. See [08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md) for timed versions.
