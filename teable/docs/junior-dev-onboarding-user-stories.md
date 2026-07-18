# Junior Developer Onboarding User Stories

This file contains 20 contribution stories designed to train a junior engineer on Teable by making real, scoped changes. Stories 1-10 include detailed implementation plans that can be followed step by step. Stories 11-20 include higher-level plans so the engineer has to trace more of the code independently.

The stories are grounded in existing Teable paths:

- The app is a pnpm monorepo with apps and packages declared in `pnpm-workspace.yaml:1-5`.
- The frontend is the Next.js app under `apps/nextjs-app`; its global wrapper is `apps/nextjs-app/src/pages/_app.tsx:57-100`.
- The backend is the NestJS app under `apps/nestjs-backend`; its bootstrap flow is `apps/nestjs-backend/src/bootstrap.ts:21-88`.
- The main base route is `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-110`.
- Base/table runtime providers live in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:78-123`.
- Table creation UI and hooks are anchored in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:21-197` and `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:10-77`.
- The table create API contract lives in `packages/openapi/src/table/create.ts:69-166`.
- Backend table creation passes through `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts:149-160`.
- v2 table creation is handled through `packages/v2/core/src/commands/CreateTableCommand.ts:123-180` and `packages/v2/core/src/commands/CreateTableHandler.ts:75-229`.

## Guided Stories: Follow the Detailed Plan

## Story 1: Add a Beginner-Friendly Empty Base Hint

**Difficulty:** Easy

**Estimated Time:** 2 hours

**Skills You'll Practice:** route reading, React rendering, empty states, i18n

**The Story:** As a new user entering an empty base, I want a clear hint explaining that I can create a table from the sidebar so that I know what to do next.

**Acceptance Criteria:**

- [ ] Empty base view shows a short hint when no resource type is selected.
- [ ] The hint is localized, not hardcoded.
- [ ] Existing table/dashboard/workflow rendering is unchanged.
- [ ] The base page still uses `BaseLayout`.

**Files You'll Likely Touch:**

- `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx` - dispatches base resources and returns `CommunityPage` for the default case in lines 30-45.
- A locale file under `packages/common-i18n` - add the new user-facing string.
- Possibly `apps/nextjs-app/src/features/app/base/CommunityPage` - likely current default empty/community view, imported in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:7`.

**Detailed Implementation Plan:**

1. Open `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx`.
2. Read the `UnifiedBasePage` switch in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:30-45`.
3. Notice that unknown or missing resource types currently render `<CommunityPage />`.
4. Open the `CommunityPage` implementation by following the import from `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:7`.
5. Identify whether `CommunityPage` already has an empty-state area. If it does, add the hint there. If not, create a small unframed hint inside the existing layout.
6. Search for nearby translation usage in the same component or sibling components.
7. Add a translation key in the appropriate namespace. Follow the existing locale file style instead of inventing a new one.
8. Render the translated text with `useTranslation`.
9. Verify you did not change the route switch for table/dashboard/workflow cases in `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx:33-43`.
10. Run the frontend typecheck or lint command from `apps/nextjs-app/package.json:17-28`.

**Tips:**

- Keep the hint short. The sidebar already contains the add-resource action through `BaseLayout` and `BaseSideBar` in `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx:50-67`.
- Do not add a fake button unless you wire it to the real create flow.
- If you are unsure which namespace to use, trace nearby calls to `useTranslation`.

**What Could Go Wrong:**

- You add text to the page route instead of the component, making the route file too heavy.
- You hardcode English text and bypass i18n.
- You accidentally change the default route behavior for non-empty bases.

**Stretch Goal:** Add a tiny icon using an existing icon package if the surrounding UI already uses one.

## Story 2: Memoize Default Create-Table Fields

**Difficulty:** Easy

**Estimated Time:** 2 hours

**Skills You'll Practice:** React hooks, dependency arrays, performance reasoning

**The Story:** As a developer maintaining table creation, I want default field definitions to be memoized so that components do not recreate table payload arrays unnecessarily.

**Acceptance Criteria:**

- [ ] `useDefaultFields()` returns a memoized array.
- [ ] Field names still update when translation output changes.
- [ ] `useAddTable()` behavior remains unchanged.
- [ ] No default field object shape changes.

**Files You'll Likely Touch:**

- `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts` - `useDefaultFields()` is defined in lines 10-45 and used by `useAddTable()` in lines 47-77.

