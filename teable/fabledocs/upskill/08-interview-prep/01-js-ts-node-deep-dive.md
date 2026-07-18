# JS/TS/Node Deep-Dive Q-Cards

Fifteen cards. Say each answer aloud in ~90 seconds. "Mid adds" and "Senior includes" are cumulative.

---

## Q1: Explain the event loop and what blocks it.
Round: JS/TS deep-dive. Testing: do you understand single-threaded async.
Repo anchor: [share-db.service.ts](../../../apps/nestjs-backend/src/share-db/share-db.service.ts) + [bootstrap.ts](../../../apps/nestjs-backend/src/bootstrap.ts) — REST and websockets share one JS thread.
Junior: "Node is single-threaded; the loop runs callbacks; blocking code freezes it."
Mid adds: microtasks (promises) drain before the next macrotask; a CPU-heavy task blocks *all* requests. Concrete: a synchronous recalculation over 1M rows would stall every open websocket in Teable.
Senior includes: that's *why* Teable exports heavy recalculation to a worker/outbox and uses `setImmediate` to avoid blocking a constructor ([ComputedUpdatePollingService L114-116](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L107-L117)); the fix for CPU work is offload, not more async.
Follow-ups: microtask vs macrotask ordering; where would you put a CPU-bound task (worker thread/process/queue)?
Drill: trace the output order of a mixed `setTimeout`/`Promise.resolve().then`/sync snippet.

---

## Q2: `Promise.all` vs sequential `await` — when each?
Testing: concurrency judgment.
Repo anchor: parallel cache clears [share-db.service.ts L96-100](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L96-L100) vs serial write steps [record-update.service.ts L96-145](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L96-L145).
Junior: "`Promise.all` runs them at once; faster."
Mid adds: only parallelize *independent* work; dependent or transaction-sharing steps must be serial or you corrupt ordering. Teable parallelizes independent cache deletes but serializes the typecast→compute→persist chain.
Senior includes: `Promise.all` rejects on first failure (use `allSettled` if you need all results); parallel DB writes in one tx can deadlock; unbounded `Promise.all` over thousands of items exhausts connections — batch it.
Follow-ups: `allSettled` vs `all`; how to bound concurrency.
Drill: given five awaits, label each parallelizable or not and justify.

---

## Q3: What is a closure and where do they bite?
Testing: fundamentals + practical bugs.
Repo anchor: conceptual; the stale-closure trap in effects ([02/02](../02-stack-and-language-mastery/02-framework-mental-models.md)).
Junior: "A function remembering its outer scope."
Mid adds: React `useEffect` capturing a stale `count`; fix with functional updates or correct deps. Event handlers registered once capture the first render's values.
Senior includes: closures over loop variables (`var` vs `let`); memory retention (a closure keeps its scope alive — a leak vector); why the SDK centralizes subscription lifecycle in context to avoid per-component stale captures.
Follow-ups: `var` vs `let` in a loop; how closures cause leaks.
Drill: write the classic `for`-loop-with-`setTimeout` bug and two fixes.

---

## Q4: `unknown` vs `any` vs `never`.
Testing: TS safety discipline.
Repo anchor: [`hasClientStream(agent: unknown)`](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L25-L41).
Junior: "`any` disables checking; `unknown` is safer."
Mid adds: `unknown` forces you to narrow before use; `any` silently propagates. Teable takes ShareDB's untyped agent as `unknown` and narrows with `typeof`/`in` guards instead of casting.
Senior includes: `never` for exhaustiveness (a `default` that assigns to `never` catches unhandled union cases at compile time); `any` is a hole that infects callers via inference.
Follow-ups: how do you exhaustively handle a discriminated union? show a type guard.
Drill: convert an `any` cast into a narrowing guard.

---

