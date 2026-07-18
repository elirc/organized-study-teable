# Frontend Framework Q-Cards

Twelve cards on the repo's React/Next stack. Answer aloud; cite a real component when you can.

---

## Q1: Render vs commit in React.
Testing: mental model.
Anchor: SDK components ([packages/sdk/src/components](../../../packages/sdk/src/components)).
Junior: "React re-renders on state change."
Mid adds: render computes the virtual tree (pure, may run multiple times); commit applies DOM changes. Side effects belong in effects, not render.
Senior includes: the grid sidesteps commit for cells by drawing to canvas ([grid](../../../packages/sdk/src/components/grid)) — React owns lifecycle, imperative code owns pixels.
Follow-up: why must render be pure?
Drill: name one thing that must never happen in render body.

---

## Q2: `useEffect` — dependency arrays and cleanup.
Testing: effects correctness.
Anchor: subscription lifecycle in [context/use-instances/useInstances.ts](../../../packages/sdk/src/context/use-instances/useInstances.ts).
Junior: "Runs after render; deps control re-runs."
Mid adds: missing deps → stale closures; missing cleanup → leaked subscriptions. The SDK centralizes subscribe/unsubscribe in context so components don't each manage it.
Senior includes: effects for *synchronization with external systems* (websockets), not for derived state; cleanup runs before the next effect and on unmount — critical for realtime subscriptions.
Follow-up: what breaks if you omit the cleanup on a socket subscription?
Drill: write a correct subscribe/unsubscribe effect.

---

