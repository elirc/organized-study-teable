# Refactor and Design Katas

Nine senior katas. Each targets a specific judgment skill. No "make it prettier" — every kata has a correctness or safety rationale and self-grading criteria.

---

## K1 — Fix a boundary leak (physical columns in the API)
Task: find any place raw `__`-prefixed columns escape into a response or the SDK. Design the fix (map at the repository/service edge) without breaking the contract.
Rationale: DB schema ≠ API schema ([04/03 #1](../04-code-reading-gym/03-fake-code-contrasts.md)).
Self-grade — Solid: identify the leak + mapping fix. Strong: additive contract change (new typed field) with a test, no breaking rename.

---

## K2 — Introduce an outbox where a post-commit hook is wrong
Task: pick an effect that *should* be durable but currently uses fire-and-forget (or would, if you added it naively — e.g. a hypothetical audit-log write). Convert it to the outbox pattern.
Rationale: effect placement ([03/04](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md)).
Self-grade — Strong: you enqueue in-tx, drain with SKIP LOCKED, handle retries + dead-letter, and justify why this effect (not the broadcast) needs durability.

---

## K3 — Split an overgrown service
Task: [record.service.ts](../../../apps/nestjs-backend/src/features/record/record.service.ts) is large (1000+ lines). Propose a split along a real seam (query vs modify vs order vs collaborators) with clear ownership, no circular deps.
Rationale: single-responsibility, testability.
Self-grade — Solid: a seam that reduces coupling. Strong: migration that keeps tests green at each step, with no new circular module import.

---

## K4 — Remove duplication across v1/v2 without coupling them
Task: find logic duplicated between a v1 service and its v2 counterpart; extract a shared, framework-free helper *without* violating the v2 layering law ([ARCHITECTURE.md](../../../packages/v2/core/src/ARCHITECTURE.md)).
Rationale: DRY vs the migration's deliberate separation.
Self-grade — Strong: you recognize when duplication is *correct* (two paths intentionally decoupled during migration) and only extract truly-shared pure logic.

---

## K5 — Improve type safety of a JSON-string column
Task: pick `Field.options` for one field type; build a validated typed accessor (parse once, Zod-validate, return typed) and route two readers through it.
Rationale: risk R1; [02/03](../02-stack-and-language-mastery/03-type-system-and-contracts.md).
Self-grade — Solid: typed accessor + one reader. Strong: property test with malformed JSON + a lint rule sketch banning raw parse.

---

## K6 — Design a zero-downtime migration
Task: design (don't necessarily build) renaming a system column on physical tables, or adding a NOT NULL column to a large meta table. Produce the expand→backfill→enforce→contract plan.
Rationale: [03/02](../03-architecture-and-patterns/02-data-model-and-persistence.md); precedent in the outbox migrations.
Self-grade — Strong: reversible at each step; you addressed *who migrates physical tables* (not just Prisma models) and how you'd verify on both Postgres and SQLite.

---

## K7 — Reduce an N+1
Task: find (or construct) a loop-of-queries in a read path; batch it via the DataLoader pattern already present. Measure query count before/after.
Rationale: [05/04](../05-quality-engineering/04-performance-thinking.md).
Self-grade — Solid: batched query. Strong: a test asserting query count doesn't scale with row count.

---

## K8 — Write an RFC for a contested change
Task: pick risk R2 (multi-instance realtime) or R7 (share leak). Write a full RFC: problem, evidence anchors, options with tradeoffs, recommendation, migration, test plan, rollback, blast radius, open questions.
Rationale: senior communication ([07/02](../07-career-and-collaboration/02-writing-prs-and-rfcs.md)).
Self-grade — Strong: a reviewer could approve or reject on your RFC alone; you steel-manned the "do nothing" option.

---

## K9 — Review a flawed PR (design-level)
Task: take Kata 3, 6, 7, or 10 from [04/04-review-katas.md](../04-code-reading-gym/04-review-katas.md) and write the *architectural* review — not just line comments, but "this design commits us to X; here's the cheaper shape."
Rationale: reviewing for design, not just correctness.
Self-grade — Strong: you identified the design-level issue (not only the bug), proposed an alternative, and kept the tone collaborative.

---

## Meta

These are what senior engineers do that mid-levels don't yet: choose *which* refactor is worth the risk, and say no to the ones that aren't. For each kata, before touching code, write one sentence: "This is worth doing because ___, and its blast radius is small because ___." If you can't complete that sentence honestly, it's a drive-by — don't do it. That sentence is also exactly what a strong PR description opens with ([07/02](../07-career-and-collaboration/02-writing-prs-and-rfcs.md)).
