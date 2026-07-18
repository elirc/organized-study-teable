# Type System and Contracts

## Zod-first contracts: one schema, three artifacts

The repo's central typing idea: define the API in Zod once ([packages/openapi/src](../../../packages/openapi/src)), then derive (1) runtime validation ([zod.validation.pipe.ts](../../../apps/nestjs-backend/src/zod.validation.pipe.ts)), (2) static types via `z.infer` (the `IUpdateRecordRo` types imported in [record-open-api.controller.ts L33-L52](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L19-L52)), and (3) a generated OpenAPI spec ([scripts/generate-openapi-types.mjs](../../../scripts/generate-openapi-types.mjs), [generate.schema.ts](../../../packages/openapi/src/generate.schema.ts)).

Why this matters (the interview version): TypeScript types are erased at runtime. Any boundary where data enters the process — HTTP body, webhook, file, env — needs *runtime* validation that provably matches the static type. Zod's `z.infer` makes the runtime check the source of the static type, eliminating drift by construction. The alternative worlds: hand-written interfaces + ad-hoc `if` checks (drift), or codegen from a spec (build-step overhead, spec is source of truth instead of code).

Study one contract file end to end: [packages/openapi/src/record/update.ts](../../../packages/openapi/src/record/update.ts) — schema, route constant, registered route metadata. Then find its consumers on both sides (controller pipe; SDK/api client).

## Naming conventions that carry meaning

`*Ro` = request object, `*Vo` = view (response) object — see the import block of [record-open-api.controller.ts L33-L52](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L33-L52). Learn a codebase's suffix grammar early; it tells you data direction at a glance.

## Discriminated unions as the domain backbone

Field types are the repo's biggest union: each `type` (singleLineText, number, link, formula, …) has its own options schema, cell value type, and class in [packages/core](../../../packages/core/src) (field cores) with DTO subclasses in [features/field/model/field-dto](../../../apps/nestjs-backend/src/features/field/model/field-dto). Narrowing on `field.type` unlocks the correct options shape.

```ts
// Illustrative fake code: not from this repo — the shape of the idea
type Field =
  | { type: 'number'; options: { precision: number } }
  | { type: 'link';   options: { foreignTableId: string; relationship: 'many' | 'one' } };

function describe(f: Field) {
  if (f.type === 'link') return f.options.foreignTableId; // narrowed — no cast
  return f.options.precision;
}
```

Failure mode to recognize: storing the options as a JSON *string* in Prisma ([Field.options, schema L196](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L192-L229)) means the DB does not enforce the union — every read re-parses and re-trusts. The type boundary is the parse site; grep for where `options` is `JSON.parse`d and validated (or not — *investigate*).

## `unknown` vs `any` discipline

Good example in-product: [share-db.service.ts L25-L41](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L25-L41) — `hasClientStream(agent: unknown)` narrows step by step with `typeof`/`in` checks instead of casting. That's the pattern for data from libraries with weak types (ShareDB's agent is effectively untyped).

Also study [typecast.validate.ts convertUser L52-L76](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts#L52-L76): user input arrives as `unknown`-ish shapes (string, array, object) and is *coerced* through explicit structural checks. Typecasting user data is a product feature here, so the coercion rules are business logic, not plumbing.

## Generics where they earn their keep

- `ClsService<IClsStore>` ([types/cls.ts](../../../apps/nestjs-backend/src/types/cls.ts)) — one interface types every cross-cutting context read; without it CLS would be a stringly-typed grab bag.
- v2's ports are generic contracts (e.g. [CommandBus.ts](../../../packages/v2/core/src/ports/CommandBus.ts) and its `CommandBus.typecheck.ts` neighbor — a compile-time test file pattern worth stealing: assert types with `expectTypeOf`-style checks, no runtime).

## Sharp edges in this repo

- Prisma returns `string | null` for JSON-string columns; every consumer must parse + validate. Boundary discipline varies by feature (*investigate* per feature before trusting).
- Two Prisma schemas (postgres/sqlite) generated from one template — type parity is maintained by generation ([template.prisma](../../../packages/db-main-prisma/prisma/template.prisma)), not by hand. Edit the template or drift begins.
- `satisfies` appears sparsely (repo predates broad adoption); know it anyway: it validates against a type *without widening* — ideal for config maps.

## Drills

1. Pick `createRecordsRoSchema` ([packages/openapi/src/record/create.ts](../../../packages/openapi/src/record/create.ts)). Write down: which fields are optional, what `fieldKeyType` does, and what invalid payload would 400. Then find the controller that binds it.
2. In [typecast.validate.ts](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts), list the input shapes `convertUser` accepts and what each becomes. What surprising coercion could a user hit? (Array of names joined by commas.)
3. Write a compile-time-only test file (in scratch, not the repo) asserting `z.infer<typeof updateRecordRoSchema>` is assignable to the controller parameter type.

Self-grade — Basic: schema fields listed correctly. Solid: you can explain runtime-vs-static boundary in one paragraph. Strong: you identified an unvalidated JSON-string parse site and how you'd harden it.

## Interview angle

- "How do you keep API types in sync between client and server?" → Zod single-source with `z.infer`; contrast with codegen. ([08/03 Q-cards](../08-interview-prep/03-api-and-data-modeling-questions.md))
- "`unknown` vs `any`?" → `hasClientStream` as a worked example.
- "Discriminated unions?" → field types; narrowing on `type`.
- "Where does TypeScript *not* protect you?" → runtime boundaries; JSON-string columns here.
