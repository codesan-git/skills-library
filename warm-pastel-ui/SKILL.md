---
name: warm-pastel-ui
description: Design tokens, visual language, and component conventions for building warm pastel "latte" light UIs. Use this when creating or styling UI components, pages, dashboards, or themes in any framework (Vue, React, Nuxt, Svelte, etc.) so the look stays consistent.
---

# Warm Pastel UI

A warm, pastel, light interface aesthetic: latte background, ivory surfaces, one soft
orange accent, and muted semantic state colors. Build everything from a small set of
recurring primitives — buttons, forms, cards/tables, modals, confirmation dialogs,
toasts, pagination, badges/banners, and empty states.

## When to use

- Creating a new page, screen, dashboard, or component.
- Styling or theming an existing app to match this look.
- Choosing colors, radii, shadows, spacing, or typography.
- Rebuilding the same visual concept in a different framework.

## Core principles

- Warm latte page background, white/ivory surfaces, soft borders, generous radii.
- One primary accent (orange pastel) used sparingly for the main action and active states.
- Semantic states (success/danger/warning/info) are **tinted backgrounds with dark text**,
  not solid saturated fills.
- System font stack; `0.875rem` base for data-dense UI, `1.5rem/700` for page titles.
- Always visible focus ring (`--shadow-ring`); labels on inputs; `aria-*` on icon-only
  buttons; `role="alert"` on banners.

## Design tokens

Drop this into global CSS. A ready-to-use copy lives in `base.css`.

```css
:root {
  /* Surfaces — warm latte */
  --color-bg: oklch(97.2% 0.008 85);
  --color-surface: oklch(100% 0.004 85);
  --color-border: oklch(87.5% 0.02 85);

  /* Text */
  --color-text: oklch(31% 0.045 275);
  --color-text-muted: oklch(47% 0.035 275);

  /* Primary — orange pastel */
  --color-primary: oklch(80% 0.115 58);
  --color-primary-hover: oklch(74% 0.125 52);
  --color-primary-text: oklch(26% 0.055 58);
  --color-primary-muted: oklch(93.5% 0.045 58);
  --color-primary-focus: oklch(78% 0.11 58 / 0.25);

  /* Semantic states — tinted bg + dark text */
  --color-success: oklch(76.5% 0.105 152); --color-success-bg: oklch(93.5% 0.04 152);
  --color-danger: oklch(71.5% 0.125 22);   --color-danger-bg: oklch(94% 0.038 22);
  --color-warning: oklch(84.5% 0.11 88);   --color-warning-bg: oklch(94% 0.06 88);
  --color-info: oklch(73.5% 0.095 235);    --color-info-bg: oklch(94% 0.035 235);

  /* Radii & shadows */
  --radius-sm: 0.375rem; --radius-md: 0.5rem; --radius-lg: 0.75rem; --radius-xl: 1rem;
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.08), 0 2px 4px -2px rgb(0 0 0 / 0.06);
  --shadow-ring: 0 0 0 3px var(--color-primary-focus);

  color-scheme: light;
}
```

Remaining tokens (elevated/muted surfaces, border-light, text-faint, state text/border
variants, accent, contrast, etc.) live in `base.css` — that file is the single source of
truth for the full token set. Reference it instead of duplicating values inline.

## Spacing & typography

- Page padding: `1.5rem`.
- Card radius: `var(--radius-xl)`; inner controls use `--radius-lg` or `--radius-md`.
- Page title: `1.5rem` / `700`; section label: `0.875rem` / `600`.
- Table header: `0.75rem`, uppercase, `letter-spacing: 0.04em`, background
  `var(--color-primary-muted)`.
- Muted/secondary text uses `--color-text-muted`; faint hints use `--color-text-faint`.

## Component recipes

### Buttons

- Base `.btn`: inline-flex, centered, gap `0.5rem`, padding `0.5rem 1rem`, `0.875rem`,
  `font-weight 500`, surface bg, `1px solid var(--color-border)`, radius `--radius-lg`.
- `.btn-primary`: primary bg + `--color-primary-text`, `box-shadow: var(--shadow-sm)`.
- `.btn-secondary`: `--color-bg-muted` bg.
- `.btn-danger` / `.btn-warning`: tinted bg + dark semantic text + matching border.
- Hover darkens slightly; `:focus-visible` uses `box-shadow: var(--shadow-ring)`.
- Disabled: `opacity: 0.5; cursor: not-allowed`.

### Forms

- Inputs/select/textarea: `0.5rem 0.75rem` padding, `0.9375rem`, surface bg, border,
  radius `--radius-lg`, `outline: none`.
- Focus: border `--color-primary` + `box-shadow: 0 0 0 3px var(--color-primary-focus)`.
- Checkbox: `accent-color: var(--color-primary)`.
- Label: `0.875rem`, `500`.

### Card + table

