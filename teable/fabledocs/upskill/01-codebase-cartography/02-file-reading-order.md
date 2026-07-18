# File Reading Order

Thirty files, ordered so each one makes the next legible. Per file: why it matters, what to look for, what to ignore.

## Junior path (1–12): orient and follow one write

1. [README.md](../../../README.md) — product identity. Look for: feature list, deploy options. Ignore: badges, marketing.
2. [CONTRIBUTING.md](../../../CONTRIBUTING.md) — dev setup, `develop` base branch, port quirks (3000/3001). Ignore: release sections.
3. [package.json](../../../package.json) — workspace globs and `g:*` scripts. Look for: `g:test-e2e`, `g:typecheck`. Ignore: publish scripts.
4. [packages/db-main-prisma/prisma/postgres/schema.prisma](../../../packages/db-main-prisma/prisma/postgres/schema.prisma) — read models `Space`(L45), `Base`(L112), `TableMeta`(L134), `Field`(L192), `View`(L332), `Ops`(L361), `Reference`(L376), `Collaborator`(L465). Look for: soft-delete columns (`deletedTime`), `version` columns, JSON-as-string columns. Ignore: enterprise models on first pass.
5. [packages/openapi/src/record/update.ts](../../../packages/openapi/src/record/update.ts) — one contract file: Zod request schema + route. Transferable: contract-first APIs.
6. [apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts) — decorators tell the whole story: `@Permissions`, `ZodValidationPipe`, `@UseV2Feature`, `x-window-id` header (L138-L150).
7. [apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L61-L180) — the richest 120 lines in the repo: transaction, typecast, computed orchestration, link derivation, op composition, post-tx event.
8. [apps/nestjs-backend/src/features/record/typecast.validate.ts](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts) — how loose user input becomes typed cell values. Look for `convertUser` (L52-L76): coercion rules encoded as code.
9. [apps/nestjs-backend/src/zod.validation.pipe.ts](../../../apps/nestjs-backend/src/zod.validation.pipe.ts) — 30 seconds; how Zod errors become HTTP 400s.
10. [apps/nestjs-backend/src/features/auth/decorators/permissions.decorator.ts](../../../apps/nestjs-backend/src/features/auth/decorators/permissions.decorator.ts) — metadata only; the guard does the work.
11. [apps/nestjs-backend/src/features/auth/guard/permission.guard.ts](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts) — resourceId extraction and permission resolution. Look for `canActivate` (L466) and `resourcePermission` (L188).
12. [apps/nestjs-backend/test/record.e2e-spec.ts](../../../apps/nestjs-backend/test/record.e2e-spec.ts) — e2e specs are executable documentation; read test names before bodies.

## Mid path (13–22): cross-cutting machinery

13. [apps/nestjs-backend/src/features/auth/permission.service.ts](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L31-L116) — role resolution: max-level role across user + departments; share-link permission exclusions (L35-L41).
14. [packages/core/src](../../../packages/core/src) — skim exports: field cores, op builders, the `Action` permission strings like `record|update`.
15. [apps/nestjs-backend/src/share-db/share-db.service.ts](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L43-L100) — ShareDB server subclass; Redis pub/sub opt-in (L65-L74); post-commit broadcast via `bindAfterTransaction` (L80-L100).
16. [apps/nestjs-backend/src/share-db/share-db.adapter.ts](../../../apps/nestjs-backend/src/share-db/share-db.adapter.ts) — where OT ops meet Prisma; the `Ops` table's `@@unique([collection, docId, version])` is the OT invariant.
17. [apps/nestjs-backend/src/features/calculation/README.md](../../../apps/nestjs-backend/src/features/calculation/README.md) — original topological-sort design notes (Chinese).
18. [apps/nestjs-backend/src/features/calculation/reference.service.ts](../../../apps/nestjs-backend/src/features/calculation/reference.service.ts) — the `Reference` edge table drives recalculation order.
19. [apps/nestjs-backend/src/features/undo-redo/stack/undo-redo-stack.service.ts](../../../apps/nestjs-backend/src/features/undo-redo/stack/undo-redo-stack.service.ts#L19-L48) — per user+table+window undo stacks in cache with TTL.
20. [apps/nestjs-backend/src/features/attachments/attachments.controller.ts](../../../apps/nestjs-backend/src/features/attachments/attachments.controller.ts#L35-L88) — 3-phase upload: signature → upload/:token → notify/:token.
21. [apps/nestjs-backend/src/features/attachments/plugins/storage.ts](../../../apps/nestjs-backend/src/features/attachments/plugins/storage.ts#L19-L41) — adapter factory: local/minio/s3/aliyun behind one interface.
22. [packages/sdk/src/index.ts](../../../packages/sdk/src/index.ts) plus a skim of [packages/sdk/src/components/grid](../../../packages/sdk/src/components/grid) — the canvas-rendered grid; and [packages/sdk/src/hooks](../../../packages/sdk/src/hooks) for realtime data hooks.

## Senior path (23–30): the migration and its safety systems

23. [packages/v2/core/src/ARCHITECTURE.md](../../../packages/v2/core/src/ARCHITECTURE.md) — layering law for the rewrite.
24. [packages/v2/core/src/ports](../../../packages/v2/core/src/ports) — read filenames as a vocabulary lesson: `UnitOfWork`, `CommandBus`, `RealtimeEngine`, `ComputedUpdateDrainService`, `RecordWritePlugin`.
25. [apps/nestjs-backend/src/features/canary/guards/v2-feature.guard.ts](../../../apps/nestjs-backend/src/features/canary/guards/v2-feature.guard.ts) — how one request chooses v1 or v2.
26. [packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L330](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L330) — `ComputedUpdateOutbox` + `Seed` + `DeadLetter` + `PauseScope`: a full durable-job subsystem expressed as schema.
27. [packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts) — `FOR UPDATE SKIP LOCKED` polling worker, hybrid/external modes.
28. [packages/v2/e2e/src/computed-outbox-recovery.e2e.spec.ts](../../../packages/v2/e2e/src/computed-outbox-recovery.e2e.spec.ts) — they *test crash recovery*; read the scenarios.
29. [.github/workflows/integration-tests.yml](../../../.github/workflows/integration-tests.yml) — sharded e2e matrix across database types; what CI actually gates.
30. [Makefile](../../../Makefile) — docker orchestration, db-mode switching; note the `statement_cache_size=1` comment (L47) — a scar from runtime DDL meeting prepared statements.

## How to read each file

For every file, answer in writing: (1) what is its single responsibility, (2) what does it import that surprises you, (3) what invariant does it protect, (4) what test covers it. If you can't answer (3), you haven't finished reading.
