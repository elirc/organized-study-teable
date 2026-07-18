# System Map

## Repo shape: pnpm monorepo, two apps, two generations of core

```
teable/
├── apps/
│   ├── nestjs-backend/     # v1 API server: REST + ShareDB websocket + workers
│   └── nextjs-app/         # Next.js (pages router) frontend; proxies to backend
├── packages/
│   ├── core/               # shared domain logic: field models, op builders, permissions matrix
│   ├── openapi/            # Zod schemas + route contracts — THE api contract
│   ├── sdk/                # React SDK: hooks, context, realtime models, canvas grid
│   ├── db-main-prisma/     # Prisma schemas (postgres + sqlite) + migrations + seed
│   ├── common-i18n/ i18n-keys/ icons/ ui-lib/ formula/  # support packages
│   └── v2/                 # ★ second-generation core: hexagonal CQRS rewrite
│       ├── core/           #   domain + commands/queries + ports (no IO)
│       ├── adapter-*/      #   postgres repos, realtime, loggers, http contracts
│       └── e2e/ benchmark-node/ …
├── plugins/                # official plugin app (charts etc.)
└── dockers/ scripts/ .github/workflows/
```

Workspaces are declared in [package.json](../../../package.json) (`apps/*`, `packages/*`, `packages/v2/*`, `plugins`).

## Ownership map

| Layer | Lives in | Owns | Must not own |
| --- | --- | --- | --- |
| UI | [apps/nextjs-app/src/features/app](../../../apps/nextjs-app/src/features/app), [packages/sdk/src/components](../../../packages/sdk/src/components) | rendering, optimistic state, view config UI | authorization decisions, data invariants |
| API contract | [packages/openapi/src](../../../packages/openapi/src) | request/response shapes (Zod), route definitions | business logic |
| HTTP/API | `apps/nestjs-backend/src/features/*/open-api/*.controller.ts` | routing, validation pipes, permission decorators | SQL, cross-feature orchestration |
| Domain services | `apps/nestjs-backend/src/features/*/…service.ts` | business rules, transactions, op generation | HTTP details |
| Calculation | [features/calculation](../../../apps/nestjs-backend/src/features/calculation), [features/record/computed](../../../apps/nestjs-backend/src/features/record/computed) | dependency graph, computed/link/lookup recalculation | permissions |
| Realtime | [src/share-db](../../../apps/nestjs-backend/src/share-db) | OT ops, subscriptions, presence, broadcast | writing business data outside ops |
| Persistence (meta) | [packages/db-main-prisma](../../../packages/db-main-prisma) | Prisma models: Space/Base/TableMeta/Field/View/Ops/… | record cell data |
| Persistence (data) | dynamic physical tables, built via [src/db-provider](../../../apps/nestjs-backend/src/db-provider) | actual record rows, one physical table per Teable table | — |
| v2 core | [packages/v2/core/src](../../../packages/v2/core/src) | domain aggregates, command/query handlers, ports | direct DB access (adapters only) |
| Background | BullMQ queues (see `BullModule` in [app.module.ts](../../../apps/nestjs-backend/src/app.module.ts#L2)), v2 outbox worker ([ComputedUpdatePollingService.ts](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L75-L117)) | retries, crops, computed drain | request-scoped state |

## The two-generation split (read this twice)

Teable is mid-migration from a v1 NestJS service layer to a v2 hexagonal core:

- v1: controllers → services → Prisma/knex, op-based writes through ShareDB conventions.
- v2: controllers still v1, but route handlers branch on a **canary decision**: [record-open-api.controller.ts](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L114-L126) checks `this.cls.get('useV2')`, set by [V2FeatureGuard](../../../apps/nestjs-backend/src/features/canary/guards/v2-feature.guard.ts#L11-L30) per space + feature.
- v2 layering rules are written down in [packages/v2/core/src/ARCHITECTURE.md](../../../packages/v2/core/src/ARCHITECTURE.md): commands/queries/application/domain/ports, command handlers may not dispatch other commands.

**Senior noticing**: this is a *strangler-fig migration* with feature-level canary routing — the highest-value architecture story in this repo. Interviewers love it: "how do you rewrite a live system without a big bang?"

## Public interfaces vs private internals

- **Public**: REST API under `/api/*` (contracts in [packages/openapi/src](../../../packages/openapi/src)); websocket (ShareDB protocol); share links (`/share/[shareId]`); OAuth/plugin APIs; the published SDK.
- **Private**: everything in `apps/nestjs-backend/src` not exposed by a controller; v2 ports/adapters; Prisma models. Changing a Zod schema in `openapi` is a public contract change; changing a service method is not. Knowing which is which is what "blast radius" means.

## Drill

Without looking, sketch the boxes-and-arrows for: browser → Next.js → NestJS → (Prisma meta DB | physical tables | ShareDB ops | outbox worker). Then check yourself against this page. Basic: 4 boxes. Solid: you separated meta DB from physical record tables. Strong: you drew the canary branch and the post-commit broadcast as distinct arrows.
