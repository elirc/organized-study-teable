# Testing Strategy

## The layers in this repo

| Layer | Tool | Where | What it proves |
| --- | --- | --- | --- |
| Unit | Vitest, colocated `*.spec.ts` | e.g. [permission.service.spec.ts](../../../apps/nestjs-backend/src/features/auth/permission.service.spec.ts), [batch.service.spec.ts](../../../apps/nestjs-backend/src/features/calculation/batch.service.spec.ts) | pure logic, coercion, guards in isolation |
| Contract | Vitest | [record.schema.spec.ts](../../../packages/openapi/src/record/record.schema.spec.ts) | schemas accept/reject the right shapes |
| Integration/e2e | Vitest e2e config, real Postgres | [apps/nestjs-backend/test](../../../apps/nestjs-backend/test) (100+ `*.e2e-spec.ts`) | real HTTP + DB + recalculation + realtime |
| v2 core | Vitest | [packages/v2/*/src/**.spec.ts](../../../packages/v2) | domain + adapters, incl. crash recovery |
| Benchmark | custom | [v2-benchmark-tests.yml](../../../.github/workflows/v2-benchmark-tests.yml), [packages/v2/benchmark-node](../../../packages/v2/benchmark-node) | performance regressions |

The e2e suite is the product's behavioral spec. When unsure how a feature *should* behave, its e2e file is more authoritative than any prose — including this curriculum.

## What belongs at each layer

- **Unit**: coercion rules ([typecast.validate.ts](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts)), permission math (`getMaxLevelRole`), op building — anything pure and branch-heavy. Fast, no DB.
- **e2e**: anything crossing a boundary — authz enforcement, transactions, computed-field fan-out, realtime broadcast, share access. These need the real DB because the invariants live in SQL constraints and the interplay of services.
- **Don't test**: framework internals (Nest DI), generated code (Prisma client, generated schemas), third-party libraries (ShareDB's OT), or exact SQL strings (brittle — test behavior).

## The real test infrastructure (use it, don't reinvent)

- `initApp()` boots a real Nest app for e2e ([test/utils/init-app.ts L81](../../../apps/nestjs-backend/test/utils/init-app.ts#L81)); the DB is seeded first by the `pre-test-e2e` script ([apps/nestjs-backend/package.json L44](../../../apps/nestjs-backend/package.json#L40-L47)).
- API helpers: `createTable`, `createRecords`, `updateRecordByApi`, `createField`, `convertField`, `getRecords`, `runWithTestUser` ([init-app.ts](../../../apps/nestjs-backend/test/utils/init-app.ts)) — call the real endpoints, so your test exercises validation + authz for free.
- `globalThis.testConfig` supplies `baseId`, `userId`, etc. ([record.e2e-spec.ts L33-L34](../../../apps/nestjs-backend/test/record.e2e-spec.ts#L33-L34)).
- Mocks/builders: [field-mock.ts](../../../apps/nestjs-backend/test/utils/field-mock.ts), [record-mock.ts](../../../apps/nestjs-backend/test/utils/record-mock.ts), [data.generator.ts](../../../apps/nestjs-backend/test/utils/data.generator.ts).

## Flake prevention — the async signal problem

Computed fields recalculate asynchronously (outbox), so "assert right after write" flakes. The repo solves this the right way — **await a signal, never sleep**:

- `waitFor(predicate, timeoutMs, intervalMs)` polls a condition ([test/utils/wait.ts](../../../apps/nestjs-backend/test/utils/wait.ts)).
- `createEventPromise` / `createAwaitWithEvent` resolve when a specific domain event fires ([test/utils/event-promise.ts](../../../apps/nestjs-backend/test/utils/event-promise.ts)) — e.g. wrap an action and await `Events.OPERATION_RECORDS_UPDATE`.

That's the antidote to Kata 5 in [04/04](../04-code-reading-gym/04-review-katas.md). If you ever want a `sleep` in a test, you actually want one of these.

Other flake sources and their fixes:
- **Time**: don't assert on `now()`; inject or tolerate ranges.
- **Ordering**: don't assume record order without an explicit sort/view.
- **Isolation**: e2e tests create their own tables/spaces; don't depend on another test's data. CI shards run in parallel (`VITEST_SHARD`) — tests must not share mutable global rows.
- **Realtime**: subscribe *before* the action, or you race the broadcast.

## Coverage as a map, not a number

CI merges unit + e2e coverage ([apps/nestjs-backend/package.json `merge-cover`](../../../apps/nestjs-backend/package.json)) and reports to Coveralls ([integration-tests.yml](../../../.github/workflows/integration-tests.yml)). Use coverage to find *untested branches in risky code* (permission edge cases, error paths), not to chase a percentage. An untested `catch` in the outbox worker matters more than an untested getter.

## Drill

1. Open [record.e2e-spec.ts](../../../apps/nestjs-backend/test/record.e2e-spec.ts). List which helpers it uses and what each abstracts. Then find a test that awaits a signal rather than sleeping.
2. Classify five behaviors (typecast of "abc" to number; viewer can't update; computed field updates after link change; schema rejects extra field; broadcast on commit) into the correct test layer.
3. Find one `catch` block in the backend with no test and write the test name you'd add.

Self-grade — Basic: layers named. Solid: correct classification + you found a signal-await test. Strong: you can explain why e2e (not unit) is the right layer for authz here, and identified a real untested error path.

## Interview angle

- "Testing pyramid / trophy?" → describe this split; argue why an app whose invariants live in SQL leans heavier on integration than the classic pyramid suggests. ([08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md))
- "How do you test async side effects without flake?" → await events/conditions; show `createAwaitWithEvent`.
- "What do you *not* test?" → generated code, framework internals, exact SQL.
