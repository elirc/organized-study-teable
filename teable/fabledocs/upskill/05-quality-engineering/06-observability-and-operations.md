# Observability and Operations

"How would I know this broke?" asked of every major flow. If you can't answer it, the flow isn't production-ready — and interviewers increasingly ask it.

## What exists

| Concern | Mechanism | Anchor |
| --- | --- | --- |
| Logging | Nest Logger, buffered at boot, pluggable (console/pino adapters in v2) | [logger](../../../apps/nestjs-backend/src/logger), [bootstrap.ts L50-52](../../../apps/nestjs-backend/src/bootstrap.ts#L50-L52) |
| Tracing | OpenTelemetry; route + method spans; trace response headers | [tracing](../../../apps/nestjs-backend/src/tracing), [instrument.ts](../../../apps/nestjs-backend/src/instrument.ts) |
| Metrics | realtime metrics service (optional) | [share-db/metrics](../../../apps/nestjs-backend/src/share-db/metrics), `@Optional()` injection [share-db.service.ts L56](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L56) |
| Error tracking | Sentry wired via module + `instrument.ts` | [app.module.ts](../../../apps/nestjs-backend/src/app.module.ts) (SentryModule), [base-export-sentry.e2e-spec.ts](../../../apps/nestjs-backend/test/base-export-sentry.e2e-spec.ts) |
| Health | health endpoints | [features/health](../../../apps/nestjs-backend/src/features/health) |
| Timing | `@Timing()` decorator | [utils/timing.ts](../../../apps/nestjs-backend/src/utils/timing.ts), used at [share-db.service.ts L108](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L108) |
| **Async job observability** | outbox/dead-letter tables *are* the dashboard | [schema L231-330](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L330) |
| Graceful shutdown | `enableShutdownHooks()` | [bootstrap.ts L54](../../../apps/nestjs-backend/src/bootstrap.ts#L54) |

## The standout: observability-as-data in the outbox

Most systems make you grep logs to answer "did the recalculation run?" Teable makes it a **query**: `status`, `attempts`, `last_error`, `run_id`, `run_total_steps`, `run_completed_steps_before`, and the dead-letter's `trace_data` ([schema L246-305](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L246-L305)). This is the single most operationally mature idea in the repo. Lesson: *design failure to be queryable.* Errors as rows beat errors as log lines because you can aggregate, alert, and replay them.

## "How would I know it broke?" per flow

| Flow | Signal that it broke | Where to look |
| --- | --- | --- |
| Record update | 5xx rate, error tracker, failed op inserts | Sentry, route spans |
| Realtime sync | clients diverge from DB; presence drops | metrics service, pub/sub health, R2 |
| Computed recalculation | outbox rows stuck `pending`/high `attempts`; dead-letter growth | `SELECT ... FROM computed_update_outbox` |
| Attachment upload | orphaned blobs (uploaded, never notified); signature errors | storage logs, notify failures |
| Share access | spike in share-auth failures; leak = silent (needs a test, not a metric) | auth logs; R7 test |
| Field DDL | long-running ALTER, lock waits | `pg_stat_activity`, benchmark |

Note the honest gap: a *security leak* (R7) produces no error signal — it succeeds. That class of bug is caught by tests and audits, not observability. Saying that distinction out loud is a senior signal.

## Operations levers

- **Pause scopes** ([ComputedUpdatePauseScope L316-330](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L316-L330)) — pause recalculation for a base/table during an incident without a deploy. A built-in kill switch is rare and worth admiring.
- **Dead-letter replay** — inspect `trace_data`, fix, re-enqueue. Design this runbook (drill in [03/04](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md)).
- **Canary rollback** — flip a space off v2 instantly ([canary](../../../apps/nestjs-backend/src/features/canary)).
- **Graceful shutdown** drains in-flight work before exit ([bootstrap.ts L54](../../../apps/nestjs-backend/src/bootstrap.ts#L54)).

## Drill

For the computed-recalculation flow, write the three alerts you'd configure (with thresholds) and the one dashboard query that would tell you it's healthy. Then design the dead-letter replay runbook in five steps. Self-grade — Basic: one sensible alert. Solid: three alerts + a health query against real columns. Strong: a replay runbook that uses `trace_data` and explains how to avoid re-poisoning.

## Interview angle

- "How do you know a background job is healthy?" → queryable outbox state; alerts on stuck/dead-lettered rows. ([08/04](../08-interview-prep/04-system-design-from-this-repo.md))
- "Design for operability" → failure-as-data, pause scopes, canary rollback, graceful shutdown.
- "What can observability *not* catch?" → successful-but-wrong bugs like data leaks — the honest, senior answer.
