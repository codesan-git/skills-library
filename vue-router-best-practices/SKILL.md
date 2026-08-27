---
name: vue-router-best-practices
description: Vue Router 4 patterns covering navigation guards, route params, and route lifecycle interactions.
---

# Vue Router Best Practices

Vue Router best practices, common gotchas, and navigation patterns.

## Navigation Guards

- **Param change on same route**: navigating between different params of the same route does
  not re-run route-level guards by default — watch `route.params` inside the component or key
  the component by param to force a remount.
- **beforeRouteEnter without instance**: `this` is unavailable there; pass data into the
  component via `next(vm => ...)`.
- **Async guards**: always `await` API calls inside guards; forgetting to call `next()` (or
  return a value) leaves navigation hanging.
- **Infinite redirect loops**: guard the redirect target with an explicit condition
  (e.g. only redirect when `!to.matched.some(...)`), never redirect unconditionally.
- **Deprecated `next()`**: prefer the return-value form of guards; the `next` callback style
  is legacy.

## Route Lifecycle

- **Stale data on param change**: reuse of the same component across param changes skips
  lifecycle hooks — watch `route.params` and refetch, or key the component by param.
- **Listener cleanup**: remove window/document listeners in `onBeforeUnmount`/`onUnmounted`
  so navigating away doesn't leak handlers.

## Setup

- **Production SPA**: use `createWebHistory` + route-level code splitting
  (`component: () => import(...)`) for lazy-loaded routes.

## References

- Vue Router Documentation: https://router.vuejs.org
