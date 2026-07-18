# Teable Upskill Curriculum

A training lab built from this repository for one specific learner: a **junior fullstack JS engineer** (React/Node/TS CRUD experience) who wants to reach mid-level fast, build senior judgment, and pass interviews for mid-level fullstack roles.

Every page teaches two things at once:

1. **This codebase** — where things live, how Teable's real flows work, with exact file/line anchors.
2. **Transferable skill** — why these patterns exist, their failure modes, and how to recognize and articulate them in *any* repo and in an interview.

## What this repo is

Teable (v1.10.0, AGPL-3.0) is an open-source **Airtable alternative**: a no-code spreadsheet-database hybrid on top of real Postgres tables. It is a pnpm/Turbo-style monorepo with two apps — a **NestJS backend** ([apps/nestjs-backend](../../apps/nestjs-backend)) and a **Next.js frontend** ([apps/nextjs-app](../../apps/nextjs-app)) — plus shared packages: Zod API contracts ([packages/openapi](../../packages/openapi)), a React SDK with realtime hooks ([packages/sdk](../../packages/sdk)), core domain logic ([packages/core](../../packages/core)), and Prisma schemas for Postgres and SQLite ([packages/db-main-prisma](../../packages/db-main-prisma)). Realtime collaboration runs on **ShareDB** (operational transformation) with optional Redis pub/sub. Its most distinctive engineering feature: a second-generation core in [packages/v2](../../packages/v2) — a hexagonal/CQRS rewrite being rolled out **behind canary flags** while v1 still serves traffic. You are watching a live strangler-fig migration, which is rare and valuable to study.

## Learning tracks

| Track | Directory | What you get |
| --- | --- | --- |
| Cartography | [01-codebase-cartography](01-codebase-cartography/README.md) | System map, reading order, glossary, key flows |
| Stack mastery | [02-stack-and-language-mastery](02-stack-and-language-mastery/README.md) | TS/Node/React/NestJS mental models anchored here |
| Architecture | [03-architecture-and-patterns](03-architecture-and-patterns/README.md) | Boundaries, persistence, authz, async, pattern catalog, critique |
| Reading gym | [04-code-reading-gym](04-code-reading-gym/README.md) | Annotation drills, trace tables, contrasts, review katas |
| Quality | [05-quality-engineering](05-quality-engineering/README.md) | Testing, debugging, performance, security, observability |
| Contribution | [06-contribution-practice](06-contribution-practice/README.md) | Junior tickets → mid features → senior projects |
| Career | [07-career-and-collaboration](07-career-and-collaboration/README.md) | Reviews, PRs, RFCs, maintainer communication |
| **Interview prep** | [08-interview-prep](08-interview-prep/README.md) | 40–60 question cards, system design, STAR stories, cram plan |
| Reference | [09-reference](09-reference/verification-log.md) | Commands, risks, rubrics, verification log |

## Recommended paths

- **Brand-new junior**: [00-fast-track.md](00-fast-track.md) → cartography 01–05 → stack mastery → reading gym drills 1–4 → first ticket from [06/01-good-first-tickets.md](06-contribution-practice/01-good-first-tickets.md).
- **Junior who knows React/Node**: fast-track → [01/05-key-flows.md](01-codebase-cartography/05-key-flows.md) → [03/03-validation-auth-and-permissions.md](03-architecture-and-patterns/03-validation-auth-and-permissions.md) → reading gym → mid-level tickets.
- **Mid-level, new to this repo**: [01/01-system-map.md](01-codebase-cartography/01-system-map.md) → [03/05-pattern-catalog.md](03-architecture-and-patterns/05-pattern-catalog.md) → [03/06-architecture-critique.md](03-architecture-and-patterns/06-architecture-critique.md) → senior projects.
- **Senior doing architecture review**: [03/06-architecture-critique.md](03-architecture-and-patterns/06-architecture-critique.md) → [09-reference/risk-register.md](09-reference/risk-register.md) → [03/04-side-effects-async-and-reliability.md](03-architecture-and-patterns/04-side-effects-async-and-reliability.md).
- **Interview in two weeks**: go straight to [08-interview-prep/07-two-week-cram-plan.md](08-interview-prep/07-two-week-cram-plan.md). It schedules everything else.

## Conventions

- **Anchors**: `[file.ts](../../path/file.ts#L10-L20)` — relative links with line ranges, verified against the working tree at authoring time (2026-07-11). Line numbers drift as the repo evolves; the [verification log](09-reference/verification-log.md) records what was checked and when.
- **Fake code**: every snippet not from this repo begins with `// Illustrative fake code: not from this repo`. Everything else is real.
- **Verified vs inferred commands**: commands marked __verified__ were run during authoring; __inferred__ were read from manifests/CI but not executed. This curriculum was authored without running the app (no `pnpm install` was performed), so treat all run commands as __inferred__ unless noted.
- **Drills grade themselves**: each drill has Basic/Solid/Strong criteria. Grade honestly; the gap between Basic and Strong is the junior→senior gap.
- **Uncertainty labels**: claims not fully confirmed are marked *investigate* or *possible risk* — never presented as bugs.

## The mindset ladder

- Junior asks: **"How do I make it work?"**
- Mid-level asks: **"Is this the right pattern?"**
- Senior asks: **"What does this commit us to, who pays the cost, and how do we reduce risk?"**

Interviews for mid-level roles test exactly the second and third questions. When this curriculum asks you to critique the computed-field outbox or the canary rollout, it is not academic — it is rehearsal for the moment an interviewer says "tell me about a tradeoff you've seen in a real system."
