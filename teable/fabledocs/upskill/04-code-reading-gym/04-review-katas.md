# Review Katas

Ten fake PRs. For each: read the intent and diff summary, review it, and classify findings as **Blocking** (must fix before merge), **Important** (should fix), **Optional** (nice-to-have). Then compare to the expected findings. Practice the *language* too — kind, specific, actionable.

Review order for every kata (from [07/01](../07-career-and-collaboration/01-code-review-mindset.md)): does it work → is it correct → will it stay correct → does it fit → is it kind to the next maintainer.

---

## Kata 1: "Add archived flag to records"
Author intent: let users archive records.
Fake diff summary: new `POST /record/:id/archive` controller method; sets `archived=true`; no `@Permissions` decorator; no test.
Files this resembles: [record-open-api.controller.ts](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts).
Expected findings — **Blocking**: missing `@Permissions('record|update')` → anyone can archive (IDOR/authz hole). **Important**: no op/broadcast, so collaborators won't see the change; no e2e test. **Optional**: is `archived` a physical column or a view filter? (data-model choice).
Good comment: *"This route has no `@Permissions` decorator, so it bypasses the authorization guard entirely — a viewer could archive records. Compare the PATCH handler at L138. Can we add `@Permissions('record|update')` and an e2e that asserts 403 for a viewer?"*

---

## Kata 2: "Speed up linked-record loading"
Intent: fix slow record loads.
Diff summary: adds a loop that fetches each linked record by id inside `getRecord`.
Resembles: [record.service.ts](../../../apps/nestjs-backend/src/features/record/record.service.ts).
Expected — **Blocking**: N+1 (one query per linked record) — this makes it *slower* under load, opposite of intent. **Important**: use the existing DataLoader/batch approach. **Optional**: add a perf assertion.
Good comment: *"This introduces an N+1 — with 500 links that's 500 queries. There's already a batching path used in the update flow; can we collect ids and do a single `in` query?"*

---

## Kata 3: "Send welcome email on signup"
Intent: email new users.
Diff summary: `await mailService.send(...)` placed inside the signup DB transaction.
Resembles: [features/auth](../../../apps/nestjs-backend/src/features/auth), [features/mail-sender](../../../apps/nestjs-backend/src/features/mail-sender).
Expected — **Blocking**: network call inside a transaction holds locks for SMTP latency and can't roll back; if the tx rolls back, the email already sent. **Important**: move to outbox or post-commit; make idempotent. **Optional**: template/i18n.
Good comment: *"External calls inside a transaction are risky — the email can't be un-sent on rollback, and SMTP latency holds row locks. Enqueue it (outbox) or fire after commit; see how ShareDB broadcast uses the post-commit hook."*

---

## Kata 4: "Return more fields from the records API"
Intent: expose `__version` to the client for debugging.
Diff summary: changes the response mapping to include raw physical columns.
Resembles: record snapshot mapping.
Expected — **Important**: leaks internal storage shape into the public contract ([packages/openapi](../../../packages/openapi/src)); once clients depend on it you can't change it. **Optional**: if truly needed, add a typed `version` field to the Vo intentionally.
Good comment: *"This leaks `__`-prefixed physical columns into the public API. If clients need a version, let's add an explicit `version` to the response schema so it's a deliberate contract, not an implementation detail."*

---

## Kata 5: "Fix flaky computed test by adding a sleep"
Intent: stabilize a test.
Diff summary: `await sleep(500)` before asserting a computed value.
Resembles: [computed-*.e2e-spec.ts](../../../apps/nestjs-backend/test).
Expected — **Blocking**: masks a real race and stays flaky under load; sleeps are the anti-pattern. **Important**: await the actual signal (poll the outbox drain, or await the recalculation promise/event). **Optional**: document why.
Good comment: *"A fixed sleep will still flake on a slow CI box and slows every run. Can we await the recalculation completion signal instead — the outbox exposes run/step tracking we could poll?"*

---

## Kata 6: "Add filter param to shared view records"
Intent: let share visitors filter.
Diff summary: passes the client-supplied filter straight into the query for the share endpoint.
Resembles: [share.controller.ts L129](../../../apps/nestjs-backend/src/features/share/share.controller.ts#L129).
Expected — **Blocking**: could let an anonymous visitor query beyond the view's allowed columns/rows (leak). Filter must be *composed with* the view's clamp, not replace it. **Important**: validate filter against visible fields only. **Optional**: limit filter complexity.
Good comment: *"On the share boundary the view's own filter/column visibility is the security control. A client filter must be ANDed with that clamp and restricted to visible fields, or a visitor can probe hidden columns."*

---

## Kata 7: "Simplify permission check"
Intent: reduce duplication.
Diff summary: extracts a helper that checks role but drops the access-token scope branch.
Resembles: [permission.guard.ts L240-282](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts#L240-L282).
Expected — **Blocking**: dropping the token pre-check (L246-254) lets tokens hit routes they shouldn't. Refactors that remove branches need a test proving equivalence. **Important**: add token-scope tests. **Optional**: naming.
Good comment: *"Nice cleanup, but this drops the access-token pre-check branch — tokens would gain access to non-token routes. Could we keep that branch and add a test asserting a scoped token is rejected on an unflagged route?"*

---

## Kata 8: "Add index for faster outbox polling"
Intent: speed the worker.
Diff summary: adds a Postgres index but only to the postgres schema, not the template.
Resembles: [prisma/postgres/migrations](../../../packages/db-main-prisma/prisma/postgres/migrations), [template.prisma](../../../packages/db-main-prisma/prisma/template.prisma).
Expected — **Important**: edit the template + regenerate so both providers stay consistent; add a migration, don't hand-edit generated schema. **Optional**: confirm the index matches the actual claim query's predicate (`status, nextRunAt`).
Good comment: *"The generated schema is derived from `template.prisma` — hand-edits get overwritten. Let's add it to the template, regenerate, and include a migration. Also, does the index cover the `(status, nextRunAt)` predicate the poller uses?"*

---

## Kata 9: "Cast user input to number with any"
Intent: fix a type error.
Diff summary: `const n = (value as any) * 1;`
Resembles: [typecast.validate.ts](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts).
Expected — **Important**: `any` disables checking and `* 1` silently yields `NaN`; typecast should validate and reject/handle non-numeric input explicitly. **Optional**: reuse existing typecast helpers.
Good comment: *"`as any` + `* 1` turns bad input into `NaN` silently. The typecast layer already has explicit coercion with validation — can we route through it so invalid input returns a clear error?"*

---

## Kata 10: "Broadcast immediately on write"
Intent: lower realtime latency.
Diff summary: moves the ShareDB publish to *before* the transaction commits.
Resembles: [share-db.service.ts L80-100](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L80-L100).
Expected — **Blocking**: subscribers could receive an op for a write that then rolls back → clients show data that doesn't exist. Publish must stay post-commit. **Important**: add a test asserting no broadcast on rollback.
Good comment: *"Publishing before commit means a rolled-back write still notifies clients — they'd render phantom data. The post-commit hook exists precisely to avoid this; let's keep publish after commit and add a rollback test."*

---

## Self-grade

Basic: you found the blocking issue in 7/10. Solid: correct severity classification on 8/10. Strong: every comment you wrote names a concrete failure scenario and offers a path forward, not just a verdict. That tone — specific, kind, actionable — is what gets you trusted with review responsibilities.
