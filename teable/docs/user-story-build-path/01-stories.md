# User Stories

## Story 1: Rename the Blank Table Menu Label
**Difficulty:** Easy
**Estimated Time:** 1 hour
**Skills You'll Practice:** React component reading, i18n lookup, safe UI copy change
**The Story:** As a base owner, I want the blank table creation menu label to be clearer so that I understand I am creating a new table from scratch.
**Acceptance Criteria:**
- [ ] The create-table menu still appears only when `canCreateTable` is true.
- [ ] The button text is updated through the existing translation path, not hardcoded.
- [ ] Existing icons and menu behavior remain unchanged.
**Files You'll Likely Touch:** `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx` - renders the blank table menu item in lines 54-79. `packages/common-i18n` locale files - translation keys used by `t('table.operator.createBlank')`.
**High-Level Implementation Plan:**
1. Open `BaseNodeAddResourceButton.tsx` and confirm the current label comes from `t('table.operator.createBlank')` in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:73-76`.
2. Find the locale entry for `table.operator.createBlank`.
3. Update the translation value.
4. Run the frontend lint or typecheck script from `apps/nextjs-app/package.json:17-28`.
**Tips:**
- Keep the component logic unchanged; permission gating is already handled at `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:54-56`.
- Do not hardcode English in JSX.
- Check all locale conventions before changing only one language.
**What Could Go Wrong:**
- You hardcode the label and break localization.
- You change the wrong key and another table action changes unexpectedly.
**Stretch Goal:** Add a short translator note near the locale entry if the locale format supports it.
**Connects To:** Story 2, because both require safe UI work in existing components.

## Story 2: Add a Tooltip to the Create Blank Table Button
**Difficulty:** Easy
**Estimated Time:** 1.5 hours
**Skills You'll Practice:** UI composition, shadcn wrapper usage, accessibility
**The Story:** As a new user, I want a short tooltip on the blank table action so that I understand it creates default fields and a grid view.
**Acceptance Criteria:**
- [ ] Tooltip appears on hover/focus for the blank table menu item.
- [ ] Tooltip text is localized.
- [ ] Table creation still calls `createNode` with the same fields/views/name.
**Files You'll Likely Touch:** `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx` - blank table menu item lives at lines 58-77. App-local or shared UI tooltip wrapper - existing UI imports already come from `@teable/ui-lib` in lines 6-14.
**High-Level Implementation Plan:**
1. Inspect nearby tooltip usage in the app.
2. Import the local/shared tooltip wrapper, following the existing `@teable/ui-lib` pattern in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:6-14`.
3. Wrap the blank table button or menu item without changing the `onClick`.
4. Add localized tooltip text.
5. Verify the menu still renders under `DropdownMenuContent` in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:177-185`.
**Tips:**
- Keep `DropdownMenuItem` click behavior intact.
- Use wrappers, not Radix primitives directly, matching the agent guide.
- The defaults are from `useDefaultFields()` in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:10-45`.
**What Could Go Wrong:**
- Tooltip wrapper interferes with menu item click handling.
- Tooltip text is not localized.
**Stretch Goal:** Add the same tooltip to the direct add-table trigger if you find one using `useAddTable()`.
**Connects To:** Story 3, because both improve the create-table UX without backend changes.

## Story 3: Show Default Field Preview in the Create Table Menu
**Difficulty:** Easy
**Estimated Time:** 2 hours
**Skills You'll Practice:** Component rendering, reading hook output, concise UI
**The Story:** As a user creating a blank table, I want to see a compact preview of the default fields so that I know what will be created.
**Acceptance Criteria:**
- [ ] The menu shows the names of default fields below or near the blank table action.
- [ ] The preview uses the same `useDefaultFields()` data that table creation sends.
- [ ] The preview does not appear when `canCreateTable` is false.
**Files You'll Likely Touch:** `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx` - uses `fieldRos` at lines 51-64. `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts` - defines default fields at lines 10-45.
**High-Level Implementation Plan:**
1. Read `useDefaultFields()` in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:10-45`.
2. In `AddTableMenuItems`, render a small list from `fieldRos.map((field) => field.name)` near the button.
3. Keep the create payload unchanged in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:58-70`.
4. Check text wrapping in the dropdown.
**Tips:**
- The field names are already translated by `useDefaultFields()`.
- Do not duplicate default field definitions.
- Keep the preview compact; this is a menu, not a settings panel.
**What Could Go Wrong:**
- You duplicate defaults and the preview drifts from the actual payload.
- The menu becomes too tall or cluttered.
**Stretch Goal:** Add field type icons using existing icon conventions.
**Connects To:** Story 4, because reading existing data for UI display is the next step.