## Q3: How do you manage server state in React?
Testing: data-fetching architecture.
Anchor: three-owner model — react-query + ShareDB + zustand ([sdk package.json L86, L148](../../../packages/sdk/package.json#L86); [02/02](../02-stack-and-language-mastery/02-framework-mental-models.md)).
Junior: "useState + useEffect + fetch."
Mid adds: server cache (react-query) ≠ client UI state (zustand) ≠ live documents (ShareDB, pushed). Teable runs all three with clear boundaries.
Senior includes: the key question is push vs pull — live records self-invalidate via subscriptions, so they don't belong in polled react-query; putting them there would be the classic mistake this architecture avoids.
Follow-up: which data goes in which system, and why?
Drill: classify records, space list, and grid selection into the three owners.

---

## Q4: Render a table with 100k rows.
Testing: performance.
Anchor: canvas grid + [@tanstack/react-virtual](../../../packages/sdk/package.json#L88).
Junior: "Paginate."
Mid adds: virtualization renders only visible rows; for very high cell counts, canvas beats even virtual DOM.
Senior includes: costs of canvas — accessibility (screen readers see nothing without extra work), custom hit-testing, re-implementing selection/IME/ellipsis. A judgment: canvas is worth it *here* because it's the product's core surface.
Follow-up: what do you lose going to canvas?
Drill: name two accessibility mitigations for a canvas grid.

---

## Q5: Optimistic UI updates.
Testing: UX + consistency.
Anchor: realtime write path; `x-window-id` correlation ([record-open-api.controller.ts L145](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L145)).
Junior: "Update UI before the server responds."
Mid adds: apply locally, reconcile on server confirmation/broadcast, roll back on failure. Teable shows the edit immediately, then the post-commit op confirms it.
Senior includes: with realtime, the server's op is the source of truth; conflicts resolve via version/transform; the window id keeps *your* undo separate from a collaborator's.
Follow-up: how do you roll back a failed optimistic write?
Drill: describe the reconcile step when the server rejects.

---

## Q6: Stale closures in event handlers.
Testing: a common bug.
Anchor: conceptual; avoided structurally in the SDK.
Junior: "?"
Mid adds: a handler registered in an effect with `[]` deps captures first-render values forever; use functional updates or a ref.
Senior includes: why centralizing the connection in context (one owner) avoids sprinkling fragile effects across components.
Follow-up: functional setState vs ref — when each?
Drill: fix a stale-closure counter.

---

## Q7: Next.js pages router vs app router / RSC.
Testing: framework currency.
Anchor: [apps/nextjs-app/src/pages](../../../apps/nextjs-app/src/pages) (pages router, no RSC).
Junior: "App router is newer."
Mid adds: pages router = file routes + `getServerSideProps`; app router adds RSC/streaming. Teable uses pages router; its realtime canvas UI is client-heavy, so RSC buys little.
Senior includes: that's a *judgment*, not lag — migration pressure is low when your UI is a live client app; SSR here is for shell/first paint, data flows over HTTP/websocket to Nest.
Follow-up: when would RSC actually help this app?
Drill: argue for staying on pages router in one sentence.

---

## Q8: Memoization — `useMemo`/`useCallback`/`React.memo`.
Testing: perf tools + their cost.
Anchor: [use-deep-compare-memoize.ts](../../../packages/sdk/src/hooks/use-deep-compare-memoize.ts).
Junior: "They cache to avoid recompute."
Mid adds: they trade memory + comparison cost for fewer recomputes/renders; only worth it for expensive work or referential stability needs. Reference-equality deps misfire on objects — hence a deep-compare memo hook here.
Senior includes: premature memoization adds complexity and can hurt; measure first; the real fix is often stable references, not more memos.
Follow-up: why can `useMemo` make things slower?
Drill: identify when a `useCallback` is pointless.

---

## Q9: Forms and validation on the client.
Testing: shared-contract reuse.
Anchor: Zod schemas in [packages/openapi](../../../packages/openapi/src) usable on both sides.
Junior: "Validate on submit."
Mid adds: reuse the *same* Zod schema client and server — client validation for UX, server validation for trust; never trust the client.
Senior includes: the server is the security boundary; client validation is a convenience that can be bypassed; one schema keeps them consistent.
Follow-up: why validate on the server if the client already did?
Drill: show how one schema serves both.

---

## Q10: Accessibility basics you'd check in a PR.
Testing: a11y awareness.
Anchor: grid/toolbar components in [packages/sdk/src/components](../../../packages/sdk/src/components).
Junior: "Alt text."
Mid adds: labels/roles on interactive elements, keyboard navigation, focus management, color contrast; canvas UIs need explicit a11y affordances.
Senior includes: the canvas grid is the hard case — it must layer ARIA/keyboard support because the DOM has nothing to announce.
Follow-up: how would you make a canvas grid keyboard-navigable?
Drill: list three a11y checks for a new dialog.

---

## Q11: Component/state placement (lifting state).
Testing: React architecture.
Anchor: SDK context providers ([packages/sdk/src/context](../../../packages/sdk/src/context)).
Junior: "Put state in the component that uses it."
Mid adds: lift to the lowest common ancestor of consumers; cross-cutting live data belongs in context, not prop-drilled. Teable puts connection/records/fields in context.
Senior includes: over-lifting causes wide re-renders; context value churn re-renders all consumers — split contexts or memoize the value.
Follow-up: downside of one giant context?
Drill: decide where "selected cell" state lives.

---

## Q12: Hydration and SSR pitfalls.
Testing: Next.js depth.
Anchor: `_app.tsx`, `_document.tsx` in [pages](../../../apps/nextjs-app/src/pages); `use-is-hydrated.ts` in the SDK ([hooks](../../../packages/sdk/src/hooks)).
Junior: "SSR renders on the server first."
Mid adds: server and client HTML must match or React warns/re-renders; realtime/client-only data must wait for hydration (hence an `is-hydrated` hook).
Senior includes: reading `window`/localStorage during render breaks SSR; gate client-only work behind a hydration flag; realtime subscriptions start post-hydration.
Follow-up: why does a hydration mismatch happen and how do you fix it?
Drill: explain what `use-is-hydrated` guards.

---

## Rehearsal

Pick a real component, open it, and answer Q1–Q3 about *that* component. Answering about code you're looking at is exactly the "practical coding + deep-dive" interview format.
