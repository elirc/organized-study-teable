# Debugging & Code-Review Rounds (timed)

Live rounds grade *process and narration*, not trivia. Set a timer; think aloud the whole time. Each simulation has interviewer follow-ups and a rubric.

---

## Debugging Round 1 (15 min): "Computed field is stale"
Setup: user updates a linked number; a rollup in another table stays old.
Your narration should hit: reproduce → "is it enqueue or drain?" → query the outbox → check attempts/last_error/dead-letter → check the worker is running.
Interviewer follow-ups: "The outbox row is `pending`, `attempts=3` — now what?" (read `last_error`; is it a poison job heading to dead-letter?). "There's no row at all — what does that tell you?" (enqueue failed; was it in the tx? did the write commit?).
Anchors: [05/03 Scenario 1](../05-quality-engineering/03-systematic-debugging.md), [outbox schema](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L266).
Rubric — Strong: you narrowed with one bisection question before proposing any fix, used the outbox as queryable state, and ended with a regression test that awaits the update event.

---

## Debugging Round 2 (15 min): "A user's edit disappeared under concurrency"
Setup: two users edit the same cell; one edit is gone.
Narration: reproduce concurrently → "lost *write* or lost *broadcast*?" → inspect physical row + `ops` table → check retry exhaustion vs pub/sub partition.
Follow-ups: "Both versions are in `ops` but user A still sees the old value — where's the bug?" (broadcast/pub-sub, likely multi-instance without Redis, R2). "Only one version exists — what happened?" (transform-retry exhaustion, `maxSubmitRetries`).
Anchors: [05/03 Scenario 2](../05-quality-engineering/03-systematic-debugging.md), [share-db.service.ts L58-63](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L58-L63).
Rubric — Strong: you separated "data is wrong" from "one view is wrong" *before* touching code.

---

## Debugging Round 3 (10 min): "Share link leaks a hidden column"
Setup: a shared view hides column X; the aggregation endpoint returns X's stats.
Narration: confirm record reads exclude X → check whether the aggregation path applies the same clamp → conclude the projection is per-endpoint and one path forgot it.
Follow-ups: "How do you fix it so this can't recur?" (centralize the clamp; test every response path). "How do you prove it's fixed?" (a share e2e asserting X never appears anywhere).
Anchors: [05/03 Scenario 3](../05-quality-engineering/03-systematic-debugging.md), risk R7.
Rubric — Strong: fix is centralization, not a one-endpoint patch, plus a comprehensive negative test.

---

## Review Round 1 (10 min): the missing-auth PR
Take Kata 1 from [04/04-review-katas.md](../04-code-reading-gym/04-review-katas.md) (archive endpoint, no `@Permissions`).
Say aloud: the blocking issue (authz bypass), why it matters (a viewer can archive), the fix (add `record|update` + 403 test), and one non-blocking note. Keep the tone collaborative.
Follow-up: "The author says the frontend hides the button." (Client hiding is not authorization; the API is the boundary.)
Rubric — Strong: you named the concrete failure scenario, offered a path, and rebutted the "frontend hides it" argument crisply.

---

## Review Round 2 (10 min): the side-effect-in-transaction PR
Take Kata 3 (welcome email inside the signup tx).
Say aloud: blocking (network call in tx — can't roll back, holds locks), the fix (outbox or post-commit + idempotent), why the outbox precedent applies.
Follow-up: "It's just one email, is it really a problem?" (rollback-after-send + lock duration under SMTP latency + retry semantics).
Rubric — Strong: you connected it to the repo's own effect-placement discipline.

---

## Review Round 3 (10 min): the N+1 PR
Take Kata 2 (per-record linked fetch).
Say aloud: blocking (N+1 makes it slower, opposite of intent), the fix (batch with the existing DataLoader), and how you'd prove it (query-count test).
Follow-up: "How would you detect this class of bug generally?" (query logging + count-scales-with-rows).
Rubric — Strong: you offered a measurement, not just an opinion.

---

## Review Round 4 (10 min): the "simplify permissions" PR
Take Kata 7 (refactor drops the token branch).
Say aloud: blocking (removing a branch changes behavior — tokens gain access), the requirement (refactors need an equivalence test), the fix (keep the branch + add a token-scope test).
Follow-up: "The tests still pass." (Because no test covered that branch — the gap is the point.)
Rubric — Strong: you flagged that green tests don't prove behavioral equivalence when coverage is missing.

---

## How to practice

Do one debugging + one review round per session, timed, out loud, recorded. Then listen back for the two failure modes: (1) proposing a fix before narrowing, (2) a verdict without a failure scenario. Fixing those two habits is most of the delta between a mid and a junior performance in live rounds. The [two-week plan](07-two-week-cram-plan.md) schedules two timed debugging rounds and rehearses these.
