---
name: vue-testing
description: Vue testing guidance using Vitest, Vue Test Utils, component testing, mocking, and Playwright E2E. Pairs with the "vitest" skill for generic runner/API details.
---

# Vue Testing Best Practices

Vue.js testing best practices, patterns, and common gotchas.

## Testing

- **Infrastructure**: use Vitest + Vue Test Utils for component tests (`mount`/`shallowMount`).
- **Black-box approach**: test public behavior (props in, events/rendered output out), not
  component internals — refactoring internals shouldn't break tests.
- **Race conditions**: `await flushPromises()` after async actions before asserting.
- **Composables with lifecycle/inject**: test through a wrapper component or a helper host
  (e.g. `effectScope` + `createApp`), since lifecycle hooks need a component context.
- **"injection Symbol(pinia) not found"**: call `createTestingPinia()` (from `@pinia/testing`)
  or `setActivePinia(createPinia())` before mounting components that use stores.
- **Async setup**: wrap in `<Suspense>` or await setup; `flushPromises()` after mount.
- **Snapshots only**: snapshot tests pass even when behavior breaks — assert behavior
  (rendered text, emitted events) alongside or instead of snapshots.
- **E2E**: Playwright is the recommended end-to-end framework for Vue apps.
- **Computed styles / real DOM events**: use a browser-based runner (jsdom has limitations);
  Playwright component tests cover these.
- **defineAsyncComponent**: `flushPromises()` (or wait for the resolve) before asserting;
  stub async components when they're not under test.
- **Teleported modals**: query the teleport destination (e.g. `document.body`) instead of the
  wrapper root.

## References

- Vue.js Testing Guide: https://vuejs.org/guide/scaling-up/testing
- Vue Test Utils: https://test-utils.vuejs.org
- Vitest Documentation: https://vitest.dev
- Playwright Documentation: https://playwright.dev
