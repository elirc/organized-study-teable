# Senior Build Projects

Six projects (2 days–4 weeks) with the full senior treatment: problem, value, design checklist, architecture decisions, likely files, migration plan, test plan, security plan, performance plan, rollout/rollback, open questions, stretch. Realistic — a maintainer might accept these.

---

## P1 — Harden the JSON-string column boundary (1–2 weeks)
Problem: `Field.options`, `View.filter/sort/group` are stored as JSON strings ([schema L196, L338-341](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L332-L345)); every reader re-parses and re-trusts (risk R1).
Value: eliminates a whole class of corruption/validation bugs; makes field/view logic type-safe end to end.
Design checklist: typed repository accessors that parse+validate once at the edge; a lint rule banning raw `JSON.parse` of these columns elsewhere; incremental adoption.
Architecture decisions: validate with the existing Zod option schemas (reuse [packages/core](../../../packages/core/src) field cores); where to place the accessor (repository vs a mapper).
Likely files: field/view services, [db-provider](../../../apps/nestjs-backend/src/db-provider), a new accessor module, eslint config in [packages/eslint-config-bases](../../../packages/eslint-config-bases).
Migration: strangler-style — add accessor, route new code, migrate readers feature by feature, then enable the lint rule. No data migration needed (format unchanged).
Test plan: property tests feeding malformed JSON; parity tests old-vs-new readers.
Security: closes silent-trust of stored config. Performance: parse-once caches beat scattered re-parses.
Rollout/rollback: purely internal; revert per-reader. Open questions: cache invalidation on option change. Stretch: move to a validated JSON column type where the DB supports it.
Interview story potential: "Led an incremental hardening of an untyped persistence boundary across a codebase."

---

## P2 — Make multi-instance realtime safe by construction (3–5 days)
Problem: memory pub/sub across replicas silently partitions realtime (risk R2, [share-db.service.ts L65-74](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L65-L74)).
Value: prevents a subtle "my teammate's edits don't show up" production incident.
Design checklist: fail-fast at boot if replicas > 1 and provider != redis; a health-check field; a two-instance e2e proving cross-instance delivery.
Likely files: bootstrap/config, health service, a new e2e harness.
Migration: none (guard + test). Test plan: two app instances, submit on A, assert receipt on B; boot assertion unit test.
Security: none. Performance: negligible. Rollout: warn-then-enforce. Rollback: downgrade assertion to warning. Open questions: how is replica count known at boot (env/orchestrator)?
Interview story: "Turned an implicit deployment requirement into an enforced startup invariant."

---

## P3 — Durable webhooks subsystem (2–4 weeks)
Problem: no general outbound webhook delivery; users want change notifications.
Value: a headline integration feature.
Design checklist: outbox-backed queue (model on [ComputedUpdateOutbox](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L266)); retries + dead-letter; SSRF protection; HMAC signing; per-subscription secrets; idempotency keys for consumers; pause scope for incident control.
Architecture: reuse the SKIP-LOCKED worker pattern ([ComputedUpdatePollingService](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts)); enqueue in the write transaction.
Migration: new tables + worker; expand-only. Test plan: delivery, retry/backoff, dead-letter, SSRF rejection, signature verification, at-least-once idempotency.
Security: SSRF allow-list/block-private-IPs; signed payloads; secret storage. Performance: batch delivery; cap concurrency. Rollout: internal beta space → canary → GA. Rollback: pause scope + disable worker.
Open questions: delivery ordering guarantees; replay UX. Stretch: user-facing delivery log from the outbox rows.
Interview story: "Designed and shipped an at-least-once webhook system with SSRF defense and operability built in."

---

## P4 — v2 migration burn-down harness (1–2 weeks)
Problem: dual v1/v2 paths accrue maintenance debt and can drift (risk R3).
Value: makes the strangler migration *finishable* and measurable.
Design checklist: a registry of features with both paths; contract/parity tests asserting v1 and v2 produce identical output for the same input; a "v2 coverage" metric; a checklist to delete v1 paths at 100% canary.
Likely files: [features/canary](../../../apps/nestjs-backend/src/features/canary), bridge services (`*OpenApiV2Service`), a new parity test suite.
Migration: test + metrics only. Test plan: golden-input parity across the top flows (record CRUD, field ops).
Security/perf: parity tests catch regressions. Rollout: informational dashboard. Rollback: n/a. Open questions: acceptable output differences (ordering, timestamps).
Interview story: "Built the tooling that let us safely delete legacy code paths during a migration."

---

## P5 — Size-aware runtime DDL (2–3 weeks)
Problem: field add/convert on huge tables can lock/rewrite columns under load (risk R4).
Value: keeps large workspaces responsive during schema changes.
Design checklist: detect table size; for large tables use lock-minimizing DDL and/or background backfill; surface progress via run-tracking like the outbox; operator visibility.
Likely files: [db-provider/create-database-column-query](../../../apps/nestjs-backend/src/db-provider), field-convert service, benchmark suite.
Migration: behavioral; guard behind size threshold. Test plan: benchmark field-add/convert on a seeded large table ([v2-benchmark-tests.yml](../../../.github/workflows/v2-benchmark-tests.yml)); assert no long exclusive lock on the fast path.
Security: none. Performance: the whole point — measure before/after. Rollout: threshold-gated. Rollback: revert to synchronous DDL. Open questions: partial-failure recovery mid-backfill.
Interview story: "Made schema changes non-blocking on large tables with measured lock reduction."

---

## P6 — Close and prove the share projection boundary (1 week)
Problem: hidden-column values may leak through share aggregation/group/count endpoints (risk R7).
Value: closes a real data-leak class on the public boundary.
Design checklist: centralize the view clamp so *every* share response path applies it; add a test asserting hidden values never appear in any share response.
Likely files: [share.controller.ts](../../../apps/nestjs-backend/src/features/share/share.controller.ts), share service, a comprehensive share-leak e2e.
Migration: refactor to a single projection point. Test plan: for a view hiding column X with distinctive values, assert X never appears in records, aggregations, group counts, copy, or export.
Security: primary goal. Performance: neutral. Rollout: fix + test together. Rollback: revert refactor (but keep the test). Open questions: are there share paths beyond the controller (socket)?
Interview story: "Found, fixed, and regression-tested a multi-endpoint data-leak on our public sharing boundary."

---

## How to run a project

1. Write a one-page RFC first ([07/02](../07-career-and-collaboration/02-writing-prs-and-rfcs.md)). 2. Confirm the risk is real (don't fix a hypothesis — verify against code/tests; log in [09-reference/verification-log.md](../09-reference/verification-log.md)). 3. Build behind a flag. 4. Prove it with the test plan. 5. Roll out via canary; keep rollback one flag away.

Self-grade — Solid: RFC + working slice + tests. Strong: measured before/after (P2/P5), an honest "why a maintainer might reject," and a rollback you actually tested.
