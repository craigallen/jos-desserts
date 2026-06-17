# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Jo's Desserts is a static marketing website for a custom decorated sugar cookie business (Warminster, PA), exported from Claude Design (claude.ai/design) and built with Astro.

## Commands

```bash
npm install       # Install dependencies
npm run dev       # Start dev server at http://localhost:4321
npm run build     # Production build → dist/
npm run preview   # Preview production build locally
```

There are no configured lint, type-check, or test commands beyond Astro's defaults.

## Architecture

**Framework**: Astro 4 (static generation, no SSR). Pages are pre-rendered at build time. No React/Vue — pure HTML, CSS, and vanilla JavaScript.

**Routing**: File-based via `src/pages/`. Each `.astro` file maps 1:1 to a URL.

**Layout**: All pages use `src/layouts/Layout.astro` as the shell (head, fonts, global styles). Shared UI lives in `src/components/` — `SiteNav.astro`, `SiteFooter.astro`, and `PageHero.astro`.

**Styling**: `src/styles/global.css` is the single source of truth for the design system. It defines:
- CSS custom properties for colors (`--dark`, `--teal`, `--warm`, `--gold`), typography (`--serif` Cormorant Garant, `--sans` DM Sans), spacing, shadows
- Reusable utility classes: `.btn-teal`, `.btn-outline`, `.btn-white`, `.container`, `.section-pad`, `.eyebrow`, grid helpers (`.grid-2`, `.grid-3`), card types (`.cat-card`, `.review-card`, `.tier-card`), nav classes, and form classes
- Responsive breakpoints at 1024px, 980px, 860px (nav collapses), 680px, 640px, 400px

Inline `style` attributes in page files are common (design tool export pattern) — prefer adding/modifying utility classes in `global.css` over adding more inline styles.

**Page data**: Content (copy, lists, card data) is defined as JavaScript arrays/objects in each page's frontmatter (`---` block), not in separate data files.

**Interactivity**: Vanilla JS in `<script>` tags within components/pages handles: scroll-triggered nav background, mobile drawer menu with scrim, horizontal scroll strip with mouse drag (homepage categories), FAQ accordion, and contact form success state.
