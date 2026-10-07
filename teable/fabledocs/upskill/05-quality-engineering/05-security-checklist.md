# Security Checklist

Each threat mapped to real code, then a pre-merge checklist. Security questions dominate mid-level authz rounds; being able to point at *mechanisms* (not slogans) is the signal.

## Threat map

| Threat | Definition | This repo's defense | Anchor |
| --- | --- | --- | --- |
| **Authorization / IDOR** | accessing another tenant's object via id | permission guard resolves actions against the route's resourceId before the handler | [permission.guard.ts L240-282](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts#L240-L282) |
| **Privilege escalation via share** | anonymous link gaining more than intended | `SHARE_EXCLUDED_PERMISSIONS` deny-list | [permission.service.ts L31-41](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L31-L41) |
| **Input validation** | malformed/oversized payloads | Zod pipe per route + global `ValidationPipe`; 50mb body cap | [zod.validation.pipe.ts](../../../apps/nestjs-backend/src/zod.validation.pipe.ts), [bootstrap.ts L25-32](../../../apps/nestjs-backend/src/bootstrap.ts#L25-L32) |
| **XSS** | injected script in rendered content | React escaping by default; risk lives in any `dangerouslySetInnerHTML` / markdown rendering | grep the SDK ([markdown-editor](../../../packages/sdk/src/components/markdown-editor)) — *investigate* sanitization |
| **CSRF** | forged state-changing request using cookies | session CSRF middleware | [session-csrf.middleware.ts](../../../apps/nestjs-backend/src/middleware/session-csrf.middleware.ts) |
| **CORS** | cross-origin API abuse | CORS gated by config | [bootstrap.ts L41-43](../../../apps/nestjs-backend/src/bootstrap.ts#L41-L43) |
| **Security headers** | clickjacking, MIME sniffing | `helmet()` (HSTS delegated to WAF) | [bootstrap.ts L28-30](../../../apps/nestjs-backend/src/bootstrap.ts#L28-L30) |
| **SSRF** | server fetching attacker-chosen URLs | relevant for imports/webhooks/attachment-from-URL | guarded for attachments ([attachments.service.ts#L446-L449](../../../apps/nestjs-backend/src/features/attachments/attachments.service.ts#L446-L449) via `getSsrfSafeAgents`); **unguarded** for import ([import.class.ts#L238-L245](../../../apps/nestjs-backend/src/features/import/open-api/import.class.ts#L238-L245) — plain `fetch`), see [risk R9](../09-reference/risk-register.md) |
| **Injection (SQL)** | untrusted input in SQL | knex/Prisma parameterization; dynamic *identifiers* (table/column names) are the risk, not values | [db-provider](../../../apps/nestjs-backend/src/db-provider) |
| **Secrets** | leaked credentials | env-based config, `.env.*.local` gitignored; no secrets in schema | [CONTRIBUTING.md L28-33](../../../CONTRIBUTING.md#L28-L33) |
| **Auth tokens** | over-broad API tokens | scoped access tokens, least-privilege by default | [AccessToken L535](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L535), [permission.guard.ts L246-254](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts#L246-L254) |
| **File uploads** | malicious/oversized files, path traversal | 3-phase presigned flow; storage adapter; path handling in local provider | [attachments.controller.ts L35-88](../../../apps/nestjs-backend/src/features/attachments/attachments.controller.ts#L35-L88), [plugins/local.ts](../../../apps/nestjs-backend/src/features/attachments/plugins/local.ts) |
| **Rate limiting** | brute force, abuse | *investigate*: turnstile exists ([auth/turnstile](../../../apps/nestjs-backend/src/features/auth/turnstile)); confirm rate limits on share-password and login | — |
| **Open redirect** | attacker-controlled redirect target | check OAuth callback + invite redirects | [features/oauth](../../../apps/nestjs-backend/src/features/oauth) — *investigate* |

## The two highest-value areas here

1. **IDOR is structural** — its safety rests on every mutating route carrying the correct `@Permissions` and `getResourceId` returning the mutated resource. The best security work you can do in this repo is a systematic audit: list every controller method, confirm the decorator and the resource target. See [03/03](../03-architecture-and-patterns/03-validation-auth-and-permissions.md).
2. **The share boundary** — anonymous access with server-side projection. Risk R7 (hidden-column leak via aggregation) is the concrete thing to test: does *every* share response path apply the view clamp, or only record reads?

## SQL identifier injection (the subtle one)

Values are parameterized, but Teable builds SQL with *dynamic identifiers* — physical table/column names from user-defined fields ([db-provider](../../../apps/nestjs-backend/src/db-provider)). Identifiers can't be bound as parameters; they must be validated/quoted. The mitigation is that `dbFieldName`/`dbTableName` are *server-generated*, not user-supplied — users name the field, the server derives the safe physical name. Confirm that invariant holds before trusting it (*investigate* where `dbFieldName` is assigned).

## Pre-merge security checklist

- [ ] Every new state-changing route has `@Permissions` (or a deliberate, justified `@AllowAnonymous` + per-route clamp).
- [ ] The authorized resource equals the resource actually read/written.
- [ ] List/aggregation/export endpoints filter by tenant, not just detail endpoints.
- [ ] New share/public endpoints apply the view projection to *every* response shape.
- [ ] User input validated by a Zod schema; no `as any` bypasses.
- [ ] No secrets in code, tests, logs, or fixtures.
- [ ] External-URL fetches (import/webhook/attachment-from-URL) validate the target against an allow-list / block private IPs (SSRF).
- [ ] Any `dangerouslySetInnerHTML` / rendered markdown is sanitized.
- [ ] New tokens/scopes are least-privilege; added to the share deny-list if they could escalate.
- [ ] Soft-deleted rows excluded from queries (a leak vector too).

## Drill

Run the IDOR audit on the record controller: for each method, write down the permission string and the resource it targets, and whether an id-swap could reach another tenant. Produce one finding for [09-reference/risk-register.md](../09-reference/risk-register.md). Self-grade — Strong: you found either a genuinely solid pattern worth citing in an interview *or* a real gap with a proposed test.

## Interview angle

- "Walk me through preventing IDOR" → the structural guard + its two preconditions + the audit method. ([08/03](../08-interview-prep/03-api-and-data-modeling-questions.md), [08/05](../08-interview-prep/05-debugging-and-code-review-rounds.md))
- "How do you secure public sharing?" → scoped token, server-side projection, escalation deny-list, test every response path.
- "SSRF — what and how do you stop it?" → define it, then the allow-list/block-private-IP mitigation for URL-fetching features.
