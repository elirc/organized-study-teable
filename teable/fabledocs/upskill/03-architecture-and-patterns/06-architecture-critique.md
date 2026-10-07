# Architecture Critique

This file doubles as **system-design interview material** — see [08/04](../08-interview-prep/04-system-design-from-this-repo.md). Read it as "what would I say if asked to review this system in an interview?" Every claim is labeled **confirmed** (read in code) or **hypothesis** (needs runtime evidence).

## Strongest design choices

1. **Reliability of computed fields via the outbox** (confirmed: [schema L231-L330](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L330), [worker](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts), [recovery e2e](../../../packages/v2/e2e/src/computed-outbox-recovery.e2e.spec.ts)). Dead-letter, pause scopes, dedup, run tracking, and *tested crash recovery* — this is production-grade, not tutorial-grade.
2. **Effect placement discipline** (confirmed): ephemeral effects use a post-commit hook, durable effects use the outbox, atomic effects stay in-tx. Choosing per effect is senior behavior.
3. **Real columns over EAV/JSONB** (confirmed): pays off in query performance, the product's core value; the team accepted runtime DDL as the price and instrumented for it.
4. **Layered permissions with a share deny-list** (confirmed: [permission.service.ts L31-L41](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L31-L41)): defense-in-depth for the anonymous boundary.
5. **A written-down migration** (confirmed: [ARCHITECTURE.md](../../../packages/v2/core/src/ARCHITECTURE.md), canary routing): the v2 rewrite has explicit layering laws and reversible rollout — most rewrites have neither.

## Risks and tradeoffs

| # | Risk | Evidence | Impact | Confidence |
| --- | --- | --- | --- | --- |
| R1 | JSON-string columns bypass DB-level shape enforcement; every reader re-parses/re-trusts | [Field.options L196](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L192-L229), `View.filter` | corruption/validation gaps if any reader skips validation | confirmed structure, hypothesis on gaps |
| R2 | Realtime correctness depends on Redis pub/sub in multi-instance deploys; memory pub/sub silently partitions | [share-db.service.ts L65-L74](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L65-L74) | stale clients across replicas | confirmed mechanism |
| R3 | Dual v1/v2 code paths double maintenance and risk behavioral drift during migration | canary branches in controllers | subtle bugs where paths disagree | confirmed |
| R4 | Runtime DDL under load (field add/convert on huge tables) can lock/rewrite columns | [db-provider](../../../apps/nestjs-backend/src/db-provider), Makefile `statement_cache_size=1` scar | latency spikes, lock contention | confirmed cost, hypothesis on magnitude |
| R5 | Ambient tx via CLS: effects escaping the async chain run outside the transaction | [prisma.service.ts L118-L146](../../../packages/db-main-prisma/src/prisma.service.ts#L109-L149) | rare non-atomicity, hard to spot | confirmed mechanism |
| R6 | Undo history in cache with TTL — lost on eviction/restart | [undo-redo-stack.service.ts L33-L38](../../../apps/nestjs-backend/src/features/undo-redo/stack/undo-redo-stack.service.ts#L33-L38) | UX-only, acceptable | confirmed, low severity |
| R7 | Aggregation/share endpoints could leak values from hidden columns if projection isn't applied everywhere | [share.controller.ts](../../../apps/nestjs-backend/src/features/share/share.controller.ts#L103-L152) | data leak across the public boundary | hypothesis — worth a targeted test |
| R8 | SSRF guard applied unevenly: attachment-from-URL uses `getSsrfSafeAgents()`, import `analyze` does a bare `fetch(attachmentUrl)` | [import.class.ts L238-L245](../../../apps/nestjs-backend/src/features/import/open-api/import.class.ts#L238-L245) vs [attachments.service.ts L446-L449](../../../apps/nestjs-backend/src/features/attachments/attachments.service.ts#L446-L449); endpoint gated only by `@TokenAccess()` ([controller L42-L48](../../../apps/nestjs-backend/src/features/import/open-api/import-open-api.controller.ts#L42-L48)) | any signed-in user can make the server request internal addresses | confirmed by reading, not reproduced |

Full register with suggested tests/fixes: [09-reference/risk-register.md](../09-reference/risk-register.md).

## What I'd change owning this for three months

Prioritized, each with a migration path and a test strategy — because "I'd rewrite it" without those is a junior answer.

1. **Harden the JSON-string boundary (R1).** Introduce typed repository accessors that parse+validate `options`/`filter` once at the edge and hand typed objects upward. Migration: add validated getters, route new code through them, migrate readers incrementally (strangler-style, mirroring the v2 approach). Test: property tests feeding malformed JSON; a lint rule banning raw `JSON.parse` of these columns outside the accessor.
2. **Make multi-instance realtime a startup invariant (R2).** Fail fast at boot if `provider !== 'redis'` while more than one replica is configured, or emit a loud health-check warning. Migration: a bootstrap assertion + health endpoint field. Test: e2e with two instances asserting cross-instance op delivery.
3. **Track and burn down v2 migration debt (R3).** A registry of features with dual paths + a "v2 coverage" metric; delete v1 paths as canary hits 100%. Test: contract tests asserting v1 and v2 produce identical outputs for the same input (some exist — extend them).
4. **Guard runtime DDL (R4).** Size-aware path: for large tables, run column adds with lock-minimizing options and/or background backfill; surface progress via the same run-tracking the outbox already has. Test: benchmark field-add on a seeded large table (the benchmark workflow exists — [v2-benchmark-tests.yml](../../../.github/workflows/v2-benchmark-tests.yml)).
5. **Close the share projection gap (R7)** — see below; highest security priority if confirmed.

## Migration path template (reuse in interviews)

For any of the above: **expand → migrate → contract**, always reversible. Add the new mechanism alongside the old; route a slice of traffic (canary); compare outputs; widen; remove the old path last. This repo already lives this way — point at it as evidence you understand *incremental* change, the thing seniors are trusted to do and juniors aren't.

## Drill

Pick R1 or R7. Write a one-page RFC (problem, evidence anchors, proposed change, migration steps, test plan, rollback, blast radius, open questions). Use the RFC template in [07/02](../07-career-and-collaboration/02-writing-prs-and-rfcs.md). Self-grade — Basic: problem + fix. Solid: + migration + tests. Strong: + rollback + blast radius + an honest "why the maintainers might reject this."

## Interview angle

This entire file is the answer to "review a system you know and tell me what you'd change." The winning structure: lead with genuine strengths (shows you can recognize good work), then risks with evidence, then *prioritized, reversible* changes with test plans. Never open with criticism; never propose a rewrite without a migration path.