**Detailed Implementation Plan:**

1. Open `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts`.
2. Read `useDefaultFields()` in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:10-45`.
3. Notice that it currently returns a new array every render.
4. Import `useMemo` from React. The file currently imports `useCallback` from React in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:7`.
5. Wrap the returned array in `useMemo`.
6. Use `[t]` as the dependency array unless the translation hook in this project exposes another stable dependency pattern.
7. Keep the field object contents exactly the same: SingleLineText, Number with decimal formatting, and SingleSelect with todo/in-progress/done choices.
8. Confirm `useAddTable()` still uses `fieldRos` in the create payload in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:59-64`.
9. Run frontend typecheck from `apps/nextjs-app/package.json:20-24`.
10. Optionally run any nearby frontend tests if present.

**Tips:**

- This is a small performance hygiene change; avoid unrelated refactors.
- Do not move default fields into a module-level constant because the field names are translated.
- The dependency should preserve translation updates.

**What Could Go Wrong:**

- You memoize without including translation dependency and labels stop updating when language changes.
- You accidentally mutate default field arrays elsewhere.

**Stretch Goal:** Check whether `BaseNodeAddResourceButton` benefits from the same memoized hook through `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:18-52`.

## Story 3: Add a Table Count Label to the Add Resource Dropdown

**Difficulty:** Easy

**Estimated Time:** 2.5 hours

**Skills You'll Practice:** existing hook usage, dropdown composition, localized UI

**The Story:** As a base user, I want the add-resource dropdown to show how many tables already exist so that I can understand the current base at a glance.

**Acceptance Criteria:**

- [ ] Dropdown displays current table count.
- [ ] Count uses the existing `useTables()` hook.
- [ ] Count is localized.
- [ ] Existing menu items and create/import actions still work.

**Files You'll Likely Touch:**

- `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx` - already calls `useTables()` in lines 51-52 and renders dropdown content in lines 177-185.
- Locale files under `packages/common-i18n`.

**Detailed Implementation Plan:**

1. Open `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx`.
2. Confirm `const tables = useTables();` exists in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:51-52`.
3. Locate `DropdownMenuContent` in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:181-185`.
4. Add a small label at the top of `DropdownMenuContent`.
5. Use `tables.length` for the count.
6. Add a translation key for something like "Tables: {{count}}" or use the existing i18n pluralization convention.
7. Keep `AddTableMenuItems`, `AddResourceMenuItems`, and `ImportTableMenuItems` in the same order unless design context suggests otherwise.
8. Ensure the label is visually secondary, such as muted text or a menu label style.
9. Run frontend typecheck/lint.
10. Manually reason through permission behavior: even if `canCreateTable` is false, `tables.length` should still be safe to display.

**Tips:**

- The dropdown already imports `DropdownMenuLabel` in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:6-13`.
- Prefer existing menu primitives over new ad hoc styling.
- Do not add a new API call. `useTables()` is already the right data source.

**What Could Go Wrong:**

- The count flashes incorrectly if table provider data is not ready.
- The label makes the dropdown too visually heavy.

**Stretch Goal:** Display a different localized phrase when `tables.length === 0`.

## Story 4: Add a Success Toast After Direct Table Creation

**Difficulty:** Medium-Easy

**Estimated Time:** 3 hours

**Skills You'll Practice:** async flow, toast provider usage, mutation feedback

**The Story:** As a user creating a table through the direct add-table flow, I want a success toast so that I know the action completed.

**Acceptance Criteria:**

- [ ] Success toast appears after `base.createTable()` resolves.
- [ ] Toast includes the created table name.
- [ ] Navigation to the created table still happens.
- [ ] Errors are not shown as success.

**Files You'll Likely Touch:**

- `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts` - direct create flow is lines 47-77.
- `apps/nextjs-app/src/AppProviders.tsx` - toast providers are mounted in lines 27-31.
- Locale files under `packages/common-i18n`.

**Detailed Implementation Plan:**