## Q5: Discriminated unions and narrowing.
Testing: modeling heterogeneous data.
Repo anchor: field types ([packages/core](../../../packages/core/src) field cores, [field-dto](../../../apps/nestjs-backend/src/features/field/model/field-dto)).
Junior: "A union with a common `type` field."
Mid adds: narrowing on `type` unlocks the correct per-variant shape without casts; Teable's field system is one big discriminated union (number/link/formula/…), each with its own options.
Senior includes: the boundary problem — storing options as a JSON string ([Field.options L196](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L192-L229)) erases the union at the DB edge, so every read must re-validate; the type is only as strong as its parse site.
Follow-ups: how would you make the JSON column type-safe again?
Drill: write a `describe(field)` that narrows on `type`.

---

## Q6: How do you keep client and server types in sync?
Testing: contract design.
Repo anchor: [packages/openapi](../../../packages/openapi/src), `z.infer`, [generate-openapi-types.mjs](../../../scripts/generate-openapi-types.mjs).
Junior: "Share an interface / types package."
Mid adds: shared *interfaces* still drift from runtime; Teable defines Zod schemas once and derives both the validator and the static type via `z.infer`, so runtime and compile-time can't disagree.
Senior includes: contrast with spec-first codegen (OpenAPI → types): schema-first keeps code as source of truth but needs a generation step for external consumers; either way, one source, no hand-written duplicate types.
Follow-ups: additive vs breaking schema change; versioning.
Drill: describe the artifacts derived from one Zod schema.

---

## Q7: async/await error handling at scale.
Testing: robustness.
Repo anchor: central [zod.validation.pipe.ts](../../../apps/nestjs-backend/src/zod.validation.pipe.ts) + typed [custom.exception.ts](../../../apps/nestjs-backend/src/custom.exception.ts); errors-as-data in the outbox.
Junior: "try/catch around awaits."
Mid adds: centralize error→HTTP mapping instead of per-controller try/catch; carry error codes + i18n keys, not raw messages ([permission.service.ts L80-99](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L80-L100)).
Senior includes: for async jobs, record failures as *data* (`attempts`, `last_error`, dead-letter) so they're queryable and replayable, not lost in logs.
Follow-ups: where should errors be caught vs propagated? how do you avoid swallowing?
Drill: redesign a swallowed-error catch into recorded failure state.

---

## Q8: What is `AsyncLocalStorage` / request context?
Testing: advanced Node.
Repo anchor: `ClsService<IClsStore>` everywhere ([permission.service.ts L71](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L70-L73)).
Junior: (often blank) "global request variables?"
Mid adds: it's per-request async-scoped storage that survives `await`; Teable carries user id, tx client, and canary flags through it instead of parameter-drilling.
Senior includes: tradeoffs — implicit dependencies hurt testability (needs `runWithTestUser`), context is lost across non-instrumented async (timers/queues → work escapes the tx). Powerful but not free.
Follow-ups: how does it survive `await` but not a bare `setTimeout`? testing implications.
Drill: explain why a queue handler doesn't see the request's CLS.

---

## Q9: Module systems and monorepo boundaries.
Testing: build/architecture.
Repo anchor: [package.json workspaces](../../../package.json); isomorphic [packages/core](../../../packages/core/src).
Junior: "ESM vs CommonJS; import/export."
Mid adds: workspace protocol resolves internal deps locally; the dependency graph *is* the allowed-import graph; isomorphic packages can't import Node-only APIs.
Senior includes: `build-changed` with `...[origin/main]` to limit CI fan-out; how a stray Node import in `core` breaks the browser build; publish rewriting `workspace:^`.
Follow-ups: how do you prevent illegal cross-package imports?
Drill: name three things `packages/core` must not import and why.

---

