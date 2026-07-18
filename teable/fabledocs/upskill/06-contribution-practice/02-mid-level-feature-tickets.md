# Mid-Level Feature Tickets

Twelve cross-layer tickets: each touches schema/API/UI/tests and requires a **design note before code**. Include risk + rollback. These are the "modify safely across layers" rung.

Format per ticket: Story · Design-note prompts · Layers touched · Risk · Rollback · Tests · Reject-if · Interview story.

---

### M1 — Record-level "favorite/star" per user
Story: users star records for quick access.
Design note: is a star a record field (no — it's per-user) or a join table? (Model like [PinResource L99](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L99).) Where does authz live?
Layers: new Prisma model + migration; openapi contract; controller+service; SDK hook + UI toggle; e2e.
Risk: per-user data leaking across users. Rollback: additive table, drop safely. Tests: cross-user isolation e2e.
Reject-if: storing per-user state on the shared record.
Interview story: "Designed a per-user feature without polluting shared entities."

---

### M2 — Field description tooltips end to end
Story: show a field's description in the grid header.
Design note: `Field.description` already exists ([schema L195](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L192-L229)) — so this is read-path only. Which Vo carries it? Is it already returned?
Layers: openapi Vo (confirm), SDK field model, grid header UI, test.
Risk: low (read-only). Rollback: UI-only revert. Tests: field Vo includes description; UI renders.
Reject-if: adding a redundant column.
Interview story: "Shipped a small UX win by tracing an existing field through to the UI."

---

### M3 — Bulk record archive (soft) with restore
Story: archive many records, restore from trash.
Design note: reuse [Trash/RecordTrash L645-679](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L645-L679) and the existing delete/restore path ([features/trash](../../../apps/nestjs-backend/src/features/trash)). Is archive == soft delete or a distinct state?
Layers: contract, service (reuse trash), UI multi-select action, e2e.
Risk: restore must re-establish row order + link FKs. Rollback: feature-flag the UI. Tests: archive→restore round-trip preserves order + links.
Reject-if: hard delete; forgetting link cleanup.
Interview story: "Reused the trash subsystem instead of building a parallel one."

---

### M4 — Webhook on record change (durable delivery)
Story: POST to a user URL when records change.
Design note: **must** use an outbox, not a post-commit fire-and-forget (why? crash durability — [03/04](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md)). SSRF: validate target URL. Retries + dead-letter.
Layers: new outbox-backed table/worker (model on [ComputedUpdateOutbox](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L231-L266)); contract; UI config; e2e incl. failure/retry.
Risk: SSRF, retry storms, at-least-once duplicates. Rollback: disable worker. Tests: delivery, retry, dead-letter, SSRF rejection.
Reject-if: inline HTTP call in the request; no idempotency key for consumers.
Interview story: "Built durable webhook delivery with retries and SSRF protection."

---

### M5 — Per-view "last viewed" timestamp
Story: show when a user last opened a view.
Design note: [UserLastVisit L812](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L812) may already model this — extend, don't duplicate. Write frequency vs value (debounce?).
Layers: reuse/extend model; lightweight write endpoint; UI badge; test.
Risk: write amplification on every open. Rollback: drop the write. Tests: debounced write; per-user isolation.
Reject-if: writing on every render.
Interview story: "Balanced write cost against feature value with debouncing."

---

### M6 — Comment mention notifications
Story: @mention in a comment notifies the user.
Design note: [Comment L740](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L740) + [Notification L518](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L518) exist; wire mention-parse → notification. Idempotency (edit re-notifies?).
Layers: comment service parse; notification create; realtime; UI; e2e.
Risk: notification spam on edit; mentioning users without access. Rollback: feature flag. Tests: mention creates one notification; no-access mention blocked.
Reject-if: notifying on every edit; leaking record existence to non-collaborators.
Interview story: "Shipped mentions with access checks and idempotent notifications."

---

### M7 — Export a view to CSV respecting filters/columns
Story: download the current view as CSV.
Design note: reuse [features/export](../../../apps/nestjs-backend/src/features/export); the export **must** apply the same clamp as the share/read path (columns, filters). Streaming for large tables.
Layers: contract, export service, UI button, e2e.
Risk: exporting hidden columns (same class as R7). Rollback: UI hide. Tests: hidden column absent from CSV; filter applied.
Reject-if: exporting raw table ignoring the view.
Interview story: "Ensured export honored the same projection as the UI to avoid a leak."

---

### M8 — Field default values
Story: new records get a field's default.
Design note: where do defaults apply — create-record service or DB? Interaction with computed fields (defaults don't apply to computed). Migration to store default in `Field.options`.
Layers: options schema, create-record service, UI config, e2e.
Risk: defaults fighting typecast; computed fields. Rollback: ignore the option. Tests: default applied on create, skipped when value provided.
Reject-if: applying defaults to computed fields.
Interview story: "Added defaults while respecting the computed-field boundary."

---

### M9 — Rate-limit share-password attempts
Story: throttle brute force on share auth.
Design note: does a limiter exist (turnstile? [auth/turnstile](../../../apps/nestjs-backend/src/features/auth/turnstile))? Per-IP vs per-share. Fail-closed vs open.
Layers: middleware/guard, config, e2e.
Risk: locking out legitimate users; distributed brute force. Rollback: raise limits. Tests: N failures → throttled; reset window.
Reject-if: fail-open limiter (bypassed on limiter error).
Interview story: "Added rate limiting to a public auth endpoint, fail-closed."

---

### M10 — Duplicate a view with its config
Story: clone a view including filter/sort/columnMeta.
Design note: reuse [features/database-view](../../../apps/nestjs-backend/src/features/database-view) duplicate logic if present; copy `shareId`? (No — new view must not inherit the share.)
Layers: contract, service, UI, e2e.
Risk: leaking the source's share link. Rollback: additive. Tests: config copied, share NOT copied.
Reject-if: copying `shareId`/`shareMeta`.
Interview story: "Cloned config safely without copying a security-sensitive share link."

---

### M11 — Record-count badge per view (cached)
Story: show live-ish record counts on views.
Design note: exact vs approximate; cache + invalidation on writes (reuse the cache-clear in [share-db.service.ts L96-100](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L96-L100)). Realtime update vs poll.
Layers: aggregation query, cache, SDK hook, UI, e2e.
Risk: stale counts; expensive count on huge tables. Rollback: hide badge. Tests: count updates after write; cache invalidated.
Reject-if: `COUNT(*)` on every render with no cache.
Interview story: "Added cached counts with correct invalidation."

---

### M12 — API-token scope for a new endpoint
Story: allow a token to call a new export endpoint.
Design note: how do token scopes gate routes ([permission.guard.ts L246-254](../../../apps/nestjs-backend/src/features/auth/guard/permission.guard.ts#L246-L254))? Add the scope least-privilege.
Layers: scope definition ([AccessToken](../../../packages/db-main-prisma/prisma/postgres/schema.prisma#L535)), route flag, docs, e2e.
Risk: over-broad scope; token reaching unintended routes. Rollback: remove scope. Tests: token with scope allowed, without denied.
Reject-if: reusing a broad existing scope.
Interview story: "Extended our token permission model with a least-privilege scope."

---

## Working method

For each: write the design note **first** (1 page — problem, options, choice, risk, rollback, test plan) using the RFC template in [07/02](../07-career-and-collaboration/02-writing-prs-and-rfcs.md). Get it reviewed (or self-review) before code. That "design before code" habit is the single clearest mid-level signal in interviews and PRs. Self-grade — Solid: design note covers risk + rollback + tests. Strong: it names what a maintainer would push back on and pre-answers it.
