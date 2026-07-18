# Code Review Mindset

## The five review layers (in order)

1. **Does it work?** — does it do the thing? (run it, read the test)
2. **Is it correct?** — edge cases, error paths, concurrency.
3. **Will it stay correct?** — tests, invariants, will the next change break it silently?
4. **Does it fit?** — follows existing patterns, right layer, no leak.
5. **Is it kind to the next maintainer?** — naming, comments-that-earn-their-place, no surprise.

Junior reviewers stop at layer 1–2. Mid-level reaches 3–4. The jump to senior is layer 3 especially: "this works today, but the missing `deletedTime` filter will bite when someone adds soft-delete-aware caching."

## Repo-specific review checklist

Authorization & data:
- [ ] Every state-changing route carries `@Permissions` (or justified `@AllowAnonymous` + clamp). [permission.guard.ts](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts)
- [ ] The authorized resource == the mutated resource (IDOR).
- [ ] Queries filter `deletedTime: null` where soft delete applies.
- [ ] List/aggregation/export endpoints scope by tenant, not just detail endpoints.

Contracts & types:
- [ ] Public schema changes ([packages/openapi](../../../packages/openapi/src)) are additive/versioned, not breaking renames.
- [ ] No `as any` bypassing validation; untrusted input goes through Zod/typecast.

Transactions & effects:
- [ ] No external calls (email/HTTP) inside a DB transaction.
- [ ] Durable follow-ups use the outbox; ephemeral ones the post-commit hook.
- [ ] Broadcast/publish stays post-commit.

Persistence:
- [ ] Prisma schema edits go through [template.prisma](../../../packages/db-main-prisma/prisma/template.prisma) + a migration; both Postgres and SQLite considered.
- [ ] New indexes match a real query predicate.

Tests:
- [ ] New behavior has a test that can actually fail; async assertions await a signal, not a sleep.
- [ ] Security-relevant changes have a negative test (403/leak-absent).

## Writing the comment: specific, kind, actionable

The formula: **observation → concrete failure scenario → suggested direction → question.** Never just a verdict.

Weak: *"This is wrong."*
Better: *"With 500 linked records this loop runs 500 queries (N+1), which will time out on large bases. There's a batching helper used in the update flow — could we collect ids and do one `in` query? Happy to pair on it."*

Weak: *"Add auth."*
Better: *"This route has no `@Permissions`, so it bypasses the guard — a viewer could call it. Compare the PATCH handler at [controller L138](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L138). Can we add `record|update` and a 403 test?"*

Severity tags help the author triage: **Blocking** (must fix), **Important** (should), **Nit/Optional** (take or leave). Label nits explicitly so they aren't mistaken for blockers — a common source of review friction.

## What to praise

Call out good decisions, not just problems: "nice — enqueuing this in the transaction instead of after commit means it survives a crash." Reviews that only criticize train authors to fear review; reviews that also recognize good work train them to seek it.

## Drill

Take three diffs from [04/04-review-katas.md](../04-code-reading-gym/04-review-katas.md). For each, write comments at the right severity using the formula. Then re-read as if you were the author — would you feel helped or attacked? Rewrite anything that reads as the latter. Self-grade — Strong: every comment names a concrete failure scenario and offers a path, and at least one comment is genuine praise.

## Interview angle

- "How do you approach code review?" → the five layers + the specific-kind-actionable formula + severity tagging. ([08/06](../08-interview-prep/06-behavioral-star-stories.md))
- "Tell me about review feedback you gave/received" → have a real example from these katas.