## Q10: Optimistic vs pessimistic concurrency in JS/Node services.
Testing: concurrency + DB.
Repo anchor: `__version` per record ([batch.service.ts L104-140](../../../apps/nestjs-backend/src/features/calculation/batch.service.ts#L104-L140)), unique op chain ([Ops L361-374](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L361-L374)).
Junior: "Locks stop concurrent writes."
Mid adds: optimistic = read version, write if unchanged, retry on conflict — no long locks during user think-time; Teable versions records and rejects duplicate `(collection, docId, version)`.
Senior includes: bounded retries (`maxSubmitRetries: 3`); high-contention rows thrash; pessimistic locks (`SELECT FOR UPDATE`) suit queue claiming (SKIP LOCKED in the outbox), optimistic suits user edits.
Follow-ups: when would you pick pessimistic?
Drill: describe the race two users hit editing one cell and how it resolves.

---

## Q11: How does TS inference help/hurt?
Testing: type-system depth.
Repo anchor: `z.infer` derived types in [openapi](../../../packages/openapi/src); `ClsService<IClsStore>` generic.
Junior: "TS guesses types so I type less."
Mid adds: inference from a Zod schema gives you the type for free and keeps it correct; over-wide inference (`any` leaking) silently disables safety downstream.
Senior includes: `satisfies` to validate without widening; generic constraints on ports ([CommandBus.ts](../../../packages/v2/core/src/ports/CommandBus.ts)); compile-time type tests (`*.typecheck.ts` files).
Follow-ups: `as const`, `satisfies`, when to annotate explicitly.
Drill: show where explicit annotation beats inference (public API returns).

---

## Q12: Event emitters vs queues vs direct calls.
Testing: decoupling.
Repo anchor: in-process events ([event-emitter](../../../apps/nestjs-backend/src/event-emitter), `emitAsync(Events.OPERATION_RECORDS_UPDATE)` [record-update.service.ts L161](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L161-L170)) vs BullMQ vs the outbox.
Junior: "Events let parts talk without direct calls."
Mid adds: in-process emitters decouple within a process (undo-capture from the write) but are lost on crash; queues/outbox add durability across processes.
Senior includes: choose by durability need — ephemeral decoupling → emitter; must-happen cross-process → outbox/queue; the failure mode of each.
Follow-ups: what does an in-process event *not* give you?
Drill: classify three effects into emitter/queue/outbox.

---

## Q13: Node streams / backpressure (large exports).
Testing: memory-aware IO.
Repo anchor: [features/export](../../../apps/nestjs-backend/src/features/export); 50mb body cap ([bootstrap.ts L31](../../../apps/nestjs-backend/src/bootstrap.ts#L31)).
Junior: "Read the data and send it."
Mid adds: buffering a huge export in memory OOMs; stream row-by-row so memory stays flat; backpressure pauses the source when the sink is slow.
Senior includes: pagination/cursor at the DB layer to avoid loading everything; the body cap as an input guardrail; where Teable would need streaming for million-row exports.
Follow-ups: how does backpressure actually work in a pipe?
Drill: sketch a streamed CSV export honoring the view clamp.

---

## Q14: Immutability and structural sharing in state.
Testing: React/Redux-adjacent correctness.
Repo anchor: zustand + react-query in the SDK ([sdk package.json L86, L148](../../../packages/sdk/package.json#L86)); [use-deep-compare-memoize.ts](../../../packages/sdk/src/hooks/use-deep-compare-memoize.ts).
Junior: "Don't mutate state."
Mid adds: React/zustand compare by reference; mutating in place skips re-renders or causes stale reads; new references on change. The SDK has a deep-compare memo hook precisely because reference equality misfired on structured deps.
Senior includes: cost of deep compares vs correct memoization; when referential stability matters (dependency arrays, memo).
Follow-ups: why does `[obj]` as a dep re-run every render?
Drill: explain what `use-deep-compare-memoize` fixes.

---

## Q15: What does TypeScript *not* protect you from?
Testing: maturity.
Repo anchor: JSON-string columns ([Field.options L196](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L192-L229)); untrusted input in [typecast.validate.ts](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts).
Junior: "It checks my types."
Mid adds: types are erased at runtime — any data entering the process (HTTP body, DB JSON, env, webhook) can violate the type; you need runtime validation at every boundary.
Senior includes: `z.infer` makes the runtime check the source of the type so they can't drift; the danger spots in this repo are exactly the JSON-string parse sites where validation is optional.
Follow-ups: where are the boundaries in a fullstack app?
Drill: list four runtime boundaries and the validation each needs.

---

## Rehearsal

Shuffle these, draw five, answer aloud timed. Record yourself. Grade against "did I give an example + tradeoff + failure mode, or just a definition?" The [two-week plan](07-two-week-cram-plan.md) schedules this.
