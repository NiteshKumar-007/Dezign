# Progress Tracker

Update this file after every meaningful implementation
change.

## Current Phase

- In Progress

## Current Goal

- Implement editor chrome: Navbar and Project Sidebar (Feature 02 — 02-editor.md).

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

- **Feature 02 — Editor Chrome (`02-editor.md`)**
  - Created `components/editor/editor-navbar.tsx`
    - Fixed-height (h-12) top navbar, fixed+inset positioning
    - Left section: sidebar toggle (`PanelLeftOpen` / `PanelLeftClose`)
    - Center and right sections reserved; right is empty for now
    - Themed via `bg-bg-base` / `border-border-default` tokens
  - Created `components/editor/project-sidebar.tsx`
    - Floating overlay (`fixed`, z-30), does not push page content
    - CSS `translate-x` transition — slides in from the left
    - Accepts `isOpen` prop; `aria-hidden` toggled accordingly
    - Header: "Projects" title + `X` close button
    - shadcn `Tabs` with "My Projects" and "Shared" tabs
    - Both tabs render an empty placeholder state
    - Full-width "New Project" button (`Plus` icon) in footer
  - Dialog pattern: existing `globals.css` tokens are sufficient;
    no new dialog component built (as specified)
  - `npm run build` passes (exit 0) — no TypeScript or lint errors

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