- Card: surface bg, `1px solid var(--color-border)`, radius `--radius-xl`,
  `box-shadow: var(--shadow-sm)`, `overflow: hidden`.
- Table: full width, collapsed borders, `0.875rem`. `th` uppercase muted header with
  `--color-primary-muted` bg; `td` border-bottom; row hover `oklch(96% 0.01 82)`.

### Modal

- Overlay: fixed inset 0, `z-index 110`, centered, `padding 1rem`,
  `background rgb(0 0 0 / 0.35)` + subtle backdrop blur.
- Modal: surface bg, radius `--radius-xl`, `box-shadow: var(--shadow-md)`, max-width as
  needed (380–640px), scrollable at `max-height 90vh`.
- Header: title `1.125rem/600` + close icon button; footer right-aligned with gap `0.5rem`,
  with its own padding (`1rem 1.25rem 1.25rem`) when it sits outside the padded body.

### Confirmation modal

- Reuse one shared confirm component (`ConfirmModal`) + a `useConfirmModal()` composable
  instead of building one-off confirms per view.
- Route destructive or irreversible actions through it: delete, discard unsaved changes,
  publish/unpublish, overwrite.
- API: `open({ title, message, variant: 'danger' | 'primary', confirmText, onConfirm })`;
  the modal shows an `isLoading` state while `onConfirm` runs.
- `danger` variant: tinted red bg + dark text + `--color-danger-border`; `primary` variant
  uses the primary accent.
- Never run the action directly from the button handler — the button opens the confirmation,
  the confirmation's confirm callback performs the action.

### Toast

- Fixed container bottom-right (`bottom 1.25rem; right 1.25rem`), `z-index 200`,
  column with gap `0.75rem`, max-width ~440px; toasts are `pointer-events: auto`.
- Toast: inline-flex, gap `0.75rem`, padding `1rem 1.25rem`, `1rem` font, radius
  `--radius-lg`, `box-shadow: var(--shadow-md)` — generous enough to be noticed.
- Types use the tinted semantic palettes (like banners): success (`--color-success-bg`/
  `-text`), error (`--color-danger-*`), info (`--color-info-*`), each with a leading icon
  (check / x / info), the message, and a dismiss button (`aria-label="Dismiss"`).
- Auto-dismiss after ~4.5s; container carries `aria-live="polite"`.
- Enter/leave: fade + small slide up from the bottom (`translateY(1rem)`), ~0.25s.
- Implement once: a global `ToastContainer` mounted in the app root, fed by a singleton
  `useToast()` composable (`success()`, `error()`, `info()`, `remove()`) so any view or
  composable can fire toasts that survive navigation.
- Convention: fire success toasts from feature composables after create/update/delete
  actions, and error toasts from their catch blocks using the thrown error message.

### Pagination

- Row of small square buttons (`min-width 32px`, height `32px`), radius `--radius-md`.
- Active page: primary bg + `--color-primary-text`; disabled `opacity 0.4`.

### Badges & banners

- Badge: inline-flex, small padding (`0.2rem 0.5rem`), `0.75rem/600`, tinted bg
  (e.g. `--color-info-bg` + `--color-info-text`), radius `--radius-md`.
- Banner: padded block, tinted bg + dark text + matching border, radius `--radius-lg`;
  use `role="alert"` for errors.

### Empty / loading states

- Centered block with `--color-text-muted`, `0.875rem`, padding `2rem`; include a short
  message ("No items yet. Create your first …").

## App shell (dashboard)

- Sidebar: surface bg, sticky, `230px` (collapsible to `64px`), nav items `0.875rem/500`
  with rounded hover/active states; active item uses primary ring + shadow.
- Topbar: `3.25rem`, subtle border-bottom, sticky; content area scrolls independently.

## Framework mapping

Keep tokens as the single source of truth, then map them:

- **Plain CSS**: use tokens as CSS custom properties directly.
- **Tailwind**: define tokens as `colors`, `borderRadius`, and `boxShadow` in
  `tailwind.config`; compose components from utilities.
- **CSS-in-JS** (styled-components, Emotion, Panda, etc.): expose tokens as a theme object.
- **Component libraries** (MUI, Chakra, shadcn, etc.): override their theme tokens to these
  values and keep spacing/radii/state colors aligned.

Do not hardcode hex/oklch values in components — always reference the tokens.

## Accessibility checklist

- Visible focus states on all interactive elements.
- Every input has a `<label>`; icon-only buttons have `aria-label`.
- Error/status banners use `role="alert"`; toast container uses `aria-live="polite"` and
  each toast is dismissible.
- Modal is `role="dialog"` + `aria-modal="true"` + labelled by title.
- Table headers use real `<th>` elements; do not use layout tables for content.

## Files

- `base.css` — drop-in stylesheet with the tokens plus base element styles (buttons,
  forms, tables, links, banners, scrollbar).