1. Search for existing toast usage in `apps/nextjs-app/src`.
2. Identify the preferred toast API used by this project. The app mounts toaster providers in `apps/nextjs-app/src/AppProviders.tsx:27-31`.
3. Open `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts`.
4. In the callback, find the awaited `base.createTable()` call in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:59-65`.
5. After `tableData` is available, trigger a success toast.
6. Use `tableData.name` if available; otherwise use `uniqueName`.
7. Keep URL construction unchanged in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:66-73`.
8. Keep `router.push` unchanged in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:74-76`.
9. Add localized success text.
10. Run frontend typecheck/lint.

**Tips:**

- Do not toast before the await resolves.
- Avoid adding a try/catch unless you also preserve existing error propagation.
- The toast belongs in the hook because the hook owns this async create flow.

**What Could Go Wrong:**

- Toast appears even when create fails.
- Toast text is hardcoded.
- Navigation stops because the callback returns early.

**Stretch Goal:** Add an error toast only if nearby code patterns support it.

## Story 5: Add a "Created Table" Guide Step Class to the Create Button

**Difficulty:** Easy

**Estimated Time:** 2 hours

**Skills You'll Practice:** product onboarding hooks, CSS class tracing, safe markup changes

**The Story:** As a product owner, I want the blank table create action to have a stable guide/test class so that onboarding flows can point at it reliably.

**Acceptance Criteria:**

- [ ] Blank table menu action has a stable class constant.
- [ ] Existing `GUIDE_*` naming pattern is followed.
- [ ] No visual behavior changes.
- [ ] Class is only applied to the blank table action.

**Files You'll Likely Touch:**

- `apps/nextjs-app/src/components/Guide.tsx` - guide constants include create-table identifiers in lines 18-28 and guide target setup in lines 90-94.
- `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx` - blank table menu item lives in lines 58-77.

**Detailed Implementation Plan:**

1. Open `apps/nextjs-app/src/components/Guide.tsx`.
2. Read the existing guide constants around `apps/nextjs-app/src/components/Guide.tsx:18-28`.
3. Decide whether an existing constant, such as create-table, should be reused or a new more specific one is needed.
4. If adding a constant, follow the existing `GUIDE_PREFIX + '...'` pattern.
5. Open `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx`.
6. Import the guide class constant.
7. Add the class to the `DropdownMenuItem` or inner `Button` for the blank table action in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:58-77`.
8. Do not change the `onClick` payload in lines 59-70.
9. Run frontend typecheck.
10. If guide tests exist, run the relevant test.

**Tips:**

- Prefer reusing `GUIDE_CREATE_TABLE` if it already means exactly this action.
- Stable guide classes should not depend on translated text.
- Do not add duplicate class names to import actions.

**What Could Go Wrong:**

- The guide targets the menu trigger instead of the actual action.
- A class is added to multiple menu items and onboarding points at the wrong thing.

**Stretch Goal:** Confirm the guide target still appears in the route map in `apps/nextjs-app/src/components/Guide.tsx:182-184`.

## Story 6: Add a Safe Fallback Label for Unknown View Types

**Difficulty:** Easy

**Estimated Time:** 2.5 hours

**Skills You'll Practice:** defensive rendering, enum mapping, graceful fallback

**The Story:** As a user, I want the app to handle unknown view types gracefully so that a bad or future view type does not make the view area silently blank.

**Acceptance Criteria:**

- [ ] Unknown view type shows a localized fallback message.
- [ ] Known view types still render their current components.
- [ ] No crash occurs when `view` is undefined.
- [ ] The fallback is visually consistent with the existing no-view state.

**Files You'll Likely Touch:**

- `apps/nextjs-app/src/features/app/blocks/view/View.tsx` - view dispatch and default behavior live in lines 63-82; no-view empty state is lines 42-60.
- Locale files under `packages/common-i18n`.

**Detailed Implementation Plan:**

1. Open `apps/nextjs-app/src/features/app/blocks/view/View.tsx`.
2. Read the no-view empty state in `apps/nextjs-app/src/features/app/blocks/view/View.tsx:42-60`.
3. Read `getViewComponent()` in `apps/nextjs-app/src/features/app/blocks/view/View.tsx:63-80`.
4. Replace the `default: return null;` branch with a small fallback message.
5. Use the same general layout style as the no-view empty state.
6. Add localized fallback text.
7. Make sure the fallback does not appear while data is still loading if the current code intentionally returns null during loading.
8. Keep all known view cases unchanged.
9. Run frontend typecheck.
10. If a test suite exists around view rendering, add a focused test for unknown type.

**Tips:**

- Treat unknown type as data inconsistency, not as a normal empty base.
- Keep the fallback small and clear.
- Do not change `useEffect` behavior around personal view in `apps/nextjs-app/src/features/app/blocks/view/View.tsx:34-40`.

**What Could Go Wrong:**

