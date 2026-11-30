---
name: Marius for Obsidian
description: A warm, chewy fork of Primary: parchment and espresso browns, a muted tan accent, soft layered shadows, and a note pane that leads while the chrome recedes.
colors:
  cream-paper: "#FCFAF8"
  parchment: "#F8F5F1"
  oatmeal: "#F2ECE3"
  sidebar-sand: "#EEE7DD"
  tan-border: "#E4D7C3"
  faint-latte: "#B79D7B"
  muted-cocoa: "#836B49"
  brownie-text: "#593E22"
  espresso-heading: "#432E14"
  tan-accent: "#9D8062"
  night-cocoa: "#2E261F"
  deep-brownie: "#26211C"
  night-border: "#3B3026"
  muted-biscuit: "#AB916D"
  biscuit-text: "#D7C0A3"
  cream-heading: "#EBDAC6"
  dark-accent: "#4E3E2D"
  cherry-red: "#BF3F36"
  burnt-orange: "#D75C28"
  honey-yellow: "#D79719"
  moss-green: "#329562"
  harbour-blue: "#22729B"
  plum-purple: "#744596"
typography:
  body:
    fontFamily: "SN Pro, Inter, sans-serif"
    fontSize: "1em"
    fontWeight: 450
    fontFeature: "calt, ccmp, ss03, cv01, cv05, cv06, cv11"
  heading:
    fontFamily: "SN Pro, Inter, sans-serif"
    fontSize: "1em"
    fontWeight: 650
  ui:
    fontFamily: "SN Pro, Inter, sans-serif"
    fontSize: "13px"
    fontWeight: 450
  ui-small:
    fontFamily: "SN Pro, Inter, sans-serif"
    fontSize: "12px"
    fontWeight: 450
  code:
    fontFamily: "Cascadia Code, monospace"
    fontSize: "0.933em"
    fontWeight: 450
    fontFeature: "calt, ss01, ss02, ss03, ss05, ss19, zero"
rounded:
  xs: "2px"
spacing:
  divider-hover: "4px"
  header-height: "46px"
  ribbon-border: "1px"
components:
  floating-status-bar:
    backgroundColor: "{colors.oatmeal}"
    textColor: "{colors.faint-latte}"
---

# Design System: Marius for Obsidian

*Source of truth: `src/scss/10_foundations/palettes/_classic-original.scss` (every themable variable), compiled into `theme.css`. This theme overrides Obsidian's own variables; sizes marked em follow the user's text size.*

## Overview

**Creative North Star: "The Warm Study"**

A cosy study where the desk is the note pane. The whole palette is browns: parchment paper in light mode, cocoa and brownie in dark, and ink the colour of strong coffee. The sidebars and chrome sit back in sand and cocoa so the page you're writing on is the brightest, most contrasted thing in the room. Shadows are soft and layered, motion is a small bouncy slide, and nothing is stark: Primary is meant to feel "soft, chewy, comforting".

The character is the point. This is a personal fork, so fixes and Obsidian updates must keep the play and warmth intact. Lower contrast and chroma mark what matters less; higher contrast marks what needs attention.

**Key Characteristics:**
- Warm brown neutrals in both modes, every one tinted towards orange-brown (hue about 28 to 37)
- One restrained accent, a dusty tan, that never competes with the writing
- The note pane leads; sidebars, ribbon and status bar recede and float
- Layered, soft shadows and a gentle bouncy popup motion
- Variables first: Obsidian's variables are overridden rather than fought with selectors

## Colors

Everything is brown. Light mode runs from cream paper to dark espresso ink; dark mode runs from night cocoa to cream-coloured text. Pure white and pure black never appear.

