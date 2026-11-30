# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
- **Marius**, the only user. He works in Obsidian every day on a Mac, and on an iPad and phone, in light and dark mode.

## Product Purpose
A personal fork of Primary for Obsidian (by Cecilia May, GPL-3.0), renamed "Marius". It exists to fix bugs, keep up with each Obsidian release, and add personal stylistic tweaks to a theme he already likes. Success: Obsidian looks and feels the way Marius likes on every surface he uses, nothing breaks on an Obsidian update, and the theme's playful character survives every fix.

## Positioning
Not intended for public release. It stays close to upstream Primary so fixes can be merged in, with Marius's changes layered on top.

## Operating Context
- Built with Grunt and Dart Sass from `src/scss/`; `theme.css` is compiled output and is never edited directly (`Primary.css` is an identical copy).
- Watch mode hot-reloads into the vault, so changes are checked live in Obsidian.
- Surfaces: Mac desktop, iPad or tablet, and phone, each in light and dark.
- Obsidian's own variables are the contract. The theme overrides them and adds selectors; each release is audited against Obsidian's `app.css` and JS for dead selectors and undefined variables (last full audit Nov 2 2026 against Obsidian 1.15.0).

## Capabilities and Constraints
- Marius's font is SN Pro, set in Obsidian and not bundled with the theme. The theme's own defaults are Inter (shipped with Obsidian 1.11+) and Cascadia Code if installed; no fonts are embedded.
- Style Settings plugin options live in `src/css/style-settings.css`.
- Styled plugins and surfaces include Calendar, Kanban, Style Settings, Notebook Navigator and Excalidraw, plus the core file explorer, graph, search, bookmarks and canvas.
- Minimal plugin philosophy: avoid adding complexity.

## Brand Commitments
- Keep Primary's whimsy. Fixes must not strip its personality.
- Tone: lively but wise, approachable and friendly.
- Credit and licence: Primary is by Cecilia May and GPL-3.0.

## Evidence on Hand
- Upstream previews in `assets/` (desktop, tablet and mobile, light and dark) show Primary as published.
- `README.md` carries the upstream design approach; `CLAUDE.md` carries build notes and preferences.
- No usage data. Don't invent any.

## Product Principles
- Keep the whimsy. Primary's play and warmth is the point of the theme.
- The note pane leads. Sidebars and chrome recede so the writing is the focus.
- Prefer Obsidian's own variables over fragile selectors, and keep the upstream merge path open.
- Lower contrast for what matters less, higher for what matters more.
- Fewer moving parts. Don't add plugins or options without a clear reason.