## Story 4: Show Existing Table Count in the Base Sidebar Add Menu
**Difficulty:** Medium
**Estimated Time:** 3 hours
**Skills You'll Practice:** Existing SDK hooks, UI state, conditional rendering
**The Story:** As a base user, I want the add menu to show how many tables already exist so that I understand whether I am adding the first table or another one.
**Acceptance Criteria:**
- [ ] The add-resource dropdown displays the current table count.
- [ ] The count uses `useTables()` and updates when tables change.
- [ ] The count does not block or change create behavior.
**Files You'll Likely Touch:** `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx` - already calls `useTables()` in lines 51-52. Locale files for count label.
**High-Level Implementation Plan:**
1. Use the existing `tables` value from `useTables()` in `BaseNodeAddResourceButton.tsx:51-52`.
2. Render a localized count inside `DropdownMenuContent` before action items.
3. Ensure it still renders `AddTableMenuItems`, `AddResourceMenuItems`, and `ImportTableMenuItems` in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:181-184`.
4. Verify count changes after creating a table.
**Tips:**
- Keep data source local to existing hook; do not add an API call.
- Use pluralization if the i18n system has an existing pattern.
- Keep it visually secondary.
**What Could Go Wrong:**
- Count renders as `0` briefly because provider data is not ready.
- Translation pluralization is incorrect.
**Stretch Goal:** Show "first table" copy when `tables.length === 0`.
**Connects To:** Story 5, because both read existing data to improve navigation context.

## Story 5: Highlight the Current View Type in the Table View Header
**Difficulty:** Medium
**Estimated Time:** 3.5 hours
**Skills You'll Practice:** Domain enum rendering, view context, UI polish
**The Story:** As a table user, I want the current view type to be visibly labeled so that I know whether I am in grid, form, kanban, gallery, calendar, or plugin mode.
**Acceptance Criteria:**
- [ ] Current view type is displayed in the table view area.
- [ ] The label derives from `view?.type`, not URL string parsing.
- [ ] Unknown or missing view type fails gracefully.
**Files You'll Likely Touch:** `apps/nextjs-app/src/features/app/blocks/view/View.tsx` - reads `view?.type` and dispatches view components in lines 23-82. Possibly a nearby toolbar/header component under `apps/nextjs-app/src/features/app/blocks/view`.
**High-Level Implementation Plan:**
1. Read `View.tsx` to understand `useView()` and `viewType` in `apps/nextjs-app/src/features/app/blocks/view/View.tsx:23-32`.
2. Find the table/view header component that is rendered alongside `View`.
3. Add a small localized label based on `ViewType`.
4. Keep dispatch behavior unchanged in `apps/nextjs-app/src/features/app/blocks/view/View.tsx:63-82`.
**Tips:**
- Use the `ViewType` enum from `@teable/core`, as `View.tsx` does in `apps/nextjs-app/src/features/app/blocks/view/View.tsx:1-9`.
- Do not add a separate API call; view state is already available through SDK hooks.
- Check all supported view cases from `View.tsx:63-82`.
**What Could Go Wrong:**
- Label drifts from the actual rendered view.
- Missing view data causes a crash.
**Stretch Goal:** Add an icon per view type using existing icon library patterns.
**Connects To:** Story 6, because the next story adds stateful behavior around table creation.

## Story 6: Remember the Last Created Table's View
**Difficulty:** Medium
**Estimated Time:** 5 hours
**Skills You'll Practice:** Zustand store, navigation state, local persistence
**The Story:** As a frequent creator of tables, I want the app to remember the last table/view I created so that I can quickly return to it.
**Acceptance Criteria:**
- [ ] After creating a table, the app stores the new `tableId` and `viewId`.
- [ ] The stored value persists across refreshes.
- [ ] A small UI action can navigate back to the last created table if it still exists.
**Files You'll Likely Touch:** `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts` - direct create flow gets `tableId` and `viewId` in lines 59-76. `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx` - sidebar create path sends table create intent in lines 58-70. A new or existing Zustand store under `apps/nextjs-app/src/features/app`.
**High-Level Implementation Plan:**
1. Create a small persisted Zustand store following patterns like `apps/nextjs-app/src/features/app/components/sidebar/useSidebarStore.ts:1-22`.
2. Update `useAddTable()` after `tableId` and `viewId` are known in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:66-76`.
3. For sidebar base-node creation, find the parent `createNode` implementation and store returned table/default view metadata if available.
4. Add a small "last created" navigation action in the base sidebar.
5. Validate that stale table IDs fail gracefully.
**Tips:**
- Persist only IDs and base ID, not whole table objects.
- Use `getNodeUrl()` like `useAddTable()` does in `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts:68-73`.
- Check provider scope before adding the UI.
**What Could Go Wrong:**
- Storing full objects causes stale data.
- Sidebar create path does not expose returned resource metadata where you first expect.
**Stretch Goal:** Clear the stored value when the table is deleted.
**Connects To:** Story 7, because both require adding state that crosses components.

