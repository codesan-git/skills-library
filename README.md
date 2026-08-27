# skills-library

Personal catalog of Claude Code skills. Discovery requires each skill flat at
`.claude/skills/<name>/SKILL.md`, so this list is purely for humans browsing
the repo — grouping is by category, not by folder.

When adopting into a project, don't copy the whole catalog into one shared
`.claude/skills`. Place each skill under the `.claude/skills/` of the
package/app it actually applies to (directory-scoped skills), e.g.
`apps/web/.claude/skills/vue/` and `apps/api/.claude/skills/api-auth/` in a
monorepo. That way irrelevant skills never surface in the wrong package, and
descriptions can stay stack-conditioned ("only when X is installed") instead
of hardcoding a specific project's name.

## Frontend — Vue framework

- `vue` — Composition API / SFC / reactivity syntax reference
- `vue-architecture` — component-splitting and composable-boundary workflow
- `vue-router` — navigation guards, route params, lifecycle gotchas
- `pinia` — typed stores, getters, actions
- `vueuse-functions` — VueUse composables (requires `@vueuse/core`)
- `nuxt` — SSR/full-stack Nuxt guidance (only if the project runs on Nuxt)

## Frontend — build & tooling

- `vite` — config, plugins, SSR, Rolldown migration
- `antfu` — pnpm-based tooling conventions (skip on npm/yarn projects)
- `tsdown` — library bundler (only for publishable npm packages)
- `turborepo` — monorepo task pipelines (only with `turbo.json`)

## Frontend — testing

- `vitest` — generic runner API (config, mocking, coverage)
- `vue-testing` — Vue Test Utils, component tests, Playwright E2E

## Frontend — design & docs

- `warm-pastel-ui` — "latte" pastel design tokens and component conventions
- `web-design-guidelines` — accessibility/UX review checklist
- `vitepress` — docs site guidance (only for VitePress projects)
- `slidev` — Markdown/Vue presentation decks

## Backend — Go + Echo API

- `api-modular` — NestJS-style dto/entity/repository/service/handler layout
- `api-auth` — bcrypt + JWT access/refresh token flows
- `api-rbac` — role × resource × action permission matrix
