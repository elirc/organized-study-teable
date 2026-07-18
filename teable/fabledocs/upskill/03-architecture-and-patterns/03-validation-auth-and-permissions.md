# Validation, Auth, and Permissions

The most interview-relevant module: every mid-level loop probes authz, and this repo has a rich, multi-layer model with real edge cases.

## Four validation layers (know which catches what)

1. **Contract (shape)** — Zod schemas at the pipe: [zod.validation.pipe.ts](../../../apps/nestjs-backend/src/zod.validation.pipe.ts) bound per route (`ZodValidationPipe(updateRecordRoSchema)`). Catches: wrong types, missing fields, malformed payloads → 400.
2. **Normalization** — `TqlPipe`, `FieldKeyPipe` ([record-open-api.controller.ts L119](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L114-L126)) transform query language and field-key modes before the handler.
3. **Domain typecast** — [typecast.validate.ts](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts): coerces cell values against each Field's real type/options (a string "5" into a number, an email into a user reference). This is *business* validation, not shape validation.
4. **Authorization** — guards (below), enforced independently of all the above.

Transferable rule: **shape validation ≠ authorization ≠ business-rule validation.** A payload can be perfectly shaped, from an authenticated user, and still be a business violation (linking to a record in a table you can't see). Interviewers love watching whether you conflate these.

## Authentication vs authorization

- **Authn** — who are you: passport strategies (local/JWT/API-key/OAuth) in [features/auth/strategies](../../../apps/nestjs-backend/src/features/auth/strategies); session via express-session ([features/auth/session](../../../apps/nestjs-backend/src/features/auth/session)); identity lands in CLS (`cls.get('user.id')`).
- **Authz** — what may you do: [permission.guard.ts](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts) + [permission.service.ts](../../../apps/nestjs-backend/src/features/auth/permission.service.ts).

## How authorization actually resolves (read the guard)

`permissionCheck` ([permission.guard.ts L240-L282](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts#L240-L282)) is a decision tree:

1. Read required `Action[]` from `@Permissions(...)` metadata (handler overrides class).
2. Extract `resourceId` from the route params (or a default). **This is the IDOR-critical step** — the permission is checked against the resource *in the URL*.
3. Special cases first: access-token pre-check (a token may only hit permission-gated or token-flagged routes, L246-L254), instance/admin actions (L260-L265), space-create/read, base-read-all.
4. Otherwise `resourcePermission(resourceId, permissions)` → `permissionService.validPermissions(...)` → compares required actions against the caller's actions on that resource, honoring access-token scopes (L200-L207). Result cached in CLS for downstream reads.

Role resolution ([permission.service.ts L60-L116](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L60-L116)): collaborators are matched by user **and department** ids; the effective role is the *max* across memberships (`getMaxLevelRole`). Roles expand to `Action` sets via `getPermissions` in [packages/core](../../../packages/core/src).

## Tenant / resource isolation and IDOR

IDOR (Insecure Direct Object Reference) = accessing another tenant's object by changing an id, because the server trusts the id without checking ownership. Teable's defense is structural: the guard resolves permissions against the route's `resourceId` before the handler runs, and services generally scope queries to that resource. But the strength is only as good as (a) every mutating route carrying the right `@Permissions`, and (b) `getResourceId` inferring the *correct* resource for nested routes.

Review checklist you can carry to any repo:
- Every state-changing route has an authorization decorator/guard — grep for controllers *missing* `@Permissions`.
- The authorized resource equals the resource actually mutated (not a parent the user happens to own).
- List/aggregation endpoints filter by tenant, not just detail endpoints (aggregations are a classic leak — see the share flow).

*Investigate*, don't accuse: pick two mutating record/field routes and confirm the permission target matches the mutated resource. Log findings in [09-reference/verification-log.md](../09-reference/verification-log.md).

## The share boundary and privilege-escalation deny-list

Anonymous share access reuses the same guard but adds hard limits: `SHARE_EXCLUDED_PERMISSIONS` ([permission.service.ts L31-L41](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L31-L41)) can *never* be granted through a share, even when `allowEdit` is on — blocking re-sharing, email invites, reading collaborator emails, and integrations. This is defense-in-depth: assume the role clamp is wrong, and still deny escalation. Base-share password flow adds a token check ([permission.guard.ts L180-L186](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts#L178-L186), `tryBaseSharePermissionCheck` L292+).

## Access tokens

Personal API tokens ([AccessToken model L535](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L535)) carry scopes and resource lists. The guard treats them as *more* restrictive than a session: a token with no matching permission metadata is rejected unless the route is explicitly token-accessible (L246-L254). Principle: tokens are least-privilege by default; sessions inherit full role.

## Drills

1. Trace `@Permissions('record|update')` on the PATCH route to the exact comparison in `permissionService.validPermissions`. Where does the role→actions expansion happen?
2. Find one route with `@AllowAnonymous()` and confirm what still protects it. (Per-route permissions + share exclusions.)
3. Design an IDOR test: create two spaces with different owners, attempt cross-space record read/update via id swap, assert 403. Which existing e2e spec is closest? (Look in [apps/nestjs-backend/test](../../../apps/nestjs-backend/test) for collaboration/permission specs.)

Self-grade — Basic: authn vs authz separated; guard located. Solid: you can walk the decision tree and explain resourceId's IDOR role. Strong: you can name three leak classes (missing decorator, wrong resource target, unfiltered aggregation) and write a test for one.

## Interview angle

- "What is IDOR and how do you prevent it?" → resourceId-scoped guard, the two conditions its safety depends on. ([08/03](../08-interview-prep/03-api-and-data-modeling-questions.md), [08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md))
- "Design permissions for a multi-tenant SaaS" → role→action expansion, max-role across memberships, department principals, token least-privilege. ([08/04](../08-interview-prep/04-system-design-from-this-repo.md))
- "How do you safely expose public/shareable data?" → scoped token + server-side projection + escalation deny-list.