## Story 7: Add a Client-Side Create Table Success Toast
**Difficulty:** Medium
**Estimated Time:** 5 hours
**Skills You'll Practice:** mutation feedback, provider usage, cross-flow consistency
**The Story:** As a user creating a table, I want a success toast so that I know the creation completed even if navigation is shallow.
**Acceptance Criteria:**
- [ ] A success toast appears after direct `useAddTable()` creation.
- [ ] A success toast appears after sidebar base-node table creation.
- [ ] Failure behavior is unchanged or improved with an error toast.
**Files You'll Likely Touch:** `apps/nextjs-app/src/features/app/blocks/table-list/useAddTable.ts` - direct creation/navigate flow in lines 47-77. `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx` - sidebar create menu in lines 54-79. Toast provider is installed in `apps/nextjs-app/src/AppProviders.tsx:17-34`.
**High-Level Implementation Plan:**
1. Inspect existing toast usage in the app.
2. Add success feedback after `base.createTable()` resolves in `useAddTable.ts:59-65`.
3. Find the parent `createNode` implementation used by `BaseNodeAddResourceButton` and add success feedback after the promise resolves.
4. Ensure errors still surface through existing error handling.
5. Test both creation paths.
**Tips:**
- Toast providers already exist in `apps/nextjs-app/src/AppProviders.tsx:27-31`.
- Avoid showing success before the promise resolves.
- Keep messages localized.
**What Could Go Wrong:**
- Toast fires even when create fails.
- Two toasts appear for the same create flow.
**Stretch Goal:** Include the created table name in the toast.
**Connects To:** Story 8, because full-stack features need user feedback and error handling.

## Story 8: Add a Backend Audit Event for Table Creation Source
**Difficulty:** Hard
**Estimated Time:** 8 hours
**Skills You'll Practice:** backend service tracing, event payload design, tests
**The Story:** As an admin, I want table creation events to record whether the table was created from blank UI, import, template, or API so that audits are more useful.
**Acceptance Criteria:**
- [ ] Backend receives or infers a creation source for table creation.
- [ ] Source is included in emitted/audit event data without breaking existing clients.
- [ ] Existing create-table paths still work when no source is provided.
- [ ] Unit tests cover default and explicit source behavior.
**Files You'll Likely Touch:** `packages/openapi/src/table/create.ts` - request schema at lines 69-108. `apps/nestjs-backend/src/features/table/open-api/table-open-api.controller.ts` - route at lines 149-160. `apps/nestjs-backend/src/features/base-node/base-node.service.ts` - table resource branch at lines 495-506. `packages/v2/core/src/commands/CreateTableCommand.ts` - command input creation at lines 134-180. `packages/v2/core/src/commands/CreateTableHandler.ts` - event publishing at lines 223-229.
**High-Level Implementation Plan:**
1. Add an optional source field to the shared create-table schema in `packages/openapi/src/table/create.ts:69-108`.
2. Map UI create paths to source values: blank menu, direct add-table, import/template if applicable.
3. Thread the source through legacy and v2 compatibility mapping.
4. Add the source to the relevant domain/event/audit payload, preserving old behavior when omitted.
5. Add tests around v2 command mapping and backend compatibility.
**Tips:**
- Optional fields are safer for compatibility.
- Search event patterns under `apps/nestjs-backend/src/event-emitter`.
- v2 command inputs should validate unknown data before handlers run, as in `packages/v2/core/src/commands/CreateTableCommand.ts:134-180`.
**What Could Go Wrong:**
- Existing clients fail because a new field is required.
- Source is recorded for one create path but missing for another.
- Domain event DTO mapping omits the new field.
**Stretch Goal:** Add a filter in an admin/audit UI for creation source.
**Connects To:** Story 9, because both require full-stack schema and persistence thinking.

