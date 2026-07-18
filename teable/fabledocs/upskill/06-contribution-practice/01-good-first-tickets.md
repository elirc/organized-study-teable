# Good First Tickets

Eighteen junior tickets spread across the repo (UI, API, persistence, tests, docs, tooling). Each is small, safe, and follows an existing pattern. Full ticket template is in the root prompt; these are compact but keep the load-bearing fields. **Verify anchors before starting** — line numbers drift.

Difficulty legend: Easy (locate + tiny change), Medium (one layer, needs a test).

---

### T1 — Add a unit test for `convertUser` coercion
Difficulty: Easy · Skills: unit testing, reading coercion logic.
Story: as a maintainer, I want the user-typecast rules pinned by tests so refactors are safe.
Anchors: [typecast.validate.ts L52-76](../../../apps/nestjs-backend/src/features/record/typecast.validate.ts#L52-L76).
Plan: add cases (string, array of strings, object with id/email/name, garbage) asserting outputs; colocate a `*.spec.ts`. Reject: testing implementation details instead of behavior.
Interview story potential: "I added characterization tests before a refactor to lock in behavior."

---

### T2 — Document the three attachment upload phases in a code comment
Difficulty: Easy · Skills: reading a flow, technical writing.
Anchors: [attachments.controller.ts L35-88](../../../apps/nestjs-backend/src/features/attachments/attachments.controller.ts#L35-L88).
Plan: add a short doc-comment above the controller summarizing signature→upload→notify and the auth on each. Reject: comments that restate code line-by-line.
Interview story: "I improved onboarding by documenting a non-obvious multi-step flow."

---

### T3 — Add `deletedTime: null` guard to a query missing it
Difficulty: Medium · Skills: soft-delete correctness.
Anchors: grep `findMany` in a feature service; compare with indexed patterns like [Field @@index([tableId, deletedTime])](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L226-L228). *Investigate first* — only fix a genuine omission.
Plan: add the filter; add a regression test creating + soft-deleting a row and asserting it's excluded. Reject: changing a query that intentionally includes deleted rows (trash/restore paths).
Interview story: "I found and fixed a soft-delete leak with a regression test."

---

### T4 — Add an e2e asserting a viewer gets 403 on record update
Difficulty: Medium · Skills: authz testing.
Anchors: [permission.guard.ts](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts), helpers `getCookie`/`runWithTestUser` ([init-app.ts L163, L259](../../../apps/nestjs-backend/test/utils/init-app.ts#L163)).
Plan: create a viewer collaborator, attempt update, expect 403. Reject: asserting only the happy path.
Interview story: "I hardened our authorization test coverage for role boundaries."

---

### T5 — Improve a Zod schema's error message with `.describe()` / refinement
Difficulty: Easy · Skills: contract clarity.
Anchors: [packages/openapi/src/record](../../../packages/openapi/src/record).
Plan: add a `.refine` with a clear message or `.describe()` for docs; add a schema spec case. Reject: changing field names (contract break).
Interview story: "I improved API ergonomics without breaking the contract."

---

### T6 — Add a health-check field
Difficulty: Medium · Skills: operability.
Anchors: [features/health](../../../apps/nestjs-backend/src/features/health).
Plan: extend the health response with a checked dependency (e.g., cache reachable); test it. Reject: a check that always returns healthy.
Interview story: "I extended health checks to catch a dependency failure earlier."

---

### T7 — Add a missing index that matches a hot query's predicate
Difficulty: Medium · Skills: DB performance, migrations.
Anchors: model this on [outbox @@index([status, nextRunAt])](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L261); edit [template.prisma](../../../packages/db-main-prisma/prisma/template.prisma), regenerate, add migration. *Investigate*: confirm the query actually lacks a matching index.
Reject: hand-editing generated schema; index that doesn't match the predicate.
Interview story: "I added an index after confirming the query plan needed it."

---

### T8 — Frontend: fix a stale dependency array warning
Difficulty: Medium · Skills: React effects.
Anchors: grep `eslint-disable-next-line react-hooks/exhaustive-deps` in [apps/nextjs-app/src](../../../apps/nextjs-app/src) or [packages/sdk/src](../../../packages/sdk/src).
Plan: fix the actual dependency (memoize or `useCallback`) rather than suppressing; verify no re-render regression. Reject: adding deps that cause infinite loops.
Interview story: "I fixed a stale-closure bug the lint suppression was hiding."

---

### T9 — Add pagination bounds check to a list endpoint
Difficulty: Medium · Skills: input validation, safety.
Anchors: [getRecordsRoSchema](../../../packages/openapi/src/record/get-list.ts).
Plan: ensure `take`/`skip` are bounded (max page size); schema-level refine; test the rejection. Reject: silently clamping without documenting.
Interview story: "I prevented unbounded queries with a validated page-size limit."

---

### T10 — Add a `@Timing()` to an un-instrumented slow method
Difficulty: Easy · Skills: observability.
Anchors: `@Timing()` usage at [share-db.service.ts L108](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L108), decorator at [utils/timing.ts](../../../apps/nestjs-backend/src/utils/timing.ts).
Plan: annotate a method you suspect is slow; confirm logs appear. Reject: instrumenting trivial methods (noise).
Interview story: "I added timing instrumentation that surfaced a slow path."

---

### T11 — Write a domain-glossary entry that's missing
Difficulty: Easy · Skills: comprehension.
Anchors: extend [01/03-domain-glossary.md](../01-codebase-cartography/03-domain-glossary.md) with a term you had to look up (e.g., `provisionState` on Field).
Plan: define it + code location. Reject: vague definitions with no anchor.
Interview story: "I documented tribal-knowledge domain terms for new hires."

---

### T12 — Add a test for the share-permission deny-list
Difficulty: Medium · Skills: security testing.
Anchors: [permission.service.ts L31-41](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L31-L41).
Plan: assert a share context cannot obtain an excluded action even with `allowEdit`. Reject: testing only allowed actions.
Interview story: "I added tests proving share links can't escalate privileges."

---

### T13 — Improve a confusing error's i18n key/message
Difficulty: Easy · Skills: UX, error contracts.
Anchors: `CustomHttpException` usages in [permission.service.ts L80-99](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L80-L100).
Plan: add/clarify the i18n key ([common-i18n](../../../packages/common-i18n)); keep the error code stable. Reject: changing the HTTP error code (contract).
Interview story: "I improved error messaging without breaking clients."

---

### T14 — Add a unit test for `getMaxLevelRole`
Difficulty: Medium · Skills: permission logic.
Anchors: [get-max-level-role](../../../apps/nestjs-backend/src/utils/get-max-level-role.ts), used in [permission.service.ts L104](../../../apps/nestjs-backend/src/features/auth/permission.service.ts#L101-L104).
Plan: multiple memberships (user + departments) → assert the max role wins. Reject: single-membership only.
Interview story: "I pinned the multi-membership role-resolution logic with tests."

---

### T15 — Frontend: add an accessibility label to a grid control
Difficulty: Easy · Skills: a11y.
Anchors: [sdk/components/grid](../../../packages/sdk/src/components/grid) or toolbar components.
Plan: add `aria-label`/role to an unlabeled interactive control; verify with a screen reader or axe. Reject: labels that don't match behavior.
Interview story: "I improved accessibility on a canvas-heavy UI."

---

### T16 — Add a `waitFor`-based test to replace a potential race
Difficulty: Medium · Skills: async testing.
Anchors: [wait.ts](../../../apps/nestjs-backend/test/utils/wait.ts), [event-promise.ts](../../../apps/nestjs-backend/test/utils/event-promise.ts).
Plan: find an e2e that asserts right after an async action; make it await the signal. Reject: adding a sleep.
Interview story: "I de-flaked a test by awaiting a domain event instead of sleeping."

---

### T17 — Document the canary v1/v2 routing in a README
Difficulty: Easy · Skills: architecture comprehension.
Anchors: [v2-feature.guard.ts](../../../apps/nestjs-backend/src/features/canary/guards/v2-feature.guard.ts), [ARCHITECTURE.md](../../../packages/v2/core/src/ARCHITECTURE.md).
Plan: short doc on how a request chooses v1/v2. Reject: guessing the decision logic — read it.
Interview story: "I documented our strangler-fig migration for the team."

---

### T18 — Add a test for attachment presigned-URL cache invalidation on rename
Difficulty: Medium · Skills: caching correctness.
Anchors: [record-update.service.ts L149-154](../../../apps/nestjs-backend/src/features/record/record-modify/record-update.service.ts#L149-L154).
Plan: rename an attachment, assert the returned URL reflects the new filename. Reject: asserting internal cache state instead of observable behavior.
Interview story: "I added a regression test for a subtle cache-invalidation bug."

---

## How to pick

Start with T1, T4, or T16 — they teach the test infrastructure you'll reuse everywhere. Do one end to end (branch off `develop`, change, test, self-review with [07/01](../07-career-and-collaboration/01-code-review-mindset.md)) before starting a second. Each completed ticket is a STAR story ([08/06](../08-interview-prep/06-behavioral-star-stories.md)).
