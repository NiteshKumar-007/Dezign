# Progress Tracker

Update this file after every meaningful implementation
change.

## Current Phase

- In Progress

## Current Goal

- Implement authentication and projects (Feature 02).

## Completed

- **Feature 01 — Design System**
  - Installed and configured shadcn/ui (Nova preset, Radix,
    Tailwind v4, css-variables mode)
  - Added 7 shadcn components: Button, Card, Dialog, Input,
    Tabs, Textarea, ScrollArea
  - Installed lucide-react (bundled with shadcn Nova preset)
  - Created `lib/utils.ts` with `cn()` (clsx + tailwind-merge)
  - Configured `app/globals.css` with full dark/light theme
    tokens (`data-theme` attribute switching +
    `prefers-color-scheme` fallback)
  - Mapped project design tokens (`--bg-base`, `--accent-primary`,
    etc.) to shadcn semantic token layer
  - Updated `app/layout.tsx`: Geist Sans + Geist Mono fonts,
    `data-theme="dark"` default, corrected metadata
  - `npm run build` passes (exit 0)

## In Progress

- None.

## Next Up

- Feature 02 — Authentication and Projects

## Open Questions

- Any unresolved product or technical decisions

## Architecture Decisions

- shadcn Nova preset chosen: ships with Lucide icons and Geist
  font variables, matching `ui-context.md` exactly.
- Theme switching uses `data-theme` attribute on `<html>` (not
  `.dark` class) as specified in `ui-context.md`. The
  `@custom-variant dark/light` directives in CSS mirror this.

## Session Notes

- `components/ui/*` files must not be modified — shadcn managed.
- All project-specific color overrides live in `globals.css`
  under `:root[data-theme="dark"]` and `:root[data-theme="light"]`.
