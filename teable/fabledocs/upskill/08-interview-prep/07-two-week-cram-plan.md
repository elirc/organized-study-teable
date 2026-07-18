# Two-Week Cram Plan

Fourteen days to interview-ready for a mid-level fullstack role, using this repo as your evidence locker. ~2–3 focused hours/day. Everything is anchored elsewhere in the curriculum; this just sequences it. Checkpoints at Day 7 and Day 14.

Prep: skim the [root README](../README.md) and do [00-fast-track.md](../00-fast-track.md) before Day 1 if you can.

## Week 1 — Build the evidence base

**Day 1 — Orientation.** [01/01 system map](../01-codebase-cartography/01-system-map.md) + [01/03 glossary](../01-codebase-cartography/03-domain-glossary.md). Deliverable: draw the architecture from memory. Rehearse STAR Story 1.

**Day 2 — The write path.** [01/05 Flow 1](../01-codebase-cartography/05-key-flows.md) + [04/02 Trace 1](../04-code-reading-gym/02-trace-tables.md). Deliverable: explain the cell-update path aloud in 3 min. This is your most-reused answer.

**Day 3 — Auth & permissions.** [03/03](../03-architecture-and-patterns/03-validation-auth-and-permissions.md) + [08/03 Q4, Q5](03-api-and-data-modeling-questions.md). Deliverable: IDOR explanation + the two invariants it depends on.

**Day 4 — Async reliability.** [03/04](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md) + [08/03 Q6, Q11](03-api-and-data-modeling-questions.md). Deliverable: transactional-outbox answer with dead-letter + idempotency.

**Day 5 — Data model.** [03/02](../03-architecture-and-patterns/02-data-model-and-persistence.md) + [08/03 Q8, Q10](03-api-and-data-modeling-questions.md). Deliverable: "design Airtable's storage" with the EAV/JSONB/DDL tradeoff.

**Day 6 — JS/TS depth.** [08/01 all 15 cards](01-js-ts-node-deep-dive.md). Deliverable: draw 5 at random, answer aloud, self-grade example+tradeoff+failure-mode.

**Day 7 — Checkpoint + first mock.** Timed mock system design: "Design Airtable" using [08/04](04-system-design-from-this-repo.md). Self-assess:
- [ ] Can I explain the write path without notes?
- [ ] Can I define IDOR and its prevention with an anchor?
- [ ] Can I give the outbox answer end to end?
- [ ] Did my system-design mock start with clarifying questions and lead with tradeoffs?
Gaps found → those become Week 2's extra reps.

## Week 2 — Rehearse under pressure

**Day 8 — Frontend.** [02/02](../02-stack-and-language-mastery/02-framework-mental-models.md) + [08/02 all 12 cards](02-frontend-framework-questions.md). Deliverable: three-state-owner model + "render 100k rows" with costs.

**Day 9 — Debugging round 1.** Timed [08/05 Debugging Rounds 1 & 2](05-debugging-and-code-review-rounds.md), out loud, recorded. Deliverable: narrate reproduce→narrow→fix; listen back for "fix before narrowing."

**Day 10 — Code-review rounds.** Timed [08/05 Review Rounds 1–4](05-debugging-and-code-review-rounds.md) + [04/04 katas](../04-code-reading-gym/04-review-katas.md). Deliverable: every verdict includes a failure scenario + a path forward.

**Day 11 — System design variations.** [08/04 V1–V5](04-system-design-from-this-repo.md), two cold. Deliverable: answer "what breaks first + reversible mitigation" for multi-tenancy and 10x traffic.

**Day 12 — Behavioral.** [08/06 STAR](06-behavioral-star-stories.md). Deliverable: 8 stories rehearsed, each <2 min, each mapped to 2+ prompts.

**Day 13 — Debugging round 2 + teach-backs.** Timed [08/05 Debugging Round 3 (share leak)](05-debugging-and-code-review-rounds.md). Then teach-back: explain the outbox and the canary migration to an imaginary junior. Teaching exposes gaps fast.

**Day 14 — Checkpoint + full loop simulation.** Simulate a loop: 1 coding-style deep-dive (pick 5 cards), 1 system design (full arc), 1 debugging round, 3 behavioral stories. Final self-assessment:
- [ ] Write path, auth/IDOR, outbox, data-model tradeoff — all fluent with anchors.
- [ ] System design: clarify → data-model focus → tradeoffs → what-breaks-first.
- [ ] Debugging: narrate a bisection before proposing a fix.
- [ ] Review: failure-scenario + path, kind tone.
- [ ] 8 STAR stories under 2 min ending in impact.

Any unchecked box is your final-day drill.

## If you have less time

- **One weekend**: Days 1, 2, 3, 4, 7 (compressed). Lead with the write path, auth, and the outbox — the three answers that recur most.
- **Three days**: Day 2 (write path) + Day 3 (auth) + Day 7 (system design mock). Those three carry most mid-level loops.

## The mindset to walk in with

You're not reciting facts — you're the person who studied a real, sophisticated production system and can reason about its tradeoffs. When asked anything, reach for a concrete Teable example, name the tradeoff, and name the failure mode. That reflex is what "mid-level" sounds like.