## Story 9: Add an Optional Table Description During Creation
**Difficulty:** Hard
**Estimated Time:** 10 hours
**Skills You'll Practice:** schema changes, UI form design, backend validation, persistence
**The Story:** As a base owner, I want to enter an optional table description when creating a blank table so that collaborators know what the table is for.
**Acceptance Criteria:**
- [ ] Blank table creation UI allows entering an optional description.
- [ ] Description is sent through the existing create-table contract.
- [ ] Description is persisted on `TableMeta`.
- [ ] Existing no-description create flows still work.
- [ ] Tests cover schema/route/service behavior.
**Files You'll Likely Touch:** `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx` - current blank create is one click at lines 58-70. `packages/openapi/src/table/create.ts` - `description` exists in table schema at lines 32-34 and create request shape at lines 69-99. `apps/nestjs-backend/src/features/table/table.service.ts` - legacy persistence writes `description` at lines 120-135. `packages/v2/core/src/commands/CreateTableCommand.ts` and related v2 mappers if v2 table creation currently drops description.
**High-Level Implementation Plan:**
1. Replace or augment one-click blank create with a small dialog that captures name and description.
2. Reuse existing `description` support from `packages/openapi/src/table/create.ts:32-34` and `packages/openapi/src/table/create.ts:69-99`.
3. Pass description into `createNode` for table resources.
4. Confirm legacy `TableService` persists it through `data.description` in `apps/nestjs-backend/src/features/table/table.service.ts:120-135`.
5. Trace v2 mapper to ensure description is preserved.
6. Add frontend and backend tests.
**Tips:**
- Keep description optional and nullable-compatible.
- Do not disrupt import menu items in `apps/nextjs-app/src/features/app/blocks/base/base-side-bar/BaseNodeAddResourceButton.tsx:149-174`.
- Check that `tableRoSchema` already includes `description`.
**What Could Go Wrong:**
- Dialog adds too much friction for quick create.
- v2 path ignores description while legacy persists it.
- Description validation differs between frontend and backend.
**Stretch Goal:** Show description in a table info panel.
**Connects To:** Story 10, because both require thinking about product workflow and architecture impact.

## Story 10: Design a Cached Base Node Tree Read Model
**Difficulty:** Expert
**Estimated Time:** 16+ hours
**Skills You'll Practice:** architecture design, caching, invalidation, permissions, performance testing
**The Story:** As a user with a large base, I want the sidebar tree to load quickly so that navigation remains responsive as bases grow.
**Acceptance Criteria:**
- [ ] Design document explains cache key, permission scope, invalidation events, and fallback behavior.
- [ ] Backend caches base node tree reads without serving unauthorized nodes.
- [ ] Create, update, move, and delete base-node operations invalidate or update the cache.
- [ ] Tests cover cache hit, miss, invalidation, and permission isolation.
- [ ] Performance measurement shows improvement on a large synthetic tree.
**Files You'll Likely Touch:** `apps/nestjs-backend/src/features/base-node/base-node.service.ts` - creates nodes and emits presence in lines 437-467. `apps/nestjs-backend/src/features/base-node/base-node.controller.ts` - node read/create routes around lines 63-157. `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts` - permission resource checks at lines 31-129. `apps/nestjs-backend/src/performance-cache` - existing performance cache tooling and tests, including `apps/nestjs-backend/src/performance-cache/performance-cache.decorator.spec.ts:142-322`. `apps/nextjs-app/src/features/app/layouts/BaseLayout.tsx` - sidebar/base-node provider usage at lines 108-114.
**High-Level Implementation Plan:**
1. Write a short design doc under `docs/` naming cache key shape, permission boundaries, invalidation triggers, and telemetry.
2. Identify current base-node read method and route.
3. Add cache around read model only after permission scope is accounted for.
4. Invalidate/update cache in create/update/move/delete paths, starting with create in `apps/nestjs-backend/src/features/base-node/base-node.service.ts:437-467`.
5. Add tests for hit/miss/invalidation/permission isolation.
6. Add a benchmark or synthetic test for large tree load.
**Tips:**
- Never cache permissioned data without user/role/share/template context in the key.
- Existing session/bearer/template/share complexity is visible in `apps/nestjs-backend/src/features/auth/guard/permission.guard.ts:21-129`.
- Presence updates are not the same as cache invalidation.
- Keep fallback behavior: if cache fails, DB read should still work.
**What Could Go Wrong:**
- Cache serves nodes across users or share contexts.
- Tree updates become stale after create/move/delete.
- Cache invalidation runs before transaction commit.
**Stretch Goal:** Expose cache metrics in existing observability/logging.
**Connects To:** Future architecture work, because this story forces you to design around scale, permissions, and operational safety.

