---
name: Oslo Tech Pty Ltd
description: Editorial and architectural minimalism on warm paper, pairing refined serif statements with crisp engineering typography and hairline structure.
colors:
  paper: "#faf9f5"
  linen: "#f3f1ea"
  obsidian: "#141413"
  charcoal: "#262624"
  ink: "#141413"
  ink-muted: "#575650"
  ink-subtle: "#7a7870"
  ink-on-dark: "#f5f4ee"
  ink-on-dark-muted: "#b5b3aa"
  hairline: "#dfddd4"
  hairline-strong: "#c5c2b6"
  hairline-dark: "#2d2d2a"
  fjord: "#1e4d6b"
  fjord-deep: "#14364c"
typography:
  display:
    fontFamily: "Newsreader, Georgia, 'Times New Roman', serif"
    fontSize: "clamp(2.5rem, 5vw, 4rem)"
    fontWeight: 400
    lineHeight: 1.08
    letterSpacing: "-0.025em"
  heading-lg:
    fontFamily: "Newsreader, Georgia, 'Times New Roman', serif"
    fontSize: "clamp(1.75rem, 3vw, 2.35rem)"
    fontWeight: 400
    lineHeight: 1.18
    letterSpacing: "-0.02em"
  heading-md:
    fontFamily: "Plus Jakarta Sans, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "1.2rem"
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: "-0.01em"
  body-lead:
    fontFamily: "Plus Jakarta Sans, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: "0em"
  body:
    fontFamily: "Plus Jakarta Sans, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: "0em"
  label:
    fontFamily: "Plus Jakarta Sans, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "0.875rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0em"
  data-mono:
    fontFamily: "JetBrains Mono, ui-monospace, SFMono-Regular, Menlo, monospace"
    fontSize: "0.85rem"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "0.01em"
    fontFeature: "'tnum' 1"
rounded:
  none: "0px"
  sm: "4px"
  pill: "999px"
spacing:
  xs: "0.5rem"
  sm: "1rem"
  md: "1.5rem"
  lg: "2.5rem"
  xl: "4.5rem"
  section: "clamp(4.5rem, 8vw, 7rem)"
components:
  button-primary:
    backgroundColor: "{colors.obsidian}"
    textColor: "{colors.paper}"
    rounded: "{rounded.pill}"
    padding: "0.78rem 1.5rem"
  button-primary-hover:
    backgroundColor: "{colors.charcoal}"
    textColor: "{colors.paper}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "0.78rem 1.35rem"
  button-ghost-hover:
    backgroundColor: "{colors.linen}"
    textColor: "{colors.ink}"
  callout-legal:
    backgroundColor: "{colors.linen}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "1.25rem 1.5rem"
---

# Design System: Oslo Tech Pty Ltd

## Overview

**Creative North Star: "The Architectural Monograph"**

Oslo Tech Pty Ltd builds production mobile software and embedded enterprise systems from Western Australia. The website should feel like a quiet architectural monograph or senior engineering practice rather than a corporate procurement template. Trust is earned through restraint, editorial typography, generous whitespace, and transparent Australian corporate facts presented once in their proper place.

This system explicitly retires the previous site's dark-navy hero banner, 48px tech grid lines, glowing radial gradients, repeating three-column shadow cards, uppercase eyebrow labels, and numbered badges. Both the homepage (`Persuade`) and the legal disclosure pages (`Read`: `/privacy/`, `/data-deletion/`, `/terms/`) share the exact same warm-paper canvas and typographic discipline so visitors move between marketing copy and compliance documentation without visual dissonance.

**Key Characteristics:**
- Warm architectural paper (`#faf9f5`) paired with deep obsidian ink (`#141413`) and hairline dividers (`#dfddd4`).
- Editorial serif display headlines (`Newsreader`) contrasted with clean neo-grotesque body copy (`Plus Jakarta Sans`) and tabular monospace strictly for identifiers (`ACN`, `ABN`, domains).
- Asymmetric two-column editorial structure replacing boxed card grids.
- Pure static HTML and CSS with zero build pipeline, zero third-party tracking scripts, and self-hosted fonts when deployed.

## Colors

A quiet monochrome-plus-warmth palette grounded in natural paper and ink, reserving one restrained Nordic coastal blue strictly for links and keyboard focus states.

### Primary & Accent
- **Obsidian Ink** (`#141413`): Primary display text, headings, primary action buttons, and the architectural closing footer band.
- **Charcoal** (`#262624`): Hover state for primary buttons and dark interactive surfaces.
- **Fjord Blue** (`#1e4d6b`): Inline text links and focus rings; shifts to **Deep Fjord** (`#14364c`) on hover. Never used as large background fills.

