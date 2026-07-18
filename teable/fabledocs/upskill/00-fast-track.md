# Fast Track: One Weekend in Teable

Goal: by Sunday night you can run the app, trace two end-to-end flows, make one safe change, run one test, and explain a flow aloud as if in an interview.

## 1. Install and run (all commands __inferred__ from [CONTRIBUTING.md](../../CONTRIBUTING.md#L10-L45) and package manifests — not executed during authoring)

```bash
corepack enable            # pnpm via corepack
pnpm install               # monorepo install (root)
make switch-db-mode        # starts PostgreSQL via Docker (requires Docker)
cd apps/nextjs-app && cp .env.development .env.development.local   # optional
cd ../nestjs-backend && pnpm dev   # starts BOTH backend and frontend, hot reload
```

Notes that will save you an hour:

- The base branch is **develop**, not main ([CONTRIBUTING.md](../../CONTRIBUTING.md#L3)).
- Dev websocket runs on port **3001** because Next.js dev occupies 3000 for HMR; in production the app websocket uses 3000 ([CONTRIBUTING.md](../../CONTRIBUTING.md#L61)).
- If backend changes seem ignored, the old process may still hold port 3000 — `lsof -i:3000`, kill it, restart ([CONTRIBUTING.md](../../CONTRIBUTING.md#L58-L59)).
- Node version in CI is 22.18.0 ([unit-tests.yml](../../.github/workflows/unit-tests.yml)).

## 2. Tests to run

```bash
pnpm g:typecheck                       # __inferred__ — root, all workspaces
cd packages/core && pnpm test-unit     # __inferred__ — fast, no DB needed
cd apps/nestjs-backend && pnpm test-e2e  # __inferred__ — needs Postgres; seeds via pre-test-e2e
```

Unit tests are Vitest, colocated as `*.spec.ts`. Backend e2e specs live in [apps/nestjs-backend/test](../../apps/nestjs-backend/test) as `*.e2e-spec.ts` — over a hundred of them; they are the de facto behavioral spec of the product.

## 3. First 10 files to open, in order

1. [package.json](../../package.json) — workspace layout and the `g:*` script family.
2. [apps/nestjs-backend/src/app.module.ts](../../apps/nestjs-backend/src/app.module.ts) — every backend feature module in one import list.
3. [packages/db-main-prisma/prisma/postgres/schema.prisma](../../packages/db-main-prisma/prisma/postgres/schema.prisma) — the metadata schema. Note what is *not* here: record data lives in dynamically created physical tables.
4. [packages/openapi/src/record/update.ts](../../packages/openapi/src/record/update.ts) — a Zod contract; the shared source of truth for client and server.
5. [apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts](../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L72-L150) — REST surface for records: guards, permissions, Zod pipes, v2 canary branching.
6. [apps/nestjs-backend/src/features/auth/guard/permission.guard.ts](../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts) — how `@Permissions('record|update')` is enforced.
7. [apps/nestjs-backend/src/share-db/share-db.service.ts](../../apps/nestjs-backend/src/share-db/share-db.service.ts#L43-L100) — realtime: ShareDB server, post-commit op broadcast.
8. [apps/nestjs-backend/src/features/calculation/README.md](../../apps/nestjs-backend/src/features/calculation/README.md) — the original design notes (in Chinese; translate them — worth it) for dependency-graph recalculation.
9. [packages/sdk/src/index.ts](../../packages/sdk/src/index.ts) — what the frontend actually consumes.
10. [packages/v2/core/src/ARCHITECTURE.md](../../packages/v2/core/src/ARCHITECTURE.md) — the v2 hexagonal rewrite's own layering rules.

## 4. Two flows to trace (details in [01/05-key-flows.md](01-codebase-cartography/05-key-flows.md))

- **Update a cell**: PATCH `/api/table/:tableId/record/:recordId` → controller ([record-open-api.controller.ts](../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L138-L150)) → typecast/validation → ops → physical table UPDATE → computed-field recalculation → ShareDB broadcast after commit.
- **Open a shared view**: `/share/[shareId]` page → share-specific auth (view's `shareId` column, [schema.prisma](../../packages/db-main-prisma/prisma/postgres/schema.prisma#L347)) → filtered, permission-clamped reads ([permission.service.ts](../../apps/nestjs-backend/src/features/auth/permission.service.ts#L31-L41)).

## 5. One small safe change

Add a log line or tweak a string in a leaf component under [apps/nextjs-app/src/features/app](../../apps/nextjs-app/src/features/app), watch hot reload pick it up. Then revert. The point is proving your edit-run-verify loop works before you attempt a real ticket.

## 6. Teach-back (interview rehearsal)

Explain aloud, 3 minutes, no notes: *"When I edit a cell in Teable, what happens between my keystroke and my teammate seeing the new value?"* You should mention: contract validation, permission check, typecast, the physical-table write, dependency recalculation of computed fields, and the post-commit realtime broadcast. If you cannot, re-trace flow 1. This exact question shape ("walk me through a write path in a system you know") is a standard mid-level screen.

## What the fast path skips

Field conversion, undo/redo, attachments/storage adapters, the v2 rewrite and its outbox worker, plugins/dashboards, AI features, import/export, billing/enterprise hooks. The full curriculum covers the load-bearing ones.
