# Writing PRs and RFCs

## Commit messages

The repo enforces conventional commits ([commitlint.config.js](../../../commitlint.config.js), husky). Format: `type(scope): summary` — e.g. `fix(record): apply view clamp to share aggregations`. Body explains *why*, not what (the diff shows what). This isn't bureaucracy: the commit history is a searchable record of *decisions*.

## PR description template (tailored to Teable)

```markdown
## What
One or two sentences. What does this change do?

## Why
The problem this solves. Link the issue/risk (e.g. risk R7 in fabledocs).

## How
Approach + the key decision. Which layer, which pattern followed.
Base branch: develop.

## Testing
- [ ] Unit: <what>
- [ ] e2e: <what> (command: `pnpm test-e2e <file>`)
- [ ] Manual: <steps>
- Async assertions await a signal (not sleep).

## Risks & blast radius
What could this break? Is it a public contract change (packages/openapi)?
Multi-instance / migration implications?

## Rollback
How to revert safely. Behind a flag? Additive migration?

## Follow-ups
Deliberately out of scope.
```

Why each section earns its place here: **Risks & blast radius** matters because a Zod change ripples to every client; **Rollback** matters because this repo values reversibility (canary, additive migrations); **Testing** with the exact command respects the reviewer's time.

## The good-PR rules for this codebase

- Small and single-purpose. A PR touching schema + API + UI + tests for one feature is fine; one touching five unrelated things is not.
- Public contract changes ([packages/openapi](../../../packages/openapi/src)) are called out explicitly and are additive.
- Schema changes include the migration and mention SQLite parity.
- No drive-by refactors mixed with a fix — separate PRs.
- Screenshots/GIFs for UI changes.

## When to write an RFC instead of just a PR

Write an RFC first when the change: alters a public contract, changes a data model non-trivially, introduces a new subsystem (webhooks), affects multi-tenant isolation or the migration strategy, or is hard to reverse. The senior tests in [06/03](../06-contribution-practice/03-senior-build-projects.md) all warrant one.

## RFC template (Teable-flavored)

```markdown
# RFC: <title>

## Problem
What's wrong / missing, with evidence anchors (file:line).

## Goals / Non-goals
Bound the scope explicitly.

## Options considered
1. <option> — pros / cons
2. <option> — pros / cons
(Include "do nothing" and steel-man it.)

## Recommendation
Which and why.

## Design
Data model, API/contract changes, layer placement, patterns reused
(outbox? canary? ports/adapters?).

## Migration plan
Expand → migrate → contract. Reversible at each step.
Postgres AND SQLite. Who migrates physical tables (if applicable)?

## Test plan
Unit / e2e / parity / benchmark. Negative tests for security.

## Rollout & rollback
Canary? Flag? Kill switch (pause scope)?

## Blast radius
Who/what is affected if this is wrong.

## Open questions
Honest unknowns.
```

## Drill

Write a real RFC for risk R2 or R7 using the template, filling every section with actual anchors from this repo. Then write the PR description for its first slice. Self-grade — Basic: all sections present. Solid: real anchors + a reversible migration. Strong: you steel-manned "do nothing," named the blast radius precisely, and the test plan includes a negative test.

## Interview angle

- "How do you propose a big change?" → RFC-first with options + migration + rollback; show you think in reversible steps. ([08/04](../08-interview-prep/04-system-design-from-this-repo.md), [08/06](../08-interview-prep/06-behavioral-star-stories.md))
- "What's in a good PR?" → the template, especially blast radius + rollback.
