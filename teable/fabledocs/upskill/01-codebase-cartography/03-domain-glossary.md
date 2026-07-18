# Domain Glossary

Product and code nouns, each with a home in the code. Interview note: being able to define a system's nouns precisely is how you signal you actually worked in it.

| Term | Meaning | Where in code |
| --- | --- | --- |
| **Space** | Top-level workspace; unit of membership and billing | [schema.prisma L45](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L45); [features/space](../../../apps/nestjs-backend/src/features/space) |
| **Base** | A database inside a space; contains tables | [schema.prisma L112](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L112); [features/base](../../../apps/nestjs-backend/src/features/base) |
| **Table / TableMeta** | Metadata row for a user table. The *data* lives in a separate physical Postgres table (`dbTableName`) | [schema.prisma L134](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L134) |
| **Field** | A column definition: type, options (JSON string), `dbFieldName` (physical column), computed flags | [schema.prisma L192-L229](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L192-L229); models in [packages/core](../../../packages/core/src) |
| **Record** | A row in the physical table. No Prisma model — accessed via query builder | [features/record/record.service.ts](../../../apps/nestjs-backend/src/features/record/record.service.ts) |
| **Cell value** | Typed value in record×field; `cellValueType` + `isMultipleCellValue` on Field decide its shape | [typecast.validate.ts](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts) |
| **View** | Saved configuration of a table: filter/sort/group/columnMeta; grid, kanban, form, etc. | [schema.prisma L332-L359](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L332-L359); [features/view](../../../apps/nestjs-backend/src/features/view) |
| **Op** | ShareDB operational-transformation operation; the unit of realtime change. Versioned per doc | [schema.prisma L361-L374](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L361-L374) (`@@unique([collection, docId, version])`) |
| **Reference** | Directed edge `fromFieldId → toFieldId` in the computed-field dependency graph | [schema.prisma L376-L386](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L376-L386); [calculation/reference.service.ts](../../../apps/nestjs-backend/src/features/calculation/reference.service.ts) |
| **Link field** | Field referencing records in another table; maintains foreign keys and symmetric field | [features/calculation/link.service.ts](../../../apps/nestjs-backend/src/features/calculation/link.service.ts) |
| **Lookup / Rollup / Formula** | Computed fields deriving values through links or expressions; `isComputed`, `isLookup`, `lookupLinkedFieldId` on Field | [schema.prisma L208-L215](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L208-L215); [packages/formula](../../../packages/formula) |
| **Collaborator** | Principal (user or department) × resource (space or base) × role | [schema.prisma L465](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L465); [permission.service.ts](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L60-L116) |
| **Role / Action** | Roles (owner/creator/editor/commenter/viewer) map to `Action` strings like `record|update` | `getPermissions` in [packages/core](../../../packages/core/src); consumed at [permission.guard.ts](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts) |
| **Share** | Anonymous, link-scoped read (optionally edit) of a single view; `shareId`/`shareMeta` on View | [schema.prisma L346-L348](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L346-L348); [features/share](../../../apps/nestjs-backend/src/features/share); pages at [share/[shareId]](../../../apps/nextjs-app/src/pages/share) |
| **Access token** | Personal API token with scopes + resource lists | [schema.prisma L535](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L535); [features/access-token](../../../apps/nestjs-backend/src/features/access-token) |
| **windowId** | Client-window identity sent as `x-window-id` header; keys the undo/redo stacks | [record-open-api.controller.ts L145](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L145); [undo-redo-stack.service.ts L19-L25](../../../apps/nestjs-backend/src/features/undo-redo/stack/undo-redo-stack.service.ts#L19-L25) |
| **Canary / UseV2Feature** | Per-space, per-feature routing decision between v1 and v2 implementations | [features/canary](../../../apps/nestjs-backend/src/features/canary); guard doc-comment explains the flow |
| **Outbox (computed update)** | Durable queue of recalculation jobs with retries, locks, dead-letter, pause scopes | [schema.prisma L231-L330](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L330) |
| **Base node** | Hierarchical node tree inside a base (folders, tables, dashboards…) | [schema.prisma L918-L952](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L918); [features/base-node](../../../apps/nestjs-backend/src/features/base-node) |
| **Trash** | Soft-delete staging for spaces/bases/tables/records with restore | [schema.prisma L645-L679](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L645-L679); [features/trash](../../../apps/nestjs-backend/src/features/trash) |
| **Plugin / Dashboard / Panel** | Embedded mini-apps (charts etc.) with their own OAuth-ish install lifecycle | [features/plugin](../../../apps/nestjs-backend/src/features/plugin), [plugins/](../../../plugins) |

## Confusing pairs

- **Table vs TableMeta vs physical table**: `TableMeta` is the Prisma model (metadata). "The table" users see is rows in a *dynamically created* Postgres table whose name is stored in `dbTableName`. Grep tip: record queries are built with knex in [features/record](../../../apps/nestjs-backend/src/features/record), not Prisma.
- **Field vs column**: Field is the domain object; `dbFieldName` is the physical column it maps to. Field conversion may require DDL (`ALTER TABLE`), which is why the Makefile pins `statement_cache_size=1` ([Makefile L46-L47](../../../Makefile#L46-L47)).
- **openapi (package) vs OpenAPI (spec)**: [packages/openapi](../../../packages/openapi/src) is Zod-first route contracts *from which* an OpenAPI spec is generated — not a hand-written spec.
- **v2 (packages/v2) vs V2 record service**: `RecordOpenApiV2Service` in the backend is the *bridge* that calls into `packages/v2` when the canary says so.
- **Op vs Operation (undo-redo)**: ShareDB ops are OT deltas; undo-redo "operations" ([undo-redo/operations](../../../apps/nestjs-backend/src/features/undo-redo/operations)) are higher-level reversible actions built on top.

## Drill

Close this file. Write one sentence each for: Op, Reference, windowId, canary, outbox. Basic: definitions. Solid: definitions + where they live. Strong: you can also say *why each exists* (e.g., "Reference exists so recalculation can topologically order dependent fields instead of recomputing everything").
