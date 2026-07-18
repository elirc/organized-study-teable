# Maintainer Communication

Teable is a real open-source project (AGPL, base branch `develop`, [CONTRIBUTING.md](../../../CONTRIBUTING.md), [CODE_OF_CONDUCT.md](../../../CODE_OF_CONDUCT.md)). Communicating well with maintainers is a skill you can practice here and reuse everywhere — including internal teams.

## Ask for help without outsourcing your thinking

The difference between a question that gets a fast, warm answer and one that gets ignored:

Bad: *"Computed fields aren't updating, help?"*
Good: *"After updating a linked record, the rollup in table B doesn't recalculate. I checked `computed_update_outbox` — there's a row with `status=pending`, `attempts=3`, `last_error='<x>'`. The poller looks enabled ([ComputedUpdatePollingService L107-117](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L107-L117)). Am I right that this is a drain failure rather than an enqueue failure? Repro steps + env below."*

The good version shows: you reproduced, you narrowed (enqueue vs drain — [05/03 Scenario 1](../05-quality-engineering/03-systematic-debugging.md)), you read the code, and you're asking a *specific* question. You did the work; you're asking for the last mile.

## Templates

**Asking a question:**
```
Context: <what I'm trying to do>
What I tried: <steps + what I read/ran>
Expected vs actual: <...>
My hypothesis: <narrowed to a layer, with an anchor>
Question: <one specific thing>
Env: <version/OS/db>
```

**Proposing a feature:** open an issue framed as problem-first (not solution-first), reference prior art in the repo, and offer to write an RFC ([07/02](02-writing-prs-and-rfcs.md)) before coding. Maintainers reject solutions to unclear problems.

**Reporting a bug** (minimal reproducible example):
```
Steps to reproduce: 1... 2... 3...
Expected / Actual:
Minimal repro: <smallest table/field/record setup>
Evidence: <outbox row / ops table / logs / anchor>
Version + env:
```
A repro that a maintainer can paste and run is worth ten paragraphs of description.

**Responding to review:** thank, then either "done in <commit>" or "I'd push back because <reason> — what do you think?" Never silently ignore a comment; never comply without understanding.

## Respectful disagreement

You will sometimes think a maintainer is wrong. The move: agree on the *goal*, then discuss the *tradeoff* with evidence.

*"I see the concern about complexity. My worry is that the post-commit approach is at-most-once, so a crash loses the webhook — the outbox is more code but survives crashes (precedent: the computed-update outbox). Is crash durability a requirement here, or acceptable to skip for v1?"*

That reframes "you're wrong" as "let's decide the requirement," which is collaborative and usually correct — most disagreements are unstated-requirement disagreements.

## Triage etiquette

- Search existing issues before filing.
- One issue = one problem.
- Follow the repo's PR/commit conventions (conventional commits, `develop` base) — respecting local norms signals you'll be low-maintenance to work with.
- Don't ping for status; maintainers are often volunteers.

## Drill

Take a real "investigate" item from this curriculum (e.g., R7 share-aggregation leak). Write (a) the bug report with a minimal repro, and (b) the issue proposing the fix, problem-first. Then write the review-response you'd give if a maintainer said "the current behavior is intended." Self-grade — Strong: your repro is runnable, your disagreement reframes to a requirement question, and your tone would make a stranger want to help you.

## Interview angle

- "Tell me about a disagreement with a senior/teammate" → the requirement-reframe structure with a concrete example. ([08/06](../08-interview-prep/06-behavioral-star-stories.md))
- "How do you ask for help?" → the did-the-work-first question; shows autonomy without stubbornness.
- "Contributed to open source?" → practicing here (even without merging) gives you a real answer.
