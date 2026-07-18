# Architectural Cartographer

This suite is a top-down architecture onboarding guide for Teable. It teaches the codebase as a living system: a Next.js app served by a NestJS backend, a typed OpenAPI/SDK layer, Prisma-managed metadata, dynamic Postgres data tables, and a newer v2 domain/command layer. The stack shape is visible in the workspace scripts and dependencies in `package.json:1-42`, the frontend app scripts and dependencies in `apps/nextjs-app/package.json:1-190`, and the backend scripts and dependencies in `apps/nestjs-backend/package.json:1-214`.

Use the files in this order:

1. `00-reading-map.md` - build a mental map before touching implementation.
2. `01-junior-engineer.md` - learn folders, entry points, basic React and Nest patterns.
3. `02-mid-level-engineer.md` - trace state, contracts, routing, API boundaries, and full-stack feature flow.
4. `03-senior-engineer.md` - critique the system, assess risk, and practice ownership-level review.
5. `04-reference-suite.md` - keep as a permanent reference while building and reviewing changes.

Every codebase claim in this suite includes a file and line range. When a checkpoint asks you to explain something, answer in your own words, then compare against the self-grading section immediately below it. The goal is not memorization; it is developing the habit of proving your understanding from code.

The main feature trace in this suite is "create a table inside a base." It starts in the UI resource menu at `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-79`, passes through the base-node API path at `apps/nestjs-backend/src/features/base-node/base-node.controller.ts:145-157`, routes into legacy or v2 table creation at `apps/nestjs-backend/src/features/base-node/base-node.service.ts:495-506`, and reaches the v2 command handler at `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`.

