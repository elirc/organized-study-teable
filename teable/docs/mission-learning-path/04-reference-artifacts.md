# Mission 25: Write the Docs That Don't Exist

**Tier:** Senior
**Time Estimate:** 120 minutes
**Goal:** Turn what you learned into workflow references that help the next engineer act safely.
**The Concept:** Documentation is a saved view over the codebase. It should help someone do work, not admire the schema.
**Design Intent Before You Read the Code:** Workflow docs should point to commands, paths, and review gates. They should not restate architecture without action.
**Find It In The Code:** Use the anchors below in each reference. They include setup (`README.md:133-159`), scripts (`package.json:16-33`), frontend runtime (`apps/nextjs-app/src/pages/_app.tsx:57-100`), base route (`apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:47-110`), backend bootstrap (`apps/nestjs-backend/src/bootstrap.ts:21-88`), table contract (`packages/openapi/src/table/create.ts:69-166`), create-table route (`apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`), v2 handler (`packages/v2/core/src/commands/CreateTableHandler.ts:75-229`), and schemas (`packages/db-main-prisma/prisma/postgres/schema.prisma:112-229`).
**The Aha Moment:** A useful doc reduces the next engineer's time-to-first-correct-change.
**Socratic Checkpoint:** 1. Does the doc tell me where to start? 2. Does it name files and line ranges? 3. Does it name a failure mode? 4. Does it tell me how to test? 5. Does it separate learning from workflow?
How to self-grade: Strong docs let a new engineer perform one concrete workflow without asking for hidden context.
**Connects To:** All missions; this is where training becomes team leverage.

## Doc 1: Junior Onboarding Checklist

- Read `README.md:113-159` and run the documented setup: `corepack enable`, `pnpm install`, `make switch-db-mode`, then `pnpm dev` from `apps/nestjs-backend`.
- Confirm Node/pnpm versions against `package.json:39-42`.
- Open backend entry files: `apps/nestjs-backend/src/index.ts:1-46`, `apps/nestjs-backend/src/bootstrap.ts:21-88`, and `apps/nestjs-backend/src/app.module.ts:62-150`.
- Open frontend entry files: `apps/nextjs-app/src/pages/_app.tsx:57-100`, `apps/nextjs-app/src/AppProviders.tsx:12-35`, and `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-110`.
- First PR checklist: identify contract file, UI file, backend route/service file, and test file before editing.
- Questions to ask: Which provider supplies this hook? Which guard protects this route? Which schema validates this input? Which database plane does this touch?

## Doc 2: Architecture Guide for New Engineers

Navigate by user flow:

1. UI route: base/table flow begins in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-110`.
2. Runtime providers: `BaseLayout` supplies app/session/base/base-node/table context in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`.
3. UI action: create-table menu builds a base-node request in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-79`.
4. Contract/client: table creation schema and axios client live in `packages/openapi/src/table/create.ts:69-166`.
5. Backend route: create-table route validates and chooses v2/legacy in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.
6. Domain/persistence: v2 command handler persists through ports in `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`.

## Doc 3: Code Review Checklist

- Contract: Did schemas/types change in `packages/openapi/src` or `packages/v2/contract-http/src`? Example: `packages/openapi/src/table/create.ts:69-166`.
- UI provider scope: Does the component run inside needed providers from `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`?
- Permissions: Does the route use `@Permissions`, and will `PermissionGuard` resolve the right resource from `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:31-48`?
- Defaults/invariants: Does create-table still apply `prepareCreateTableRo` in `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28`?
- v2 compatibility: Does a v2 path rebuild legacy response shape if the API still expects it, as in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:185-203`?
- Persistence: Does it touch metadata, dynamic data tables, or both? Compare `packages/db-main-prisma/prisma/postgres/schema.prisma:112-229` and `apps/nestjs-backend/src/features/table/table.service.ts:145-159`.
- Tests: Use frontend config `apps/nextjs-app/vitest.config.ts:27-40`, backend unit config `apps/nestjs-backend/vitest.config.ts:26-43`, or backend e2e config `apps/nestjs-backend/vitest-e2e.config.ts:39-60`.

## Doc 4: Debugging Playbook

Most likely failure modes:

