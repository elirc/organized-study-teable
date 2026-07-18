# Behavioral STAR Stories

Ten worksheets. STAR = Situation, Task, Action, Result. Source them from the tickets/projects in [06-contribution-practice](../06-contribution-practice/README.md) or from studying this repo. Even practice work counts — "I studied a production codebase and…" is a legitimate, strong story when told concretely.

Rule: every story ends with **impact** and stays under 2 minutes. Fill each in your own words; the scaffolding is here.

---

## Story 1 — Learning a complex codebase fast
Prompts: "walk me through a time you ramped on unfamiliar code."
Source: this curriculum's cartography work.
S: joined/studied Teable, a 20+ package monorepo mid-migration. T: understand the write path well enough to change it safely. A: found entry points, traced one write end to end (contract→authz→tx→recalc→broadcast), read the e2e tests as the spec, mapped the v1/v2 canary split. R: could explain the hot path and identify where a change would be safe vs risky.
Senior-signal: you read *tests* as truth and identified the migration pattern unprompted.
Resume bullet: "Reverse-engineered a large realtime monorepo to a documented system map and key-flow traces."

---

## Story 2 — Fixing a subtle correctness bug
Prompts: "a hard bug you found."
Source: soft-delete leak (ticket T3) or cache-invalidation (T18).
S: a query returned soft-deleted rows / stale URLs. T: fix without breaking the trash/rename flow. A: reproduced, narrowed to the missing filter/invalidation, fixed root cause, added a regression test. R: leak closed, test prevents recurrence.
Senior-signal: root cause + regression test, not a symptom patch.
Bullet: "Diagnosed and regression-tested a soft-delete data leak."

---

## Story 3 — A technical tradeoff you weighed
Prompts: "a decision with competing options."
Source: effect placement (outbox vs post-commit).
S: an effect needed to happen reliably. T: choose placement. A: compared in-tx (atomic but blocks external calls), post-commit (simple, at-most-once), outbox (durable, more code); chose based on whether loss was acceptable. R: durable effects survive crashes; ephemeral ones stay cheap.
Senior-signal: you chose *per effect*, not one rule for all.
Bullet: "Selected effect-delivery strategies by durability requirement, not habit."

---

## Story 4 — Improving reliability of an async system
Prompts: "made something more robust."
Source: senior project P3 (webhooks) or studying the outbox.
S: fire-and-forget delivery loses work on crash. T: make it durable. A: transactional outbox, retries+backoff, dead-letter, SKIP LOCKED workers, idempotent consumer. R: at-least-once delivery with operator visibility.
Senior-signal: dead-letter + idempotency + operability, the parts beginners omit.
Bullet: "Designed at-least-once delivery with retries, dead-lettering, and idempotency."

---

## Story 5 — A security issue you caught/prevented
Prompts: "a time you improved security."
Source: IDOR audit (T4/security checklist) or R7 share leak (P6).
S: authorization relied on every route carrying the right guard / share projection applied everywhere. T: verify and close gaps. A: audited routes for `@Permissions` + correct resource target; for R7, centralized the view clamp and tested every share response path. R: gap closed with a negative test.
Senior-signal: you tested the *absence* of a leak, and centralized the control.
Bullet: "Audited and hardened object-level authorization; added negative tests."

---

## Story 6 — Disagreeing with a teammate/senior
Prompts: "a disagreement and how you handled it."
Source: [07/03](../07-career-and-collaboration/03-maintainer-communication.md) requirement-reframe.
S: a reviewer wanted the simpler post-commit approach; I worried about crash durability. T: reach the right call without friction. A: agreed on the goal, reframed to "is crash durability a requirement?", brought the outbox precedent as evidence. R: we decided the requirement explicitly, then the design followed.
Senior-signal: reframing "you're wrong" into "let's define the requirement."
Bullet: "Resolved a design disagreement by surfacing the unstated requirement."

---

## Story 7 — Handling ambiguity
Prompts: "a time requirements were unclear."
Source: any mid-level ticket with a design note.
S: a feature ("archive records") had an unstated data-model question (soft delete vs new state). T: proceed without guessing. A: wrote a one-page design note with options + tradeoffs, chose reuse of the trash subsystem, flagged the open question. R: aligned before coding; no rework.
Senior-signal: design-note-before-code habit.
Bullet: "De-risked an ambiguous feature with a written design note and explicit options."

---

## Story 8 — A mistake you made
Prompts: "tell me about a failure."
Source: an honest practice mistake (e.g., a test that passed but couldn't fail).
S: wrote a test that always passed / used a sleep. T: make it trustworthy. A: realized it didn't fail when I injected the bug; rewrote to await a real signal ([event-promise.ts](../../../apps/nestjs-backend/test/utils/event-promise.ts)). R: a test that actually protects the behavior.
Senior-signal: you verify tests can fail; you own the miss.
Bullet: "Caught and fixed a non-failing test by verifying it against an injected bug."

---

## Story 9 — Performance improvement
Prompts: "made something faster."
Source: N+1 kata (K7).
S: a read path issued one query per related record. T: reduce latency. A: measured query count, batched into one `in` query (DataLoader), added a count-doesn't-scale test. R: constant queries instead of linear; latency dropped under load.
Senior-signal: measured before/after; test locks the win.
Bullet: "Eliminated an N+1, cutting query count from O(n) to O(1) with a guard test."

---

## Story 10 — Teaching/documenting for others
Prompts: "a time you helped the team."
Source: documenting the canary migration (T17) or this curriculum.
S: the v1/v2 routing was tribal knowledge. T: make it learnable. A: read the guard + architecture doc, wrote a clear explanation with anchors. R: faster onboarding; fewer "which path runs?" questions.
Senior-signal: you turned undocumented complexity into shared knowledge.
Bullet: "Documented a live strangler-fig migration, reducing onboarding friction."

---

## Rehearsal checklist (per story)

- Under 2 minutes? Concrete (names, files, numbers)? Ends with impact?
- Is *your* action clear (I, not we)?
- One senior-signal detail (a tradeoff weighed, a risk reduced, a person helped)?

Practice three out loud per session. Map each to multiple prompts — Story 6 answers conflict *and* communication; Story 3 answers tradeoff *and* decision-making. A tight portfolio of ~8 stories, each reusable across prompts, beats 20 shallow ones.
