# Data Model and Persistence

## The split-brain design: meta schema + dynamic physical tables

Teable stores **metadata** in a fixed Prisma schema and **user data** in Postgres tables it creates at runtime:

- Meta: `Space → Base → TableMeta → Field/View` ([schema.prisma L45, L112, L134, L192, L332](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L45)). `TableMeta.dbTableName` names the physical table; `Field.dbFieldName` names its column; `Field.dbFieldType` its SQL type.
- Data: physical tables with system columns `__id`, `__version`, `__last_modified_time`, `__last_modified_by` (see the select in [batch.service.ts L231](../../../apps/nestjs-backend/src/features/calculation/batch.service.ts#L231)) and per-view row-order columns named `{ROW_ORDER_FIELD_PREFIX}_{viewId}` ([record.service.ts L772](../../../apps/nestjs-backend/src/features/record/record.service.ts#L770-L775)).

Why real columns instead of a JSONB blob or EAV (entity-attribute-value)? Real columns get real indexes, real types, and real SQL for filtering/sorting/aggregation — the product *is* a database UI, so query performance is the product. Cost: **runtime DDL**. Creating a field is `ALTER TABLE` ([db-provider/create-database-column-query](../../../apps/nestjs-backend/src/db-provider)); converting a field type may rewrite a column. Runtime DDL is why the Makefile pins `statement_cache_size=1` ([Makefile L46-L47](../../../Makefile#L46-L47)) — cached prepared statements break when column types change under them. This choice-and-scar pair is a top-tier interview story.

**Alternatives to be able to argue**: JSONB (schema-free, GIN indexes, weaker typing, harder aggregation), EAV (no DDL, terrible joins), one-table-per-tenant vs shared. Airtable-likes almost all choose dynamic DDL for the same reason Teable did.

## Transactions: `$tx` with CLS-scoped joining

[prisma.service.ts L109-L149](../../../packages/db-main-prisma/src/prisma.service.ts#L109-L149): `$tx(fn)` checks CLS for an existing transaction client; if present, **joins it**; otherwise opens one, stores the client in CLS, and runs `fn`. Every repository-ish call sites use `txClient()` ([L151-L160](../../../packages/db-main-prisma/src/prisma.service.ts#L151-L160)) which transparently returns the ambient tx or the base client.

This is the *ambient unit-of-work* pattern: services compose without passing a `tx` parameter, and nested `$tx` calls don't create nested transactions. Failure modes to name:
- Work scheduled outside the CLS chain (timers, queue handlers) silently runs **outside** the transaction — no error, just non-atomicity.
- Long transactions: everything inside `fn` holds row locks; the computed orchestration inside the update tx ([record-update.service.ts L86-L147](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L86-L147)) is bounded precisely because heavy recalculation is exported to the outbox.
- `afterTxCb` ([L97-L99, L145](../../../packages/db-main-prisma/src/prisma.service.ts#L97-L99)) fires post-commit — used by ShareDB broadcast ([share-db.service.ts L80](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L80-L100)). Post-commit hooks are at-most-once: crash between commit and callback loses the effect. Durable effects go in the outbox instead; ephemeral ones (broadcast, cache clear) may use the hook. **That effect-placement decision is the whole lesson of this file.**

## Optimistic concurrency on records

Every record write reads current `__version` per row ([batch.service.ts L104-L140](../../../apps/nestjs-backend/src/features/calculation/batch.service.ts#L104-L140)) and persists ops with `version` into the `ops` table, protected by `@@unique([collection, docId, version])` ([schema L361-L374](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L361-L374)). Two writers racing on one record: second insert violates the unique constraint → retry with transform (ShareDB semantics, `maxSubmitRetries: 3` in [share-db.service.ts L58-L63](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L58-L63)). No row is ever silently overwritten — the invariant is *the version chain has no gaps or duplicates*.

## Soft delete and Trash

Nearly every meta model carries `deletedTime` (e.g. Field [L221](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L219-L227), indexes like `@@index([tableId, deletedTime])`). Restorable deletion is staged through `Trash`/`TableTrash`/`RecordTrash` ([L645-L679](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L645-L679)). Consequences you must internalize: every query must filter `deletedTime: null` (a forgotten filter is a data-leak bug class), unique constraints must tolerate deleted duplicates, and hard-delete becomes a background concern.

## Migrations: how to change the schema safely here

1. Edit [template.prisma](../../../packages/db-main-prisma/prisma/template.prisma), then `make gen-prisma-schema` — never edit generated schemas directly.
2. `make db-migration` creates per-provider migrations; both Postgres **and** SQLite must work (CI matrix in [integration-tests.yml](../../../.github/workflows/integration-tests.yml)).
3. Expand-then-contract for anything touching live data: add nullable column → backfill → enforce → drop old. Real precedent to copy: the outbox evolution migrations ([20260104190000_add_outbox_seed_table_id](../../../packages/db-main-prisma/prisma/postgres/migrations), then [20260129203000_add_outbox_pending_unique_index](../../../packages/db-main-prisma/prisma/postgres/migrations), then [20260305000000_add_trace_data_and_nullable_steps_edges](../../../packages/db-main-prisma/prisma/postgres/migrations)) — three incremental, backward-compatible steps instead of one big rewrite.
4. Remember the second schema: *physical* tables aren't covered by Prisma migrations at all. Changes to system columns (`__version` etc.) need hand-rolled migration logic — ask "who migrates existing physical tables?" before touching them (*investigate*: find precedent before assuming).

## Drills

1. Write the SQL you believe runs when a user adds a "Number" field to an existing table with 1M rows. Then find the query builder under [db-provider/create-database-column-query](../../../apps/nestjs-backend/src/db-provider) and compare. Was your version locking?
2. Find three queries filtering `deletedTime` and one place Trash restores a record. What invariant must restore re-establish? (Row order columns, link FKs.)
3. Explain to a rubber duck why `$tx` inside `$tx` doesn't deadlock here.

Self-grade — Basic: split-brain design explained. Solid: `$tx` joining + post-commit vs outbox placement. Strong: you can design the expand/contract plan for renaming a system column and say who migrates physical tables.

## Interview angle

- "Design Airtable's storage" → the whole first section, with the EAV/JSONB contrast. ([08/04](../08-interview-prep/04-system-design-from-this-repo.md))
- "How do you run transactions across services?" → ambient UoW via CLS, with its silent-escape failure mode. ([08/03](../08-interview-prep/03-api-and-data-modeling-questions.md))
- "Optimistic vs pessimistic locking" → `__version` + unique op chain; bounded retries.
- "Zero-downtime migration" → the three outbox migrations as a worked expand/contract example.