### Neutral Surfaces & Hairlines
- **Warm Paper** (`#faf9f5`): Default full-page canvas across homepage and legal pages.
- **Soft Linen** (`#f3f1ea`): Alternate tonal section band, subtle hover fill for ghost buttons, and legal callout boxes.
- **Muted Ink** (`#575650`): Secondary body copy, captions, and navigation links (exceeds WCAG AA 4.5:1 on Warm Paper).
- **Subtle Ink** (`#7a7870`): Metadata labels and non-primary table keys (used at 14px+ or uppercase captions; verify 4.5:1 for body text).
- **Hairline** (`#dfddd4`): Primary structural separator (`1px solid`), replacing card borders and drop shadows.
- **Strong Hairline** (`#c5c2b6`): Emphasized table headers, active dividers, and ghost button outlines.
- **On-Dark Paper** (`#f5f4ee`) and **On-Dark Muted** (`#b5b3aa`): Typography inside the Obsidian footer band, separated by **Dark Hairline** (`#2d2d2a`).

### Named Rules
**The One-Accent Discipline.** Fjord Blue (`#1e4d6b`) appears only on underlined text links, active navigation indicators, and keyboard focus outlines. Buttons, badges, and sections remain strictly within the Paper, Linen, and Obsidian neutral ramp.

**The Paper Continuity Rule.** Legal subpages (`/privacy/`, `/data-deletion/`, `/terms/`) open directly on Warm Paper (`#faf9f5`) with a hairline rule beneath the header block, never on a dark-colored hero banner.

## Typography

**Display Font:** `Newsreader` (fallback `Georgia, 'Times New Roman', serif`) sets an editorial, measured, authoritative voice without coldness.
**Body & UI Font:** `Plus Jakarta Sans` (fallback `-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`) delivers clean geometric clarity across navigation, scope lists, and long-form legal text.
**Identifier Font:** `JetBrains Mono` (fallback `ui-monospace, SFMono-Regular, Menlo, monospace`) is restricted to real corporate identifiers (`ACN 641 506 087`, `ABN 18 641 506 087`), URLs, and code tokens with `font-variant-numeric: tabular-nums`.

When shipped to production on Cloudflare Pages, load WOFF2 font subsets from local `/fonts/` assets so the site maintains zero external requests and zero third-party tracking.

### Hierarchy
- **Display** (`Newsreader`, 400, `clamp(2.5rem, 5vw, 4rem)`, line-height `1.08`, tracking `-0.025em`, `text-wrap: balance`): Hero statement on the homepage and page `h1` on legal documents (scaled to `clamp(2rem, 3.6vw, 3rem)` on legal pages).
- **Heading Large** (`Newsreader`, 400, `clamp(1.75rem, 3vw, 2.35rem)`, line-height `1.18`, tracking `-0.02em`): Major section titles (`Practice`, `Standards`, `Company`).
- **Heading Medium** (`Plus Jakarta Sans`, 600, `1.2rem`, line-height `1.35`, tracking `-0.01em`): Individual service row headings and legal `h2` clauses.
- **Body Lead** (`Plus Jakarta Sans`, 400, `1.125rem`, line-height `1.65`, measure `58ch`): Hero lead paragraph and section summaries.
- **Body** (`Plus Jakarta Sans`, 400, `1rem`, line-height `1.7`, measure `65ch` to `72ch`): Standard narrative paragraphs, lists, and legal clauses.
- **Label** (`Plus Jakarta Sans`, 500, `0.875rem`, line-height `1.4`): Navigation items, button text, and table keys.
- **Data Mono** (`JetBrains Mono`, 400, `0.85rem`, line-height `1.5`, tabular numerals): ACN, ABN, incorporation date codes, and canonical URLs.

## Layout

- **Max Container Width:** `1080px` with `clamp(1.25rem, 4vw, 2.5rem)` horizontal gutter.
- **Reading Container (Legal Pages):** `740px` (`--prose-max`) left-aligned within the main container or comfortably centered for uninterrupted reading.
- **Section Spacing:** Generous vertical rhythm (`clamp(4.5rem, 8vw, 7rem)`) with clear separation above headings and tighter grouping between a heading and its content.
- **Asymmetric Editorial Split:** Sections with multiple entries (`Practice`, `Company`) use a 12-column desktop grid: left 4 columns hold the section title and one-sentence orientation (sticky on desktop where helpful); right 8 columns hold hairline-separated rows or the corporate ledger.
- **Responsive Collapse:** Below `860px`, all asymmetric grids collapse cleanly to a single column with preserved vertical hierarchy and zero horizontal overflow.

## Elevation & Depth

**Flat with Hairline & Tonal Layering.** This design system intentionally uses **no box shadows** (`box-shadow: none` everywhere). Depth and separation come strictly from:
1. Generous whitespace.
2. `1px solid` hairline dividers (`#dfddd4` on light, `#2d2d2a` on dark).
3. Subtle surface shifts between Warm Paper (`#faf9f5`), Soft Linen (`#f3f1ea`), and the Obsidian closing footer (`#141413`).

**The Zero-Shadow Rule.** Never add drop shadows, outer glows, glassmorphism blurs, or decorative gradient overlays to containers or cards.

## Shapes

