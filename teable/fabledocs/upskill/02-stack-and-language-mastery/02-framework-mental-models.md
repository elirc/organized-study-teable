# Framework Mental Models

## NestJS: a DI container with a request pipeline

Mental model: Nest is (1) a dependency-injection container that wires classes at boot, and (2) a per-request pipeline: **middleware → guards → interceptors → pipes → handler → interceptors → filters**.

Read one route and identify every stage: [record-open-api.controller.ts L72-L150](../../../apps/nestjs-backend/src/features/record/open-api/record-open-api.controller.ts#L72-L150):
- Guards: `V2FeatureGuard` (canary decision), the global auth guard, `PermissionGuard` behind `@Permissions('record|update')`.
- Interceptors: `V2IndicatorInterceptor` (response marking).
- Pipes: `ZodValidationPipe(updateRecordRoSchema)`, `TqlPipe`, `FieldKeyPipe` — validation *and* normalization before the handler sees data.
- The handler is thin; work lives in services. That thinness is the pattern to copy.

DI subtleties worth knowing here:
- Provider factories: the storage adapter is chosen at boot by config ([storage.ts L19-L41](../../../apps/nestjs-backend/src/features/attachments/plugins/storage.ts#L19-L41)) — swap implementations without touching consumers.
- `@Optional()` dependencies: [share-db.service.ts L56](../../../apps/nestjs-backend/src/share-db/share-db.service.ts#L43-L57) takes metrics optionally — feature works without observability wiring.
- The v2 packages use their own lightweight DI ([packages/v2/di](../../../packages/v2/di)) so the core stays framework-free — hexagonal discipline.

Failure modes: circular module imports (Nest's classic); providers doing IO in constructors (see the `setImmediate` dodge in [ComputedUpdatePollingService.ts L107-L117](../../../packages/v2/adapter-table-repository-postgres/src/record/computed/worker/ComputedUpdatePollingService.ts#L107-L117)); request-scoped providers silently making everything request-scoped (Teable avoids them via CLS).

## Next.js (pages router): the frontend is a client of the same API

[apps/nextjs-app/src/pages](../../../apps/nextjs-app/src/pages) is a pages-router app (`_app.tsx`, file-based routes like `share/[shareId]`, `base`, `space`). There are no React Server Components here; data flows through react-query + the SDK over HTTP/websocket to the Nest backend (dev proxy in [proxy.ts](../../../apps/nextjs-app/src/proxy.ts)). SSR is used for shell/first paint; the grid is client-rendered canvas.

Transferable: pages router vs app router is an interview staple. Be able to say: this app predates RSC adoption; its realtime, canvas-heavy UI benefits little from server components, so migration pressure is low — a *judgment*, not a fashion statement.

## React: three kinds of state, three owners

This frontend runs **three state systems side by side**, and the boundaries are the lesson:

| State kind | Owner | Example |
| --- | --- | --- |
| Server cache (request/response) | @tanstack/react-query 5 ([sdk package.json](../../../packages/sdk/package.json#L86)) | space/base lists, settings |
| Live collaborative documents | ShareDB client connection + SDK context ([use-connection.ts](../../../packages/sdk/src/hooks/use-connection.ts), [context/record](../../../packages/sdk/src/context)) | records, fields, views — pushed, not polled |
| Local UI state | zustand ([sdk package.json](../../../packages/sdk/package.json#L148)) + component state | selection, dialogs, grid scroll |

Junior mistake this architecture prevents: putting live records in react-query and polling. The realtime docs *invalidate themselves* via subscriptions; react-query is reserved for request-shaped data. When you see both libraries in one app, always ask "which data is push, which is pull?"

Hooks worth reading as models: [use-records.ts](../../../packages/sdk/src/hooks/use-records.ts) and [use-infinite-records.ts](../../../packages/sdk/src/hooks/use-infinite-records.ts) (windowed live data), [use-presence.ts](../../../packages/sdk/src/hooks/use-presence.ts) (collaborator cursors), [use-deep-compare-memoize.ts](../../../packages/sdk/src/hooks/use-deep-compare-memoize.ts) (an honest admission that dependency arrays compare by reference).

## The canvas grid: when React stops being the renderer

The grid ([packages/sdk/src/components/grid](../../../packages/sdk/src/components/grid)) draws cells on a `<canvas>` instead of DOM. Why: 100k rows × 20 columns as DOM nodes dies; canvas plus virtualization ([@tanstack/react-virtual](../../../packages/sdk/package.json#L88)) keeps frame budgets. React still owns lifecycle/composition; imperative drawing owns pixels.

Transferable: "how would you render a huge table?" → virtualization first, canvas when cell count × styling defeats even virtual DOM rows. Costs you must name: accessibility (screen readers see nothing — check what a11y affordances the grid layers on), custom hit-testing, you re-implement text ellipsis/IME/selection.

## Effects and stale closures in a realtime app

Subscription hooks must (1) subscribe on mount, (2) unsubscribe on cleanup, (3) not capture stale doc references. The SDK centralizes this in context providers ([packages/sdk/src/context/use-instances/useInstances.ts](../../../packages/sdk/src/context/use-instances/useInstances.ts) — note the reducer + opListener siblings in that folder) rather than sprinkling `useEffect` per component — the pattern: *one place owns the connection lifecycle; everything else consumes context*.

```tsx
// Illustrative fake code: not from this repo
// Stale-closure bug an interviewer will show you:
useEffect(() => {
  socket.on('op', () => setCount(count + 1)); // captures count at subscribe time
  return () => socket.off('op');
}, []); // count is stale forever → use setCount(c => c + 1) or include deps
```

## Drills

1. For the PATCH record route, write the full pipeline order (guard/interceptor/pipe/handler) and which class implements each stage. Check yourself against the decorators.
2. Open [use-records.ts](../../../packages/sdk/src/hooks/use-records.ts); classify every piece of state it touches into the three-owner table above.
3. Find one zustand store in [packages/sdk/src/store](../../../packages/sdk/src/store) or [apps/nextjs-app/src/store](../../../apps/nextjs-app/src/store) and argue why it isn't react-query or realtime data.

Self-grade — Basic: correct pipeline order. Solid: three-state classification with reasons. Strong: you can defend the canvas decision with its accessibility cost.

## Interview angle

- "Guards vs middleware vs interceptors in Nest?" → the PATCH route walkthrough. ([08/01](../08-interview-prep/01-js-ts-node-deep-dive.md))
- "How do you manage server state in React?" → three-owner table; push vs pull. ([08/02](../08-interview-prep/02-frontend-framework-questions.md))
- "Render 100k rows?" → virtualization → canvas, with costs. ([08/02](../08-interview-prep/02-frontend-framework-questions.md))
- "Stale closure?" → the fake snippet above, plus where this SDK avoids it structurally.
