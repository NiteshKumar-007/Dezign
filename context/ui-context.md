# UI Context

## Theme

Both dark and light modes are supported. The design
language is a dark technical workspace by default —
near-black backgrounds, layered surfaces, and vivid
accent colors for interactive elements. Light mode uses
a clean, bright equivalent of the same palette.

Mode switching is class-based: apply `data-theme="dark"`
or `data-theme="light"` on `<html>`. Falls back to
`prefers-color-scheme` when no attribute is set.

All colors are defined as CSS custom properties in `globals.css` and mapped to Tailwind tokens via `@theme inline`. Components must use these tokens — no hardcoded hex values or raw Tailwind colors classes like `zinc-*`.

## Colors

Define your color tokens as CSS custom properties.
All components must use these tokens — no hardcoded
hex values. Declare both dark and light values using
`:root[data-theme="dark"]` and `:root[data-theme="light"]`
(plus a `@media (prefers-color-scheme)` fallback).

| Role            | CSS Variable       | Dark value | Light value |
| --------------- | ------------------ | ---------- | ----------- |
| Page background | `--bg-base`        | `#0a0a0a`  | `#ffffff`   |
| Surface         | `--bg-surface`     | `#141414`  | `#f5f5f5`   |
| Primary text    | `--text-primary`   | `#ffffff`  | `#0a0a0a`   |
| Muted text      | `--text-muted`     | `#a3a3a3`  | `#737373`   |
| Primary accent  | `--accent-primary` | `#f97316`  | `#ea580c`   |
| Border          | `--border-default` | `#262626`  | `#e5e5e5`   |
| Error           | `--state-error`    | `#ef4444`  | `#ef4444`   |
| Success         | `--state-success`  | `#22c55e`  | `#16a34a`   |

![alt text](image.png)

## Typography

| Role      | Font              | Variable      |
| --------- | ----------------- | ------------- |
| UI text   | [e.g. Geist Sans] | `--font-sans` |
| Code/mono | [e.g. Geist Mono] | `--font-mono` |

## Border Radius

| Context           | Class            |
| ----------------- | ---------------- |
| Inline / small UI | `rounded-xl`     |
| Cards / panels    | `rounded-2xl`    |
| Modals / overlays | `rounded-3xl`    |

## Canvas

8 defined color pairs. Each pair specifies a dark and white node fill and a vivid contrasting text color tuned for readability on the dark and white canvas. Defined in `types/canvas.ts` as `NODE_COLORS`.

| Node fill (Dark/Light) | Text color (Dark/Light) | Character |
| ---------------------- | ----------------------- | --------- |
| `#1e3a8a` / `#dbeafe`  | `#eff6ff` / `#1e3a8a`   | Blue      |
| `#14532d` / `#dcfce7`  | `#f0fdf4` / `#14532d`   | Green     |
| `#701a75` / `#fae8ff`  | `#fdf4ff` / `#701a75`   | Purple    |
| `#7c2d12` / `#ffedd5`  | `#fff7ed` / `#7c2d12`   | Orange    |
| `#831843` / `#fce7f3`  | `#fdf2f8` / `#831843`   | Pink      |
| `#064e3b` / `#d1fae5`  | `#ecfdf5` / `#064e3b`   | Emerald   |
| `#450a0a` / `#fee2e2`  | `#fef2f2` / `#450a0a`   | Red       |
| `#262626` / `#e5e5e5`  | `#f5f5f5` / `#171717`   | Neutral   |

![alt text](image-1.png)

Default node color: `#7c2d12` with `#ffedd5` text.
Edge color will same as text color.

## Component Library

shadcn/ui on top of Tailwind. Components live
in components/ui/. Use the CLI to add new components
rather than writing from scratch.

## Layout Patterns

- Editor: full-viewport split with left sidebar, center canvas, right sidebar.
- Sidebars: fixed width with border separator.
- Modals: centered overlay with backdrop blur.
- Navbar: top bar with bottom border.

## Icons

Lucide React. Stroke-based icons only. Sizes: h-4 w-4 for inline, h-5 w-5 for buttons.