### Primary
- **Tan Accent** (#9D8062, `hsl(31 23% 50%)`): the light-mode accent for selection, active states and interactive controls. Dark mode uses **Dark Accent** (#4E3E2D) as the base, with a lighter step (accent-1) for hover and fill.

### Neutral (light)
- **Cream Paper** (#FCFAF8) and **Parchment** (#F8F5F1): the editor page; Parchment is the primary background.
- **Oatmeal** (#F2ECE3) and **Sidebar Sand** (#EEE7DD): raised surfaces and the secondary background behind the sidebars.
- **Tan Border** (#E4D7C3): dividers and borders.
- **Faint Latte** (#B79D7B), **Muted Cocoa** (#836B49), **Brownie Text** (#593E22), **Espresso Heading** (#432E14): faint text, muted text, body text and headings.

### Neutral (dark)
- **Night Cocoa** (#2E261F) and **Deep Brownie** (#26211C): primary and secondary backgrounds.
- **Night Border** (#3B3026): borders.
- **Muted Biscuit** (#AB916D), **Biscuit Text** (#D7C0A3), **Cream Heading** (#EBDAC6): muted text, body text and headings.

### Semantic
- **Cherry Red** (#BF3F36), **Burnt Orange** (#D75C28), **Honey Yellow** (#D79719), **Moss Green** (#329562), **Harbour Blue** (#22729B), **Plum Purple** (#744596): the light-mode set for callouts and status. Links in light mode are **Deep Honey** (#9A6304), brightening to honey yellow on hover, because honey yellow itself is 2.3:1 on parchment; external links are a deeper moss (#1A7A4F). Dark mode links use a slightly brighter yellow (#E5AA1F). Dark-mode accent text (`text-accent`) is the accent hue lifted to 60% lightness (#B59A7D), because the 24% accent is a fill colour, not a text colour. Dark mode's equivalents are re-tuned for contrast rather than reused.

### Named Rules
**The Warm Tint Rule.** Every neutral is tinted towards orange-brown. A cool or neutral grey breaks the room.

**The Pane-Leads Rule.** The note pane is the highest-contrast surface. Sidebars and chrome are dimmer and lower in chroma so the eye lands on the writing first.

### Color contract

Contrast is a property of pairings, not of a palette. `contrast.toml` lists every pairing the theme actually uses and what each one is for: text (4.5:1), large text or UI such as icons, fills and meaningful borders (3:1), or decor (no floor, on record so the choice is deliberate). Its colours are what `theme.css` resolves to, not the Sass source.

- **Check** with `contrast contrast.toml`; it exits non-zero when a required pairing fails, and suggests the nearest same-hue lightness that passes.
- **When a pairing fails**, work through this order: reuse a pairing that already passes for that job; move the colour's lightness within its own hue (the suggestion); fall back to a neutral that passes (`text-normal`, `text-on-accent`); and if the colour is fixed for character, keep it, mark the pairing `decor` or `large` with a reason, and say so here.
- **A new token, or an old token in a new job,** gets a `[[require]]` entry before it ships. Then refresh the block below with `contrast contrast.toml --write DESIGN.md`.

The light-mode warmth costs contrast in several places. These failures are recorded, not yet decided:

<!-- contrast:start -->
*Generated by `contrast contrast.toml`; edit the contract and re-run with `--write`, don't edit this block. Cells are WCAG ratios: **bold** is text-safe (≥4.5), ◐ is UI-only (≥3), ✘ is below both.*

#### Light

| fg \ bg | page | page-alt | sidebar | field | accent-fill | tag | highlight |
|---|---:|---:|---:|---:|---:|---:|---:|
| `text-normal` | **9.04** | **8.37** | **8.01** | **8.37** | 2.99 ✘ | **9.43** | **8.19** |
| `h1-color` | **11.79** | **10.91** | **10.44** | **10.91** | 3.89 ◐ | **12.29** | **10.68** |
| `text-muted` | **4.64** | 4.29 ◐ | 4.11 ◐ | 4.29 ◐ | 1.53 ✘ | **4.84** | 4.21 ◐ |
| `text-faint` | 2.38 ✘ | 2.20 ✘ | 2.11 ✘ | 2.20 ✘ | 1.27 ✘ | 2.48 ✘ | 2.16 ✘ |
| `text-accent` | 3.39 ◐ | 3.14 ◐ | 3.00 ◐ | 3.14 ◐ | 1.12 ✘ | 3.54 ◐ | 3.07 ◐ |
| `link-color` | **4.64** | 4.30 ◐ | 4.11 ◐ | 4.30 ◐ | 1.53 ✘ | **4.84** | 4.21 ◐ |
| `link-external-color` | **4.90** | **4.54** | 4.34 ◐ | **4.54** | 1.62 ✘ | **5.11** | 4.44 ◐ |
| `tag-color` | **4.89** | **4.53** | 4.33 ◐ | **4.53** | 1.62 ✘ | **5.10** | 4.44 ◐ |
| `text-on-accent` | 1.04 ✘ | 1.13 ✘ | 1.18 ✘ | 1.13 ✘ | 3.16 ◐ | 1.00 ✘ | 1.15 ✘ |
| `text-error` | **4.86** | 4.49 ◐ | 4.30 ◐ | 4.49 ◐ | 1.60 ✘ | **5.06** | 4.40 ◐ |
| `text-warning` | 3.54 ◐ | 3.28 ◐ | 3.14 ◐ | 3.28 ◐ | 1.17 ✘ | 3.70 ◐ | 3.21 ◐ |
| `text-success` | 3.44 ◐ | 3.19 ◐ | 3.05 ◐ | 3.19 ◐ | 1.14 ✘ | 3.59 ◐ | 3.12 ◐ |
| `interactive-accent` | 3.03 ◐ | 2.80 ✘ | 2.68 ✘ | 2.80 ✘ | 1.00 ✘ | 3.16 ◐ | 2.74 ✘ |
| `background-modifier-border` | 1.30 ✘ | 1.21 ✘ | 1.16 ✘ | 1.21 ✘ | 2.32 ✘ | 1.36 ✘ | 1.18 ✘ |
| `color-red` | 4.34 ◐ | 4.02 ◐ | 3.84 ◐ | 4.02 ◐ | 1.43 ✘ | **4.53** | 3.93 ◐ |
| `color-orange` | 2.67 ✘ | 2.47 ✘ | 2.37 ✘ | 2.47 ✘ | 1.13 ✘ | 2.79 ✘ | 2.42 ✘ |
| `color-yellow` | 2.13 ✘ | 1.97 ✘ | 1.89 ✘ | 1.97 ✘ | 1.42 ✘ | 2.22 ✘ | 1.93 ✘ |
| `color-green` | 2.60 ✘ | 2.41 ✘ | 2.30 ✘ | 2.41 ✘ | 1.16 ✘ | 2.71 ✘ | 2.36 ✘ |
| `color-cyan` | 2.43 ✘ | 2.25 ✘ | 2.15 ✘ | 2.25 ✘ | 1.24 ✘ | 2.54 ✘ | 2.20 ✘ |
| `color-blue` | 4.31 ◐ | 3.98 ◐ | 3.81 ◐ | 3.98 ◐ | 1.42 ✘ | 4.49 ◐ | 3.90 ◐ |
| `color-purple` | 3.86 ◐ | 3.57 ◐ | 3.42 ◐ | 3.57 ◐ | 1.28 ✘ | 4.03 ◐ | 3.50 ◐ |
| `color-pink` | 3.20 ◐ | 2.96 ✘ | 2.83 ✘ | 2.96 ✘ | 1.06 ✘ | 3.34 ◐ | 2.90 ✘ |

#### Dark

| fg \ bg | page | page-alt | sidebar | field | accent-fill | tag | highlight |
|---|---:|---:|---:|---:|---:|---:|---:|
| `text-normal` | **8.46** | **8.73** | **9.08** | **9.69** | **5.12** | **9.76** | **5.32** |
| `h1-color` | **10.88** | **11.23** | **11.68** | **12.46** | **6.59** | **12.55** | **6.84** |
| `text-muted` | **4.96** | **5.11** | **5.32** | **5.68** | 3.00 ◐ | **5.71** | 3.11 ◐ |
| `text-faint` | 3.60 ◐ | 3.71 ◐ | 3.86 ◐ | 4.12 ◐ | 2.18 ✘ | 4.15 ◐ | 2.26 ✘ |
| `text-accent` | **5.58** | **5.76** | **5.99** | **6.39** | 3.38 ◐ | **6.43** | 3.51 ◐ |
| `link-color` | **7.15** | **7.38** | **7.67** | **8.19** | 4.33 ◐ | **8.24** | 4.49 ◐ |
| `link-external-color` | **4.93** | **5.09** | **5.29** | **5.64** | 2.98 ✘ | **5.68** | 3.10 ◐ |
| `tag-color` | 4.49 ◐ | **4.64** | **4.82** | **5.15** | 2.72 ✘ | **5.18** | 2.82 ✘ |
| `text-on-accent` | **10.88** | **11.23** | **11.68** | **12.46** | **6.59** | **12.55** | **6.84** |
| `text-error` | 4.28 ◐ | 4.41 ◐ | **4.59** | **4.90** | 2.59 ✘ | **4.93** | 2.69 ✘ |
| `text-warning` | 3.96 ◐ | 4.08 ◐ | 4.25 ◐ | **4.53** | 2.40 ✘ | **4.56** | 2.49 ✘ |
| `text-success` | 3.15 ◐ | 3.25 ◐ | 3.38 ◐ | 3.61 ◐ | 1.91 ✘ | 3.63 ◐ | 1.98 ✘ |
| `interactive-accent` | 1.65 ✘ | 1.70 ✘ | 1.77 ✘ | 1.89 ✘ | 1.00 ✘ | 1.90 ✘ | 1.04 ✘ |
| `background-modifier-border` | 1.16 ✘ | 1.20 ✘ | 1.24 ✘ | 1.33 ✘ | 1.43 ✘ | 1.34 ✘ | 1.37 ✘ |
| `color-red` | 3.14 ◐ | 3.24 ◐ | 3.37 ◐ | 3.60 ◐ | 1.90 ✘ | 3.62 ◐ | 1.97 ✘ |
| `color-orange` | **4.73** | **4.88** | **5.07** | **5.41** | 2.86 ✘ | **5.45** | 2.97 ✘ |
| `color-yellow` | **7.54** | **7.78** | **8.09** | **8.63** | **4.56** | **8.69** | **4.74** |
| `color-green` | **6.67** | **6.88** | **7.16** | **7.64** | 4.04 ◐ | **7.69** | 4.19 ◐ |
| `color-cyan` | **5.37** | **5.55** | **5.77** | **6.16** | 3.25 ◐ | **6.20** | 3.38 ◐ |
| `color-blue` | 3.83 ◐ | 3.95 ◐ | 4.11 ◐ | 4.39 ◐ | 2.32 ✘ | 4.42 ◐ | 2.41 ✘ |
| `color-purple` | 2.97 ✘ | 3.06 ◐ | 3.18 ◐ | 3.40 ◐ | 1.80 ✘ | 3.42 ◐ | 1.86 ✘ |
| `color-pink` | 3.50 ◐ | 3.61 ◐ | 3.76 ◐ | 4.01 ◐ | 2.12 ✘ | 4.04 ◐ | 2.20 ✘ |

#### Required pairings

| Mode | Pairing | Use | Ratio | Floor | Why |
|---|---|---|---:|---:|---|
| light | `text-normal` on `page` | text | ✔ 9.04 | 4.5 | Note body, sidebars and inputs |
| light | `text-normal` on `page-alt` | text | ✔ 8.37 | 4.5 | Note body, sidebars and inputs |
| light | `text-normal` on `sidebar` | text | ✔ 8.01 | 4.5 | Note body, sidebars and inputs |
| light | `text-normal` on `field` | text | ✔ 8.37 | 4.5 | Note body, sidebars and inputs |
| dark | `text-normal` on `page` | text | ✔ 8.46 | 4.5 | Note body, sidebars and inputs |
| dark | `text-normal` on `page-alt` | text | ✔ 8.73 | 4.5 | Note body, sidebars and inputs |
| dark | `text-normal` on `sidebar` | text | ✔ 9.08 | 4.5 | Note body, sidebars and inputs |
| dark | `text-normal` on `field` | text | ✔ 9.69 | 4.5 | Note body, sidebars and inputs |
| light | `h1-color` on `page` | text | ✔ 11.79 | 4.5 | Headings (every level uses this colour) |
| dark | `h1-color` on `page` | text | ✔ 10.88 | 4.5 | Headings (every level uses this colour) |
| light | `text-muted` on `page` | text | ✔ 4.64 | 4.5 | File explorer names, metadata, tab titles: read, not ornamental |
| light | `text-muted` on `sidebar` | text | ✘ 4.11 | 4.5 | File explorer names, metadata, tab titles: read, not ornamental |
| dark | `text-muted` on `page` | text | ✔ 4.96 | 4.5 | File explorer names, metadata, tab titles: read, not ornamental |
| dark | `text-muted` on `sidebar` | text | ✔ 5.32 | 4.5 | File explorer names, metadata, tab titles: read, not ornamental |
| light | `text-normal` on `highlight` | text | ✔ 8.19 | 4.5 | ==Highlighted== text |
| dark | `text-normal` on `highlight` | text | ✔ 5.32 | 4.5 | ==Highlighted== text |
| light | `link-color` on `page` | text | ✔ 4.64 | 4.5 | Internal (honey yellow) and external (green) links in the note |
| light | `link-external-color` on `page` | text | ✔ 4.90 | 4.5 | Internal (honey yellow) and external (green) links in the note |
| dark | `link-color` on `page` | text | ✔ 7.15 | 4.5 | Internal (honey yellow) and external (green) links in the note |
| dark | `link-external-color` on `page` | text | ✔ 4.93 | 4.5 | Internal (honey yellow) and external (green) links in the note |
| light | `tag-color` on `tag` | text | ✔ 5.10 | 4.5 | #tags on their pill |
| dark | `tag-color` on `tag` | text | ✔ 5.18 | 4.5 | #tags on their pill |
| light | `text-on-accent` on `accent-fill` | text | ✘ 3.16 | 4.5 | Button and selected-item labels on the accent |
| dark | `text-on-accent` on `accent-fill` | text | ✔ 6.59 | 4.5 | Button and selected-item labels on the accent |
| light | `interactive-accent` on `page` | ui | ✔ 3.03 | 3 | Checkbox fills, toggles, active controls |
| dark | `interactive-accent` on `page` | ui | ✘ 1.65 | 3 | Checkbox fills, toggles, active controls |
| light | `text-accent` on `page` | text | ✘ 3.39 | 4.5 | Focused-and-highlighted tab title |
| light | `text-accent` on `sidebar` | text | ✘ 3.00 | 4.5 | Focused-and-highlighted tab title |
| dark | `text-accent` on `page` | text | ✔ 5.58 | 4.5 | Focused-and-highlighted tab title |
| dark | `text-accent` on `sidebar` | text | ✔ 5.99 | 4.5 | Focused-and-highlighted tab title |
| light | `text-error` on `page` | text | ✔ 4.86 | 4.5 | Error, warning and success messages |
| light | `text-warning` on `page` | text | ✘ 3.54 | 4.5 | Error, warning and success messages |
| light | `text-success` on `page` | text | ✘ 3.44 | 4.5 | Error, warning and success messages |
| dark | `text-error` on `page` | text | ✘ 4.28 | 4.5 | Error, warning and success messages |
| dark | `text-warning` on `page` | text | ✘ 3.96 | 4.5 | Error, warning and success messages |
| dark | `text-success` on `page` | text | ✘ 3.15 | 4.5 | Error, warning and success messages |
| light | `color-red` on `page` | ui | ✔ 4.34 | 3 | Callout icons and borders; the title text is text-normal |
| light | `color-orange` on `page` | ui | ✘ 2.67 | 3 | Callout icons and borders; the title text is text-normal |
| light | `color-yellow` on `page` | ui | ✘ 2.13 | 3 | Callout icons and borders; the title text is text-normal |
| light | `color-green` on `page` | ui | ✘ 2.60 | 3 | Callout icons and borders; the title text is text-normal |
| light | `color-cyan` on `page` | ui | ✘ 2.43 | 3 | Callout icons and borders; the title text is text-normal |
| light | `color-blue` on `page` | ui | ✔ 4.31 | 3 | Callout icons and borders; the title text is text-normal |
| light | `color-purple` on `page` | ui | ✔ 3.86 | 3 | Callout icons and borders; the title text is text-normal |
| light | `color-pink` on `page` | ui | ✔ 3.20 | 3 | Callout icons and borders; the title text is text-normal |
| dark | `color-red` on `page` | ui | ✔ 3.14 | 3 | Callout icons and borders; the title text is text-normal |
| dark | `color-orange` on `page` | ui | ✔ 4.73 | 3 | Callout icons and borders; the title text is text-normal |
| dark | `color-yellow` on `page` | ui | ✔ 7.54 | 3 | Callout icons and borders; the title text is text-normal |
| dark | `color-green` on `page` | ui | ✔ 6.67 | 3 | Callout icons and borders; the title text is text-normal |
| dark | `color-cyan` on `page` | ui | ✔ 5.37 | 3 | Callout icons and borders; the title text is text-normal |
| dark | `color-blue` on `page` | ui | ✔ 3.83 | 3 | Callout icons and borders; the title text is text-normal |
| dark | `color-purple` on `page` | ui | ✘ 2.97 | 3 | Callout icons and borders; the title text is text-normal |
| dark | `color-pink` on `page` | ui | ✔ 3.50 | 3 | Callout icons and borders; the title text is text-normal |
| light | `text-faint` on `page` | decor | ✔ 2.38 | 0 | Line numbers, unresolved links, placeholders (WCAG wants 4.5 for placeholders: open question) |
| dark | `text-faint` on `page` | decor | ✔ 3.60 | 0 | Line numbers, unresolved links, placeholders (WCAG wants 4.5 for placeholders: open question) |
| light | `background-modifier-border` on `page` | decor | ✔ 1.30 | 0 | Dividers between panes; never the only cue for a control |
| dark | `background-modifier-border` on `page` | decor | ✔ 1.16 | 0 | Dividers between panes; never the only cue for a control |

<!-- contrast:end -->

## Typography

**Interface and Text Font:** SN Pro (Marius's choice, set in Obsidian), falling back to Inter (the theme default, shipped with Obsidian)
**Code Font:** Cascadia Code, if installed

**Character:** A friendly, slightly rounded sans for everything, with variable-font weights in steps of 100 starting at 150 (light 350, normal 450, medium 550, semibold 650, bold 750). The OpenType features are tuned for warmth (alternate characters, `ss03`, selected `cv` forms). Code is ligatured with slashed zero.

### Hierarchy
- **Body** (450, 1em, user-set): note text; relative sizes of 0.8em, 0.875em and 0.933em cover footnotes, code blocks and backlinks.
- **Headings** (650 semibold at every level): each of h1 to h6 can additionally set alignment, letter spacing, case, background, border and radius, so a heading can be a plain line or a lifted tag.
- **Interface** (13px, with 11, 12, 15 and 20px steps): menus, tabs, settings.
- **Code** (0.933em Cascadia Code): inline code and blocks.

### Named Rules
**The No-Embedded-Fonts Rule.** The theme embeds no fonts; it uses what Obsidian or the system provides, and Marius's own face is set in Obsidian.

## Layout

Obsidian's pane layout, with generous breathing room. Pane margins were increased for a calmer page; the header is 46px; dividers widen to 4px on hover. The ribbon takes the editor's corner radius and its bottom margin follows the pane margin. The status bar floats as a pill inset from the window edges, at half opacity until hovered. Primary publishes tablet and phone previews, so the same rules cover all three surfaces.

## Elevation & Depth

Hybrid: colour layers plus soft shadows. Surfaces step through the neutral ramp (page, raised, sidebar) and floating things add a three-layer shadow that is much stronger in dark mode (its softest layer is 0.028 in light and 0.228 in dark). Popups and slide-outs use a long, soft drop (`8px 7px 21px -4px` at 12% in light, 35% in dark).

### Shadow Vocabulary
- **Small** (`0 1px 2px / 0 3.4px 6.7px / 0 15px 30px`, 2.8%, 4.2%, 7% in light): the default raised-surface shadow.
- **Large** (`0 1.8px 7.3px / 0 6.3px 24.7px / 0 30px 90px`, 9%, 13%, 22% in light): the larger-surface shadow.
- **Slide-out** (`8px 7px 21px -4px`): ribbon slide-out and the floating status bar.

### Named Rules
**The Soft-Layers Rule.** Depth is ambient and layered, never a hard drop. Borders are for separating or lifting, and used on purpose.

## Shapes

Soft and rounded. The theme overrides only `--radius-xs` (2px); every other radius follows Obsidian's own scale, which the theme then maps onto components such as the ribbon, dividers and callouts.
## Components

### Floating status bar
- **Style:** a pill on the sand surface (`oatmeal`), inset from the window edges, with faint-latte text that darkens on hover. It sits at half opacity until hovered.

### Headings
- **Style:** semibold in the espresso or cream heading colour, with optional per-level backgrounds, borders and radii.

### Popups and menus
- **Behaviour:** a small bouncy slide: popups rise from the baseline with a slight overshoot (0.3s), alternate popups ease up (0.335s), and pull-downs drop in (0.4s).

### Callouts and tags
- **Style:** coloured from the semantic set, with radius taken from the medium radius. Notebook Navigator and Excalidraw have their own card and refinement styling.

## Do's and Don'ts

### Do:
- **Do** keep every neutral warm: browns tinted towards orange.
- **Do** keep the note pane the highest-contrast surface and let chrome recede.
- **Do** override Obsidian's variables rather than chasing selectors, and audit against `app.css` after each Obsidian release.
- **Do** keep Primary's whimsy when fixing bugs: the bounce, the pill, the soft layers.
- **Do** edit `src/scss/` and rebuild; never edit `theme.css` or `Primary.css` directly.

### Don't:
- **Don't** introduce cool or neutral greys, pure white or pure black.
- **Don't** add hard drop shadows or high-chroma accents that fight the writing.
- **Don't** embed fonts or add plugins for styling unless there is a clear reason.
- **Don't** strip character to make a fix look "cleaner".