- The fallback flashes during normal loading.
- You accidentally break grid view by changing the switch cases.

**Stretch Goal:** Add a console warning in development only if the project has a logging pattern for frontend warnings.

## Story 7: Add a Backend Test for Session CSRF Safe GET Behavior

**Difficulty:** Medium

**Estimated Time:** 4 hours

**Skills You'll Practice:** backend unit tests, middleware behavior, security boundaries

**The Story:** As a backend maintainer, I want a test proving session CSRF middleware skips safe GET requests so that future changes do not block normal reads.

**Acceptance Criteria:**

- [ ] Test covers GET request with session cookie.
- [ ] Middleware calls `next()` without error.
- [ ] Test follows existing middleware test style.
- [ ] Existing CSRF rejection tests remain unchanged.

**Files You'll Likely Touch:**

- `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts` - safe/unsafe method filtering is lines 36-50.
- `apps/nestjs-backend/src/middleware/session-csrf.middleware.spec.ts` - existing tests are referenced by search results and should be extended.
- `apps/nestjs-backend/vitest.config.ts` - unit test config is lines 1-43.

**Detailed Implementation Plan:**

1. Open `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts`.
2. Read `shouldValidate()` in `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:36-50`.
3. Open `apps/nestjs-backend/src/middleware/session-csrf.middleware.spec.ts`.
4. Study existing test setup and mock request shape.
5. Add a test named something like `allows safe GET requests with session cookies`.
6. Build a request object with `method: 'GET'`, `originalUrl: '/api/something'`, and cookie containing `auth_session`.
7. Configure middleware setting so origin check is enabled, matching existing tests.
8. Pass a spy `next` function.
9. Assert `next` was called with no error argument.
10. Run backend unit test for that spec or the package unit test command in `apps/nestjs-backend/package.json:16-21`.

**Tips:**

- Do not modify production middleware unless the test reveals a real bug.
- The key condition is `!UNSAFE_METHODS.has(req.method.toUpperCase())` in `apps/nestjs-backend/src/middleware/session-csrf.middleware.ts:40-42`.
- Keep mocks minimal and consistent with nearby tests.

**What Could Go Wrong:**

- Mock request misses a property existing helpers expect.
- Test accidentally disables origin checking and stops proving the right behavior.

**Stretch Goal:** Add a matching test for HEAD if the middleware receives HEAD in this stack.

## Story 8: Add a Unit Test for Primary Field Defaulting

**Difficulty:** Medium

**Estimated Time:** 4 hours

**Skills You'll Practice:** focused unit testing, backend validation, table creation invariants

**The Story:** As a backend maintainer, I want a test proving `prepareCreateTableRo()` marks the first field primary so that table creation always has a primary field.

**Acceptance Criteria:**

- [ ] Test passes a create table payload with fields.
- [ ] Test asserts first field becomes primary.
- [ ] Test asserts default views/records are preserved or added according to current behavior.
- [ ] Test covers unsupported primary field type error if not already covered.

**Files You'll Likely Touch:**

- `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts` - defaulting and primary-field validation live in lines 7-28.
- A new or existing spec near `apps/nestjs-backend/src/features/table/open-api`.

**Detailed Implementation Plan:**

1. Open `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts`.
2. Read `prepareCreateTableRo()` in `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:7-28`.
3. Search for an existing spec for `table.pipe.helper`.
4. If none exists, create a spec beside the helper.
5. Import `prepareCreateTableRo`.
6. Build a minimal create-table object with a supported first field type.
7. Call `prepareCreateTableRo()`.
8. Assert `result.fields[0].isPrimary === true`.
9. Assert `result.views` and `result.records` follow current default behavior from lines 23-28.
10. Add an unsupported-primary test if no nearby test already covers line 11-20.

**Tips:**

- Use field types from `@teable/core`, matching the helper imports in `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts:1-5`.
- Keep the test small. This helper does not need a Nest testing module.
- The helper mutates the first field object by setting `isPrimary`; write assertions with that behavior in mind.

**What Could Go Wrong:**

- You accidentally depend on object identity instead of output shape.
- You choose a field type not included in `PRIMARY_SUPPORTED_TYPES`.

**Stretch Goal:** Add a test for default fields when `fields` is empty.

## Story 9: Add a Frontend Test for Unknown View Fallback

**Difficulty:** Medium

**Estimated Time:** 5 hours

**Skills You'll Practice:** React unit testing, provider mocking, defensive UI

