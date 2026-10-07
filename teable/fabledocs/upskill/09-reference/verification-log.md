# Verification Log

What was inspected while authoring this curriculum, when, and what remains unverified. Kept running during authoring, not reconstructed at the end. Authoring date: **2026-07-11**.

## Method and environment

- Read files directly from the working tree at `03 Master Projects/mastertea/teable`. No `pnpm install`, no build, no test run, no app launch. Therefore **all runtime commands are labeled __inferred__**, not verified.
- Repo has no git commit history (fresh clone, empty history) — could not use `git log` for provenance.
- Line-number anchors were confirmed by reading the file at authoring time. Line numbers drift; re-open before trusting.

## Inspected and confirmed (with what was read)

| Area | Files read | Confidence |
| --- | --- | --- |
| Monorepo layout | [package.json](../../../package.json), workspace dirs under apps/packages/packages/v2/plugins | High |
| Backend module graph | [app.module.ts](../../../apps/nestjs-backend/src/app.module.ts) imports, [features/](../../../apps/nestjs-backend/src/features) listing | High |
| Record write path | [record-open-api.controller.ts L72-150](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L72-L150), [record-update.service.ts L61-180](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L61-L180) | High |
| Permissions | [permission.guard.ts L180-320](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts), [permission.service.ts L1-120](../../../apps/nestjs-backend/src/features/auth/permission.service.ts) | High |
| Realtime/ShareDB | [share-db.service.ts L1-130](../../../apps/nestjs-backend/src/share-db/share-db.service.ts), directory listing | High |
| Schema / data model | [schema.prisma](../../../packages/db-main-prisma/prisma/postgres/schema.prisma) models L45-971 (read L190-390 in detail; model list confirmed) | High for read ranges |
| Transaction service | [prisma.service.ts L95-164](../../../packages/db-main-prisma/src/prisma.service.ts) | High |
| Outbox subsystem | schema L231-330, [ComputedUpdatePollingService.ts L1-120](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts), migration filenames | High for what was read |
| Typecast | [typecast.validate.ts L1-80](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts) | High |
| Attachments/storage | [attachments.controller.ts](../../../apps/nestjs-backend/src/features/attachments/attachments.controller.ts) grep, [storage.ts](../../../apps/nestjs-backend/src/features/attachments/plugins/storage.ts) grep, plugin dir | Medium (grep + partial read) |
| Share boundary | [share.controller.ts](../../../apps/nestjs-backend/src/features/share/share.controller.ts) grep L58-152, dir listing | Medium (grep, not full read) |
| Undo/redo | [undo-redo-stack.service.ts L1-48](../../../apps/nestjs-backend/src/features/undo-redo/stack/undo-redo-stack.service.ts), operations dir | High for read range |
| Test infra | [record.e2e-spec.ts L1-40](../../../apps/nestjs-backend/test/record.e2e-spec.ts), [init-app.ts](../../../apps/nestjs-backend/test/utils/init-app.ts) exports + L163-202, [wait.ts](../../../apps/nestjs-backend/test/utils/wait.ts), [event-promise.ts](../../../apps/nestjs-backend/test/utils/event-promise.ts) | High |
| CI | [unit-tests.yml](../../../.github/workflows/unit-tests.yml), [integration-tests.yml](../../../.github/workflows/integration-tests.yml) headers, workflow file list | High |
| Build/tooling | [Makefile L1-60, L120-268 (targets)](../../../Makefile), [CONTRIBUTING.md](../../../CONTRIBUTING.md), app package.json scripts | High |
| Frontend | dir listings (pages, features, sdk hooks/context/components), [use-connection.ts](../../../packages/sdk/src/hooks/use-connection.ts) grep; verified `use-is-hydrated.ts`, `use-deep-compare-memoize.ts`, `use-record-operations.ts` exist | Medium (mostly structural) |
| Pagination schema | [get-list.ts L188-213](../../../packages/openapi/src/record/get-list.ts) (skip/take, max page size) | High |
| Prisma scripts | [db-main-prisma/package.json L36-46](../../../packages/db-main-prisma/package.json) | High |
| v2 core | [ARCHITECTURE.md](../../../packages/v2/core/src/ARCHITECTURE.md), ports/application dir listings | Medium |

## Anchor spot-checks performed

Confirmed these paths/lines exist as cited: `get-max-level-role.ts`, `utils/timing.ts`, `get-list.ts`, `field/open-api/field-open-api.controller.ts`, `use-record-operations.ts`, `use-is-hydrated.ts`, `use-instances/useInstances.ts`, storage plugin files, undo-redo operations files, computed services files.

## NOT verified (treat as inferred / investigate)

- Any command execution (dev/build/test/migrate) — none were run.
- Exact runtime behavior of the outbox worker (claim query text, backoff constants beyond config defaults) — read config + doc-comments, not the full drain SQL.
- Whether the share aggregation/group/count endpoints apply the view column clamp (**risk R7**) — hypothesis only; requires reading share.service.ts fully + a test.
- SSRF protections on import/integration URL fetches (**R9**) — not traced.
- Rate limiting coverage on share-password/login (**R10**) — turnstile exists; enforcement not confirmed.
- SQL identifier-injection invariant (**R8**) — that `dbFieldName`/`dbTableName` are always server-generated was inferred, not traced to assignment.
- Field-conversion DDL specifics and cycle-rejection in the reference graph — noted as investigate.
- XSS sanitization in markdown rendering — not inspected.
- Frontend component internals — mostly structural (directory + export level), not line-by-line.
- Deep read of `packages/core` (field cores, op builders) — referenced structurally.
- SQLite schema parity details — inferred from the template/generation setup.

## Uncertainties flagged inline

Every claim not fully confirmed is marked *investigate* or *possible risk* in the relevant file, and risks are collected in [risk-register.md](risk-register.md) with confidence levels. The Chinese-language design notes in [calculation/README.md](../../../apps/nestjs-backend/src/features/calculation/README.md) were read for intent; a careful translation is recommended before relying on specifics.

## Areas not covered by the curriculum (scope choices)

AI/chat features, plugins/dashboards internals, billing/enterprise hooks, import/export internals, i18n mechanics, the electron app, and most of `packages/v2`'s adapter set beyond the outbox worker. These were sampled for the system map but not turned into full teaching modules — the curriculum rotates across the load-bearing flows instead (record write, auth, realtime, attachments, outbox, share, undo).

## Suggested first re-verification for a maintainer

1. Confirm R7 (share projection) with a targeted test — highest value.
2. Re-run the anchor line numbers after any refactor (a script diffing `path#Lx-Ly` against current files would keep this curriculum honest).
3. Execute the command cheatsheet once and flip verified/inferred labels accordingly.