- Page does not load: inspect SSR wrappers and base fetch in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:47-104`.
- Component lacks context: inspect provider scope in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`.
- API returns validation error: inspect schema in `packages/openapi/src/table/create.ts:69-108` and backend pipe in `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28`.
- Permission denied: inspect route decorators in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-155`, auth guard in `apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:17-68`, and permission guard in `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:21-129`.
- Table created but UI stale: inspect base-node presence submission in `apps/nestjs-backend/src/features/base-node/base-node.service.ts:459-464` and direct navigation in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:66-76`.
- Data exists but schema broken: inspect dynamic DDL in `apps/nestjs-backend/src/features/table/table.service.ts:145-159` or v2 schema lifecycle in `packages/v2/core/src/commands/CreateTableHandler.ts:124-221`.

## Doc 5: Change Playbook

Branch -> implement -> test -> review -> merge:

1. Branch from current worktree after checking `git status`.
2. Find the existing flow. For create table, start at `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-79`.
3. Change shared contracts first if the API shape changes. Legacy contract example: `packages/openapi/src/table/create.ts:69-166`.
4. Update backend route/service with validation and permissions. Example: `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.
5. If v2/core changes, keep domain logic in core and implementations behind ports. Example: `packages/v2/core/src/commands/CreateTableHandler.ts:47-73`.
6. Add or update tests. Use package scripts from `apps/nestjs-backend/package.json:16-31` or `apps/nextjs-app/package.json:17-24`.
7. Review for security boundaries: `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:36-62` and `apps/nextjs-app/src/pages/_app.tsx:81-88`.

## Doc 6: Senior Ownership Notes

Monitor:

- Metadata/data consistency around table creation: `apps/nestjs-backend/src/features/table/table.service.ts:155-177` and `packages/v2/core/src/commands/CreateTableHandler.ts:124-221`.
- v2 migration parity: `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:62-85` and `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:185-203`.
- Auth/permission correctness: `apps/nestjs-backend/src/features/auth/guard/auth.guard.ts:17-68` and `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:21-129`.
- Browser public env exposure: `apps/nextjs-app/src/pages/_app.tsx:81-88`.

Improve:

- Align v2 `exports.import` with source visibility. Current `import` points to dist in `packages/v2/core/package.json:11-18`.
- Add a documented local seed path beyond `make switch-db-mode` from `README.md:143-147`.
- Add base-node v2 create-table tests around `apps/nestjs-backend/src/features/base-node/base-node.service.ts:495-506`.

Leave alone unless there is a user-visible reason:

- The provider stack in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:90-119`; it is dense but central.
- The legacy compatibility route while v2 rollout is incomplete; the switch is explicit in `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.

## Doc 7: Interview Walkthrough

Practice answer:

"I worked in a pnpm monorepo where the frontend is a Next.js pages app and the backend is NestJS. The workspace layout is in `pnpm-workspace.yaml:1-5`. The frontend global app wrapper installs providers, analytics, Sentry user context, env injection, guide, and route progress in `apps/nextjs-app/src/pages/_app.tsx:57-100`. The main base route server-prefetches data and dispatches by resource type in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:47-104`. The backend bootstrap installs global filters, validation, helmet, body limits, Swagger, and CORS in `apps/nestjs-backend/src/bootstrap.ts:21-44`, while `AppModule` composes feature modules in `apps/nestjs-backend/src/app.module.ts:62-109`. For persistence, metadata lives in Prisma models like Base, TableMeta, and Field in `packages/db-main-prisma/prisma/postgres/schema.prisma:112-229`, while dynamic data tables are created through Knex/Prisma raw SQL in `apps/nestjs-backend/src/features/table/table.service.ts:145-159`. The newer v2 path uses contracts, commands, domain objects, ports, and adapters; create-table is executed through `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:10-55` and `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`."

Practice follow-up:

"If create table fails, I trace from the UI menu request (`apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-79`) to the base-node route (`apps/nestjs-backend/src/features/base-node/base-node.controller.ts:145-157`), then to resource creation (`apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-506`), then to v2 or legacy table creation (`apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`). I check defaults, permissions, v2 feature gating, persistence lifecycle, and response mapping."