**The Story:** As a frontend maintainer, I want a test for unknown view fallback so that future view changes do not silently blank the page.

**Acceptance Criteria:**

- [ ] Test renders `View` with an unknown view type.
- [ ] Test asserts the fallback message appears.
- [ ] Known view type behavior is not changed.
- [ ] Test follows the app's Vitest setup.

**Files You'll Likely Touch:**

- `apps/nextjs-app/src/features/app/blocks/view/View.tsx` - view dispatch lives in lines 63-82.
- A new or existing `View` spec under `apps/nextjs-app/src/features/app/blocks/view`.
- `apps/nextjs-app/vitest.config.ts` - frontend uses Happy DOM and setup files in lines 27-40.

**Detailed Implementation Plan:**

1. Complete Story 6 first, or confirm an unknown view fallback already exists.
2. Search for existing tests around `View.tsx`.
3. If no test exists, create a focused spec next to `View.tsx`.
4. Mock `@teable/sdk` hooks used by `View`: `useView`, `useViews`, `useConnection`, `useTableId`, `useIsReadOnlyPreview`, and `usePersonalView`, based on imports in `apps/nextjs-app/src/features/app/blocks/view/View.tsx:1-13`.
5. Return a fake view object with an unknown `type`.
6. Return safe defaults for other hooks.
7. Render `<View />` with minimal props.
8. Assert the fallback localized text or test ID appears.
9. Add a known grid-view smoke test only if mocking `GridView` is simple.
10. Run the frontend test command from `apps/nextjs-app/package.json:17-24`.

**Tips:**

- Mock child view components if rendering them pulls too much provider context.
- Keep the test about dispatch behavior, not grid internals.
- Happy DOM is configured in `apps/nextjs-app/vitest.config.ts:27-40`.

**What Could Go Wrong:**

- Too many provider dependencies make the test brittle.
- You assert translated text without loading i18n test setup.

**Stretch Goal:** Add a test that no-view empty state still works when query is ready and views are empty.

## Story 10: Add a Backend Test for V2 Create Table Error Mapping

**Difficulty:** Medium

**Estimated Time:** 5 hours

**Skills You'll Practice:** command handler boundaries, mocked endpoint results, error mapping

**The Story:** As a backend maintainer, I want a test proving v2 create-table errors become HTTP-friendly exceptions so that users receive actionable errors.

**Acceptance Criteria:**

- [ ] Test mocks `executeCreateTableEndpoint` returning an error result.
- [ ] Test asserts `TableOpenApiV2Service.createTable()` throws.
- [ ] Test verifies error details include the domain error code or message.
- [ ] Existing success-path tests still pass.

**Files You'll Likely Touch:**

- `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts` - error handling lives in lines 73-85.
- `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.spec.ts` - existing create-table tests include mocked endpoint behavior in lines 84-150.

**Detailed Implementation Plan:**

1. Open `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts`.
2. Read `createTable()` in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts:62-85`.
3. Open `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.spec.ts`.
4. Study the existing mocked `executeCreateTableEndpoint` setup in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.spec.ts:4-21`.
5. Add a test that mocks a result with `status: 400` and `body: { ok: false, error: { code, message } }`.
6. Create the service using the existing test helper pattern in `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.spec.ts:54-82`.
7. Call `service.createTable()` with minimal valid input.
8. Assert it rejects.
9. Assert the thrown error message or metadata matches the mocked domain error.
10. Run that backend unit test.

**Tips:**

- Reuse the existing `createService` helper.
- Keep the mock result shape aligned with `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts:31-45`.
- Do not test v2 command internals here; this is a Nest compatibility test.

**What Could Go Wrong:**

- The assertion is too tied to exception internals.
- The test accidentally runs the success response rebuild path and requires many service mocks.

**Stretch Goal:** Add a matching test for invalid command input returned by the v2 endpoint executor.

## Independent Stories: High-Level Plans Only

## Story 11: Add a "Last Updated" Label to Table Metadata Display

**Difficulty:** Medium

**Estimated Time:** 4 hours

**Skills You'll Practice:** metadata tracing, date formatting, UI integration

**The Story:** As a collaborator, I want to see when a table was last updated so that I can judge whether the data is current.

**Acceptance Criteria:**

- [ ] UI displays table `lastModifiedTime` where table metadata is already shown.
- [ ] Date is formatted with existing date/time conventions.
- [ ] Missing `lastModifiedTime` fails gracefully.
- [ ] No new API request is added if table metadata already contains the field.

