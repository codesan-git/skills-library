---
name: nuxt
description: "Nuxt full-stack framework guidance (SSR, auto-imports, file-based routing, server routes). Only relevant when the project actually runs on Nuxt — skip for plain Vite+Vue SPAs."
---

# Nuxt

Nuxt is a full-stack Vue framework that provides server-side rendering, file-based routing, auto-imports, and a powerful module system. It uses Nitro as its server engine for universal deployment across Node.js, serverless, and edge platforms.

The skill is based on Nuxt 4.x, generated at 2026-06-22.

**Nuxt 4 note:** the default `srcDir` is `app/` — Vue app code (`app.vue`, `components/`, `composables/`, `pages/`, etc.) lives under `app/`, while `server/`, `shared/`, `public/`, `modules/`, `layers/` and `nuxt.config.ts` stay at the project root. The `~`/`@` aliases now point at `app/`; use `~~`/`@@` for the root.

## Core

| Topic | Description |
| --- | --- |
| Directory Structure | Nuxt 4 `app/` srcDir, `shared/`, aliases, conventions |
| Configuration | nuxt.config.ts, app.config.ts, aliases, compatibilityVersion, experimental |
| CLI Commands | Dev server, build, generate, preview, and utility commands |
| Routing | File-based routing, dynamic routes, named views, layout props, middleware |
| Data Fetching | useFetch, useAsyncData, $fetch, createUseFetch factories, caching |
| Modules | Creating and using Nuxt modules, Nuxt Kit utilities |
| Deployment | Platform-agnostic deployment with Nitro, Vercel, Netlify, Cloudflare |

## Features

| Topic | Description |
| --- | --- |
| Composables Auto-imports | Vue/Nuxt composables, custom composables, `shared/`, useAnnouncer |
| Components Auto-imports | Component naming, lazy loading, hydration strategies |
| Built-in Components | NuxtLink, NuxtPage, NuxtLayout, NuxtAnnouncer, ClientOnly, and more |
| State Management | useState composable, SSR-friendly state, Pinia integration |
| Server Routes | API routes, server middleware, Nitro server engine |

## Rendering

| Topic | Description |
| --- | --- |
| Rendering Modes | Universal (SSR), client-side (SPA), hybrid rendering, route rules |

## Best Practices

| Topic | Description |
| --- | --- |
| Data Fetching Patterns | Efficient fetching, caching, parallel requests, error handling |
| SSR & Hydration | Avoiding context leaks, hydration mismatches, composable patterns |

## Advanced

| Topic | Description |
| --- | --- |
| Layers | Extending applications with reusable layers |
| Lifecycle Hooks | Build-time, runtime, and server hooks |
| Module Authoring | Publishable modules with Nuxt Kit, keyed composables, dependencies |
