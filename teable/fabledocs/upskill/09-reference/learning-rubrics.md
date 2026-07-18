# Learning Rubrics

Observable behaviors, not vague traits. Self-assess honestly: pick the highest row where you can *demonstrate* the behavior on demand, not just recognize it. The "Interview-ready" column is the bar for a mid-level offer.

## Skill: Codebase navigation

| Level | Observable behavior | Interview-ready |
| --- | --- | --- |
| Junior | Can find a file when told its name; follows one function call | "I'd search for the route and read down" |
| Mid | Traces a feature across layers (controller→service→DB) unaided; reads tests as spec | Walks the cell-update path with anchors in 3 min |
| Senior | Maps an unfamiliar repo in ~30 min: entry points, contracts, one write path, boundaries | Explains *how* they'd learn any repo, with this one as the example |

## Skill: Data & persistence

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | Writes basic CRUD queries | Names a transaction |
| Mid | Reasons about transactions, indexes, soft delete, optimistic locking | Explains the meta-vs-physical-table split + one tradeoff |
| Senior | Designs zero-downtime migrations; weighs EAV/JSONB/DDL; owns consistency | Designs Airtable storage with alternatives + costs |

## Skill: Authorization & security

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | Adds an auth check when reminded | Distinguishes authn from authz |
| Mid | Separates shape/business/authz validation; spots a missing permission | Explains IDOR prevention + its two invariants, with an anchor |
| Senior | Audits object-level authz systematically; designs share/token models; tests for leaks | Designs multi-tenant permissions; names leak classes + negative tests |

## Skill: Async & reliability

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | Uses async/await; fires an effect after a write | Knows a queue exists |
| Mid | Places effects correctly (in-tx/post-commit/outbox); reasons about retries | Gives the transactional-outbox answer with idempotency |
| Senior | Designs at-least-once systems with dead-letter, dedup, operability | Names each outbox column's purpose; designs a replay runbook |

## Skill: Frontend/React

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | Builds components with state/effects | Explains render vs commit |
| Mid | Separates server/UI/live state; fixes stale closures; reasons about re-renders | Three-owner state model; "render 100k rows" with costs |
| Senior | Chooses rendering strategy (virtual/canvas) with a11y costs; owns data-flow architecture | Defends a rendering decision incl. its downsides |

## Skill: Testing

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | Writes happy-path tests | Knows unit vs e2e |
| Mid | Chooses the right layer; tests failures/authz; awaits signals not sleeps | Explains why authz is an e2e concern here |
| Senior | Designs test strategy; verifies tests can fail; prevents flake structurally | Names what *not* to test and why |

## Skill: Debugging

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | Adds logs, tries fixes | Can reproduce a bug |
| Mid | Reproduce→narrow→hypothesize→cheap probe→root-cause fix→regression test | Narrates a bisection before proposing a fix |
| Senior | Separates "data wrong" from "view wrong"; uses queryable state; teaches the method | Runs a timed round out loud without fixing-before-narrowing |

## Skill: Code review & communication

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | Checks it works; leaves terse comments | Spots an obvious bug |
| Mid | Reviews for correctness + fit; comments name a failure scenario + a path | Classifies findings blocking/important/optional, kindly |
| Senior | Reviews for design + future-correctness; reframes disagreements to requirements; writes RFCs | Steel-mans "do nothing"; proposes reversible changes |

## Skill: Judgment (the meta-skill)

| Level | Behavior | Interview-ready |
| --- | --- | --- |
| Junior | "How do I make it work?" | Completes a scoped task |
| Mid | "Is this the right pattern?" — weighs alternatives before coding | Volunteers tradeoffs unprompted |
| Senior | "What does this commit us to, who pays, how do we reduce risk?" | Every answer ends with a tradeoff + failure mode + mitigation |

## Self-assessment checklist (mid-level target)

- [ ] I can trace the record-update path end to end with anchors.
- [ ] I can explain IDOR prevention and the two invariants it needs.
- [ ] I can give the transactional-outbox answer including idempotency and dead-letter.
- [ ] I can argue the meta-vs-physical-table data model with alternatives.
- [ ] I can run a debugging round narrating narrow-before-fix.
- [ ] I can review a PR with severity-tagged, failure-scenario comments.
- [ ] I have 8 STAR stories, each <2 min, each ending in impact.
- [ ] Every technical answer I give includes an example, a tradeoff, and a failure mode.

Eight of eight = interview-ready. Fewer → the unchecked items are your study list; each maps to a specific file in this curriculum.