**Files You'll Likely Touch:**

- `packages/openapi/src/table/create.ts` - table VO includes `lastModifiedTime` in lines 47-53.
- Table header/sidebar components under `apps/nextjs-app/src/features/app/blocks/table`.

**High-Level Implementation Plan:**

1. Find where table name/metadata is displayed.
2. Confirm table objects include `lastModifiedTime`.
3. Add a small formatted label.
4. Add localization.
5. Add a focused UI test if nearby tests exist.

**Tips:**

- Do not fetch table metadata again if the provider already has it.
- Use existing date formatting patterns.

**What Could Go Wrong:**

- Timezone formatting differs from the rest of the app.
- Label appears in cramped table header layouts.

**Stretch Goal:** Add relative time with a tooltip for exact timestamp.

## Story 12: Add a "Copy Table ID" Action

**Difficulty:** Medium

**Estimated Time:** 4 hours

**Skills You'll Practice:** clipboard API, menu actions, user feedback

**The Story:** As a developer using Teable APIs, I want to copy the current table ID from the UI so that I can debug API requests faster.

**Acceptance Criteria:**

- [ ] Current table ID can be copied from an existing table menu or header.
- [ ] Success feedback appears.
- [ ] Action is hidden or disabled when no table ID exists.
- [ ] No backend change is required.

**Files You'll Likely Touch:**

- `apps/nextjs-app/src/features/app/blocks/view/View.tsx` - current table ID comes from `useTableId()` in lines 23-32.
- Nearby table header/menu components.
- Existing clipboard utility under `apps/nextjs-app/src/features/app/utils/clipboard.ts`.

**High-Level Implementation Plan:**

1. Locate table header action menu.
2. Read current table ID through existing SDK hook.
3. Use existing clipboard utility.
4. Show toast feedback.
5. Add a UI test if practical.

**Tips:**

- Do not expose base IDs or view IDs unless the story is expanded.
- Follow existing copy button patterns, such as `apps/nextjs-app/src/features/app/components/CopyButton.tsx`.

**What Could Go Wrong:**

- Clipboard API fails in insecure contexts.
- Action appears outside table pages.

**Stretch Goal:** Add "Copy View ID" beside it.

## Story 13: Add a Backend Health Detail for Database Mode

**Difficulty:** Medium

**Estimated Time:** 5 hours

**Skills You'll Practice:** Nest controllers, config reading, safe operational output

**The Story:** As an operator, I want health output to include safe database mode information so that I can diagnose local setup issues.

**Acceptance Criteria:**

- [ ] Health endpoint includes non-sensitive database mode/provider detail.
- [ ] No credentials or database URLs are exposed.
- [ ] Test covers the response shape.
- [ ] Existing health behavior remains backward compatible.

**Files You'll Likely Touch:**

- `apps/nestjs-backend/src/features/health`.
- Backend config modules under `apps/nestjs-backend/src/configs`.
- Database schema/config packages if needed.

**High-Level Implementation Plan:**

1. Inspect existing health controller/service.
2. Find safe config values that do not include URLs or secrets.
3. Add the field to response.
4. Add a unit test.
5. Confirm no sensitive values are serialized.

**Tips:**

- Treat database URLs as secrets.
- Keep health response small.

**What Could Go Wrong:**

- Accidentally exposing `PRISMA_DATABASE_URL`.
- Breaking monitoring that expects current response shape.

**Stretch Goal:** Add an optional verbose mode guarded by config.

## Story 14: Add Validation Copy for Unsupported Primary Field Type

**Difficulty:** Medium

**Estimated Time:** 4 hours

**Skills You'll Practice:** backend errors, i18n, validation UX

**The Story:** As a user creating a table through an import or API, I want a clearer error when my first field cannot be primary so that I can fix the request.

**Acceptance Criteria:**

- [ ] Error message explains that the first field becomes primary.
- [ ] Localization key is preserved or updated consistently.
- [ ] Existing validation behavior remains.
- [ ] Test verifies unsupported primary field still throws.

**Files You'll Likely Touch:**

- `apps/nestjs-backend/src/features/table/open-api/table.pipe.helper.ts` - unsupported primary field error lives in lines 11-20.
- Locale files for `httpErrors.field.primaryFieldNotSupported`.
- A helper spec near table pipe helper.

**High-Level Implementation Plan:**

