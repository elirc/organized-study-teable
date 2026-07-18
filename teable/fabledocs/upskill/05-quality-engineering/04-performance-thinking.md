# Performance Thinking

Rule zero: **measure first.** Every optimization below starts as a hypothesis until a profile confirms it. Guessing at hotspots is how you spend a week speeding up code no one runs.

## Performance domains in this repo

| Domain | Where it bites | How to find it |
| --- | --- | --- |
| DB query (N+1) | link/lookup loading, record lists | query logging; count queries per request |
| Serial async | write choreography, sequential awaits | trace spans ([tracing](../../../apps/nestjs-backend/src/tracing)) |
| Computed fan-out | one edit → many recalculations | outbox `estimated_complexity`, `run_total_steps` ([schema L246, L251](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L246-L251)) |
| Runtime DDL | field add/convert on big tables | benchmark workflow; `pg_stat_activity` |
| Render | 100k-row grid | React DevTools Profiler; frame timings |
| Bundle | first load | `bundle-analyze`, `check-size` ([apps/nextjs-app/package.json](../../../apps/nextjs-app/package.json)) |
| Memory | large op payloads, big imports | heap snapshots; the `50mb` body cap ([bootstrap.ts L31](../../../apps/nestjs-backend/src/bootstrap.ts#L31)) is a guardrail |

## Likely hotspots, with anchors

1. **Link/lookup N+1** — loading related records naively is one-query-per-record. The repo mitigates with a [DataLoaderService](../../../apps/nestjs-backend/src/features/record/computed) and bulk link planning ([record-update.service.ts L119-145](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L119-L145)). When adding a feature that reads related data, assume N+1 until you've batched.
2. **Computed fan-out** — a single link-field change can cascade to many records across tables. The outbox estimates complexity and tracks steps precisely so operators can see expensive runs; `syncMaxLevel` bounds depth. This is why recalculation is async, not inline.
3. **The write transaction** — everything in [record-update.service.ts L86-147](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L86-L147) holds locks. Adding a slow step here (an external call, an unindexed query) degrades *all* concurrent writes to that table. Keep the tx tight; export heavy work to the outbox.
4. **Grid rendering** — canvas + virtualization ([grid](../../../packages/sdk/src/components/grid), [@tanstack/react-virtual](../../../packages/sdk/package.json#L88)) keep the DOM small. Regressions here come from doing per-cell React work instead of imperative draws.
5. **Bundle size** — enforced by `size-limit` in CI (`check-size`). A heavy import in an isomorphic package ([packages/core](../../../packages/core/src)) inflates the client bundle even if only the server needs it.

## How to find each class of problem

- **N+1**: enable Prisma/knex query logging, hit the endpoint once, count queries. If it scales with row count, you found it. Fix: collect ids, single `in` query, group in memory.
- **Serial async that could be parallel**: look for consecutive independent `await`s. Parallelize only if they don't share a tx or ordering ([02/01](../02-stack-and-language-mastery/01-language-runtime-model.md)).
- **Expensive renders**: React DevTools Profiler; look for components re-rendering on every keystroke. Check dependency arrays and memoization ([use-deep-compare-memoize.ts](../../../packages/sdk/src/hooks/use-deep-compare-memoize.ts) exists precisely because reference-equality deps caused re-renders).
- **Oversized bundle**: `pnpm bundle-analyze`; look for a big dependency pulled into the client accidentally.
- **Missing index**: check the query's WHERE against the model's `@@index`. The outbox's `@@index([status, nextRunAt])` ([schema L261](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L261)) matches its claim query — copy that discipline.
- **Unbounded query**: any list endpoint without pagination/limit. Grep for `findMany` without `take`.

## The measurement tools that exist

- Tracing: [tracing/route-tracing.interceptor.ts](../../../apps/nestjs-backend/src/tracing/route-tracing.interceptor.ts), `@Timing()` decorator (used on [share-db.service.ts L108](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L108)).
- Flamegraphs: `flamegraph-home` scripts (0x + autocannon) in both apps' package.json.
- Benchmarks: [packages/v2/benchmark-node](../../../packages/v2/benchmark-node) + [v2-benchmark-tests.yml](../../../.github/workflows/v2-benchmark-tests.yml) — performance as a CI tier.
- Size budgets: `check-size` (size-limit).

## Drill

Pick the write path. Hypothesize the single most expensive step under a link-heavy table. Then find the trace/timing instrumentation that would confirm or refute you (`@Timing`, tracing spans). Write the one measurement you'd take *before* optimizing. Self-grade — Basic: you named a plausible hotspot. Solid: you tied it to an anchor and a measurement. Strong: you predicted a specific metric value's shape (e.g., "query count grows linearly with link count") and named the fix.

## Interview angle

- "How do you find a performance problem?" → measure-first; the domain table; N+1 detection by query counting. ([08/02](../08-interview-prep/02-frontend-framework-questions.md), [08/03](../08-interview-prep/03-api-and-data-modeling-questions.md))
- "Render a huge list fast?" → virtualization → canvas, with the re-render trap.
- "Keep an API fast under load?" → tight transactions, async fan-out via outbox, indexes matching predicates.
