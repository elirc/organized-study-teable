# 08 — Interview Prep (first-class module)

Target: **mid-level fullstack JS interviews.** At least 60% of questions here are anchored to real Teable code, so you practice answering with concrete evidence instead of memorized trivia.

| File | Contents |
| --- | --- |
| [01-js-ts-node-deep-dive.md](01-js-ts-node-deep-dive.md) | 15 cards: event loop, async, closures, TS types, Node |
| [02-frontend-framework-questions.md](02-frontend-framework-questions.md) | 12 cards: React rendering, state, effects, perf, a11y |
| [03-api-and-data-modeling-questions.md](03-api-and-data-modeling-questions.md) | 12 cards: REST/RPC, validation, pagination, auth, schema, tx, caching |
| [04-system-design-from-this-repo.md](04-system-design-from-this-repo.md) | Full "design Airtable" whiteboard walkthrough + variations |
| [05-debugging-and-code-review-rounds.md](05-debugging-and-code-review-rounds.md) | Timed debugging + review simulations with follow-ups |
| [06-behavioral-star-stories.md](06-behavioral-star-stories.md) | 10 STAR worksheets sourced from this repo |
| [07-two-week-cram-plan.md](07-two-week-cram-plan.md) | Day-by-day plan with day-7 and day-14 checkpoints |

**~50 question cards total across 01–03 and the design/debug rounds.**

## How mid-level fullstack loops are structured

1. **Recruiter/screen** — motivation, basics.
2. **Technical phone screen** — one or two coding problems, some language depth.
3. **Practical coding** — build/extend a small feature, often with tests.
4. **System design** — scope a system, discuss tradeoffs (increasingly common at mid-level).
5. **Behavioral** — collaboration, conflict, ownership.

## The golden rule

Answer with a **concrete example, a tradeoff, and a failure mode** — not a definition. "A transaction is atomic" is a junior answer. "In Teable, the record update wraps typecast + persistence + link derivation in one `$tx`; they put the ShareDB broadcast *after* commit so subscribers never see a rolled-back write — the tradeoff is at-most-once broadcast, which is fine because clients resync" is a mid-level answer. The repo is your evidence locker; this module teaches you to draw from it.

## Card format

Each card: the question as asked · what it's really testing · repo anchor · junior/mid/senior answer contrast · likely follow-ups · a practice drill. Do the drill out loud and timed — reading isn't rehearsing.
