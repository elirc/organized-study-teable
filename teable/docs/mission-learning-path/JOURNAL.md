# Mission Learning Path Journal

## Mission Design Rationale

The missions move from heartbeat to ownership. First you learn how the app starts, where folders live, how contracts are typed, and how a component is built. Then you trace state, hooks, effects, API contracts, middleware, and a full create-table flow. Finally you practice senior skills: architecture inference, bug prediction, performance/security review, missing tests, and git-history reasoning.

The code paths were chosen because they cover the most central product loop: loading a base and creating a table. The base route is the main navigation spine (`apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-110`), the layout is the provider shell (`apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:78-123`), the create-table UI is concrete (`apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-79`), and the backend path crosses Nest, auth, validation, legacy/v2 routing, domain commands, metadata, and data persistence (`apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`, `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`).

## Ordering Logic

Missions 1-8 build reading muscles: entry points, folders, TypeScript, React, routes, props, data, and navigation. Missions 9-17 build tracing muscles: state homes, custom hooks, side effects, contracts, middleware, full-stack flow, diff reading, composition, and hidden TypeScript work. Missions 18-24 build judgment: infer decisions, find bugs, design tests, audit performance/security, and read evolution from commits.

## Skill By Tier

- Junior: learn to locate code, understand one function/component/controller at a time, and describe the path with evidence.
- Mid-Level: learn to connect layers, compare contracts, and identify how a local change affects other code.
- Senior: learn to distrust happy paths, assess boundaries, and create improvement plans grounded in risk.

## What A Senior Would Do Differently

At every checkpoint, a senior asks: "What boundary is this protecting?" For example, `prepareCreateTableRo` protects default table shape and primary-field validity (`apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28`), `SessionCsrfMiddleware` protects unsafe session requests (`apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:36-62`), and `CreateTableHandler` protects the meta/data consistency boundary (`packages/v2/core/src/commands/CreateTableHandler.ts:124-221`).