1. Review current error behavior.
2. Update localization copy.
3. Add or update a unit test for unsupported primary type.
4. Ensure API error code remains stable.

**Tips:**

- Keep error code stable for clients.
- Explain the invariant, not just the failure.

**What Could Go Wrong:**

- Changing code instead of just copy/test.
- Breaking clients that match error messages.

**Stretch Goal:** Include the unsupported type in error details if existing exception style supports it.

## Story 15: Add a "Create Table From Current View" Starter Action

**Difficulty:** Medium-Hard

**Estimated Time:** 7 hours

**Skills You'll Practice:** UI action design, table/view data reading, create payload construction

**The Story:** As a user, I want to start a new table using the current view's visible field layout so that I can quickly create related tables.

**Acceptance Criteria:**

- [ ] Action is available from a table context.
- [ ] New table is created with field definitions derived from current table metadata.
- [ ] New table gets a grid view.
- [ ] User is navigated to the new table.

**Files You'll Likely Touch:**

- `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts` - existing create-and-navigate pattern in lines 47-77.
- `apps/nextjs-app/src/features/app/blocks/view/View.tsx` - current view context in lines 23-32.
- SDK hooks for current table/fields.

**High-Level Implementation Plan:**

1. Locate a table action menu.
2. Read current table fields through SDK hooks.
3. Build a create-table payload with selected field definitions.
4. Call existing table creation flow.
5. Navigate to the new table.

**Tips:**

- Start with simple field types only if complex fields are risky.
- Avoid copying records in the first version.

**What Could Go Wrong:**

- Some field types require options or references that cannot be copied naively.
- Primary field rules are violated.

**Stretch Goal:** Allow user to choose which fields to copy.

## Story 16: Add a V2 Contract Smoke Test for Create Table DTO Mapping

**Difficulty:** Medium

**Estimated Time:** 5 hours

**Skills You'll Practice:** v2 contracts, DTO mapping, domain result tests

**The Story:** As a v2 maintainer, I want a smoke test for create-table DTO mapping so that domain table results keep matching HTTP response contracts.

**Acceptance Criteria:**

- [ ] Test covers `mapCreateTableResultToDto`.
- [ ] Test asserts table DTO and events are present.
- [ ] Test handles mapper error path if practical.
- [ ] Test runs under v2 package test script.

**Files You'll Likely Touch:**

- `packages/v2/contract-http/src/table/createTable.ts` - mapper lives in lines 43-49.
- `packages/v2/contract-http/package.json` - test script is lines 24-32.

**High-Level Implementation Plan:**

1. Inspect existing contract-http tests.
2. Build or mock a minimal `CreateTableResult`.
3. Call mapper.
4. Assert response data shape.
5. Run v2 contract-http tests.

**Tips:**

- Avoid spinning up Nest or DB.
- Keep it a pure unit test.

**What Could Go Wrong:**

- Constructing a real domain `Table` is more involved than expected.
- Test becomes too coupled to domain internals.

**Stretch Goal:** Add a shared test helper for minimal v2 table aggregates.

## Story 17: Add User-Facing Copy for v2 Create Table Failures

**Difficulty:** Medium-Hard

**Estimated Time:** 6 hours

**Skills You'll Practice:** error mapping, frontend error display, backend compatibility

**The Story:** As a user, I want v2 create-table validation errors to be understandable so that I know how to correct my table setup.

**Acceptance Criteria:**

- [ ] v2 create-table domain errors include useful code/message details.
- [ ] Nest compatibility layer preserves those details.
- [ ] Frontend displays an actionable error.
- [ ] Tests cover at least one validation failure.

**Files You'll Likely Touch:**

- `packages/v2/contract-http-implementation/src/handlers/tables/createTable.ts` - error mapping in lines 19-45.
- `apps/nestjs-backend/src/features/table/open-api/table-open-api-v2.service.ts` - throws v2 errors in lines 46-85.
- Frontend create-table UI/hook paths.

**High-Level Implementation Plan:**

1. Pick one v2 validation failure.
2. Trace how it maps to HTTP error response.
3. Confirm Nest exception preserves details.
4. Add frontend error handling if missing.
5. Add backend and/or frontend tests.

**Tips:**

- Do not expose internal stack traces.
- Preserve machine-readable error code where possible.

**What Could Go Wrong:**

- Error details are swallowed by global exception filter.
- Frontend displays generic error despite backend detail.

**Stretch Goal:** Add field-specific validation highlighting.