- **Structural Elements (Rows, Tables, Sections):** Crisp `0px` corners framed only by horizontal `1px` hairlines.
- **Buttons:** Full pill (`999px`) for tactile distinction from rectangular text blocks and tables.
- **Legal Callouts & Inline Code:** Subtle `4px` radius (`--radius-sm`) with a complete `1px solid #dfddd4` border on Soft Linen (`#f3f1ea`). Never apply a thick one-sided accent bar to a rounded box.
- **Brand Mark:** Minimal monochrome geometric circle-and-arc SVG mark (`24px` to `28px`) in Obsidian (`#141413`) with a single Fjord Blue (`#1e4d6b`) node, retiring the heavy rounded navy icon square.

## Components

### Navigation Header
Quiet sticky single-row bar (`72px` height) on Warm Paper (`rgba(250, 249, 245, 0.94)` with subtle hairline bottom border `#dfddd4`). Left: minimalist brand mark + `Oslo Tech` wordmark (single line, no subtitle). Right: concise links (`Products`, `R&D`, `Practice`, `Company`, `Legal`) plus a single quiet underlined `Contact` link. Legal links (`/privacy/`, `/data-deletion/`, `/terms/`) live cleanly in the footer and Company section.

### Primary & Secondary Actions
- **Primary Button:** Obsidian (`#141413`) pill with Warm Paper text (`#faf9f5`), `0.78rem 1.5rem` padding, `14px` medium weight. Hover shifts smoothly (`180ms cubic-bezier(0.22, 1, 0.36, 1)`) to Charcoal (`#262624`). Focus shows a `2px solid #1e4d6b` ring with `3px` offset.
- **Secondary Action:** Plain text link in Obsidian or Fjord Blue with a `1px` underline (`text-underline-offset: 4px`) that darkens on hover—never a competing heavy button box.

### Editorial Practice & Product Row (Replaces Service Cards)
Full-width row separated by a top `1px solid #dfddd4` hairline (`padding: 2rem 0`), no card background, no border-box, no numeric badge. Contains the heading (`Plus Jakarta Sans` 600), optional right-aligned tabular mono metadata (`.product-head` / `.product-meta` for platform, release, and R&D stage), a concise 2-sentence description, a clean two-column inline scope list, and optional quiet action links (`.product-actions`).

### Corporate Registration Ledger (Replaces Repeated Tables & Hero Card)
A single authoritative definition table in the `Company` section using horizontal `1px solid #dfddd4` rules only (no outer box, no alternating zebra striping). Left column: `Muted Ink` label (`36%` width); right column: `Obsidian` value (`JetBrains Mono` for ACN/ABN/URL). Appears once on the homepage; never duplicated in the Hero or Contact section.

### Legal Callout Box
Used on `/privacy/`, `/data-deletion/`, and `/terms/` for key deadlines or contact instructions. Soft Linen (`#f3f1ea`) fill, full `1px solid #dfddd4` border, `4px` corner radius, `1.25rem 1.5rem` padding.

### Obsidian Architectural Footer
Full-width `#141413` closing band (`padding: 4.5rem 0 2.5rem`) uniting direct contact (`mailto:jason@oslo-tech.com` on the homepage; `mailto:admin@oslo-tech.com` on legal pages), Registered Office, Postal Address, and Legal Portal links (`/privacy/`, `/data-deletion/`, `/terms/`), closed by a `1px solid #2d2d2a` hairline and copyright line.

## Do's and Don'ts

### Do:
- **Do** keep `index.html`, `/privacy/`, `/data-deletion/`, and `/terms/` on the shared Warm Paper (`#faf9f5`) canvas and single `styles.css`.
- **Do** present all required public corporate identifiers (`Oslo Tech Pty Ltd`, `ACN 641 506 087`, `ABN 18 641 506 087`, Registered Office, Postal Address, `jason@oslo-tech.com`, `admin@oslo-tech.com`) accurately and clearly within the Company ledger and Footer.
- **Do** maintain WCAG AA+ contrast (`>= 4.5:1` for body text, `>= 3:1` for large text) and visible `:focus-visible` keyboard focus rings in Fjord Blue (`#1e4d6b`).
- **Do** use `text-wrap: balance` on display headlines and keep prose line lengths between `60ch` and `72ch`.
- **Do** theme browser text selection (`::selection` in Soft Linen/Fjord tint) and link underline offsets intentionally.

### Don't:
- **Don't** place uppercase eyebrow/kicker tags above headings or decorative `01` / `02` / `03` badges above non-sequential services.
- **Don't** use three-column equal-height card grids, nested cards, drop shadows, or dark gradient hero banners with background grids.
- **Don't** repeat ACN, ABN, and office addresses across four separate sections of the homepage; state them once cleanly in the Company ledger and once in the Footer.
- **Don't** use monospace fonts for narrative headings or marketing slogans—reserve `JetBrains Mono` strictly for corporate numbers, URLs, and code.
- **Don't** introduce third-party analytics, external tracking scripts, build tools, or any private/personal data prohibited by `AGENTS.md`.
