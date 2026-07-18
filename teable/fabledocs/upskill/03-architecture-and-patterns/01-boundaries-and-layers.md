# Boundaries and Layers

A **boundary** is a line where responsibility changes hands and assumptions must be re-checked. A **layer** is a boundary stacked horizontally: each layer owns certain decisions and must not make others. Interviewers probe this with "where would you put X?" questions; the skill is naming the owner.

## The v1 layer stack

```
HTTP (controller)      owns: routing, contract validation, permission declaration
  ↓
Service (feature)      owns: business rules, transactions, op generation
  ↓
Calculation services   owns: dependency graph, derived values
  ↓
BatchService / db-provider   owns: SQL dialect, physical-table writes, op persistence
  ↓
Prisma (meta) + knex (data)  owns: storage
```

Real example of clean layering: [record-open-api.controller.ts L138-L150](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L138-L150) contains zero business logic — decorators declare authz, pipes validate, service does the work. Compare with [record-update.service.ts L61-L180](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L61-L180): all orchestration, no HTTP types.

The dialect boundary: [db-provider](../../../apps/nestjs-backend/src/db-provider) isolates Postgres vs SQLite SQL ([db.provider.interface.ts](../../../apps/nestjs-backend/src/db-provider/db.provider.interface.ts) with [postgres.provider.ts](../../../apps/nestjs-backend/src/db-provider/postgres.provider.ts)). Services above it never write dialect-specific SQL. That's what makes the dual-DB support survivable.

## The v2 layer law (stricter, written down)

[packages/v2/core/src/ARCHITECTURE.md](../../../packages/v2/core/src/ARCHITECTURE.md) codifies: commands (write) / queries (read) / application services / domain / ports. Two rules worth quoting in interviews because they are *specific*:

1. "Command handlers … must not call other command handlers or re-dispatch commands through `ICommandBus`." — prevents hidden workflow spaghetti where commands trigger commands and no one can trace a write.
2. Repository post-persist work "stays inside the repository create/update/delete method. Application flows may only consume the returned aggregate and its domain events." — pins side-effect ownership to one place.

Ports ([packages/v2/core/src/ports](../../../packages/v2/core/src/ports)) are interfaces the core owns; adapters ([packages/v2/adapter-*](../../../packages/v2)) implement them. Direction of dependency: adapters depend on core, never the reverse. That inversion is the entire meaning of "hexagonal."

## Boundary leaks to study (and the smell that reveals them)

- **JSON-string columns** (`Field.options`, `View.filter` — [schema.prisma L196, L339](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L332-L345)): the DB layer abdicates shape enforcement; every reader re-parses. The boundary (parse/validate) is smeared across consumers. Smell: `JSON.parse` scattered in services.
- **CLS reads deep in services** ([permission.service.ts L71](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L70-L73)): request context tunnels *through* layers invisibly. Convenient; costs explicitness. Smell: a "pure" service that can't run without request context.
- **Controller reading CLS for routing decisions** (`cls.get('useV2')` in the controller): canary plumbing lives at the HTTP layer — defensible (routing is HTTP's job), but note the alternative (decide in a service facade) and why they didn't (the guard must run before the handler anyway).
- **The bridge services** (`RecordOpenApiV2Service`): translation layers between v1 HTTP contracts and v2 commands. Translation layers are *good* leaks — explicit, contained, deletable when migration completes.

## Transferable: how to find any repo's boundaries in 15 minutes

1. Find the DI wiring / module list ([app.module.ts](../../../apps/nestjs-backend/src/app.module.ts)) — modules ≈ intended ownership.
2. Grep imports that cross directions (UI importing DB types, domain importing HTTP types). Each is a leak or a deliberate bridge — decide which.
3. Find where validation happens for one route; ask "could a second caller bypass this?" If yes, validation is at the wrong layer.

## Drill

Ticket thought-experiment: "add a `POST /api/table/:tableId/record/:recordId/archive` endpoint." Write down which file owns each piece: route + contract (openapi package + controller), permission string, business rule (service), physical write (batch/db-provider), realtime notification (op broadcast), undo (operation class). Self-grade — Basic: 4 of 6 owners right. Solid: all 6. Strong: you also said what you'd *refuse* to put in the controller and why, and whether archive is an op or a status field (that's a data-model boundary question — see [02-data-model-and-persistence.md](02-data-model-and-persistence.md)).

## Interview angle

- "What is a clean architecture / hexagonal?" → describe v2's ports/adapters with the dependency direction, then *earn seniority* by contrasting v1's serviceable-but-looser layering and why full hexagon wasn't retrofitted onto v1 (cost vs payoff during migration). Cross-link: [08/04 system design](../08-interview-prep/04-system-design-from-this-repo.md).
- "Tell me about a boundary violation you've seen" → JSON-string columns story, with the hardening plan (parse-once at repository edge, typed accessors).