## Story 18: Add a "Recent Base Auto-Created" Notice

**Difficulty:** Medium

**Estimated Time:** 5 hours

**Skills You'll Practice:** SSR redirect reasoning, query params, user notices

**The Story:** As a new space owner, I want to know when Teable auto-created my first base so that the redirect does not feel surprising.

**Acceptance Criteria:**

- [ ] When an empty owner space auto-creates a base, redirected base page can show a notice.
- [ ] Notice only appears after auto-create redirect.
- [ ] Notice can be dismissed.
- [ ] Existing template apply flow still skips auto-create.

**Files You'll Likely Touch:**

- `apps/nextjs-app/src/pages/space/[spaceId].tsx` - auto-create redirect lives in lines 40-61.
- `apps/nextjs-app/src/pages/base/[baseId]/[[...slug]].tsx` - base page can read query params in lines 47-104.
- A small notice component under `apps/nextjs-app/src/features/app`.

**High-Level Implementation Plan:**

1. Add a query param to the auto-create redirect.
2. Read the query param in the base page or layout.
3. Show a dismissible localized notice.
4. Ensure template apply skip still works.
5. Test or manually trace redirect behavior.

**Tips:**

- Keep the query param temporary and harmless.
- Do not show the notice on every base load.

**What Could Go Wrong:**

- Notice appears for normal navigation.
- Query param is lost during redirect construction.

**Stretch Goal:** Remove the query param from URL after dismiss.

## Story 19: Add a Read-Only Badge for Share Preview Mode

**Difficulty:** Medium

**Estimated Time:** 5 hours

**Skills You'll Practice:** context reading, conditional UI, share/read-only logic

**The Story:** As a share viewer, I want a visible read-only badge so that I understand why editing is unavailable.

**Acceptance Criteria:**

- [ ] Badge appears in read-only preview context.
- [ ] Badge does not appear for editors.
- [ ] Badge is localized.
- [ ] No permissions behavior changes.

**Files You'll Likely Touch:**

- `apps/nextjs-app/src/features/app/blocks/view/View.tsx` - reads `useIsReadOnlyPreview()` and share edit state in lines 23-40.
- Share context under `apps/nextjs-app/src/features/app/context/ShareContext.tsx`.
- A view toolbar/header component.

**High-Level Implementation Plan:**

1. Locate a persistent area in table view UI.
2. Read read-only/share edit state through existing hooks.
3. Render badge conditionally.
4. Add localized text.
5. Add a UI test if feasible.

**Tips:**

- Do not infer read-only from URL when hooks already exist.
- Keep badge informational only.

**What Could Go Wrong:**

- Badge appears for users with edit permissions.
- Badge hides important toolbar controls.

**Stretch Goal:** Add tooltip explaining how to request access.

## Story 20: Design a Lightweight Base Node Tree Cache

**Difficulty:** Hard

**Estimated Time:** 10+ hours

**Skills You'll Practice:** backend architecture, caching, invalidation, permission safety

**The Story:** As a user with a large base, I want the sidebar tree to load faster so that navigation remains responsive.

**Acceptance Criteria:**

- [ ] Design doc describes cache key, invalidation, permission safety, and fallback.
- [ ] Prototype caches base node tree reads.
- [ ] Create/update/delete invalidates or updates cache.
- [ ] Tests cover cache hit, miss, and invalidation.

**Files You'll Likely Touch:**

- `apps/nestjs-backend/src/features/base-node/base-node.service.ts` - create path and presence update live in lines 437-467.
- `apps/nestjs-backend/src/features/base-node/base-node.controller.ts` - base-node routes include create in lines 145-157.
- `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts` - permission resource logic is lines 31-129.
- `apps/nestjs-backend/src/performance-cache` - existing cache testing patterns include decorator tests.

**High-Level Implementation Plan:**

1. Write a short design note before coding.
2. Find current base-node tree read method.
3. Add cache behind the service boundary.
4. Include permission context in cache key or cache only permission-neutral data.
5. Invalidate on create/update/delete/move.
6. Add tests.

**Tips:**

- Never serve cached permissioned data across users.
- Cache failure should fall back to DB read.
- Presence updates do not replace cache invalidation.

**What Could Go Wrong:**

- Stale tree after create/move/delete.
- Cross-user permission leak.
- Cache invalidates before transaction commit.

**Stretch Goal:** Add cache metrics to backend logs or observability.

