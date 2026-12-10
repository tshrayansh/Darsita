# DESIGN_SYSTEM.md — Research Journal (v1.0)

Standalone design contract for every GitHub repository website by Shrayansh Tiwari. Read it completely before building. Reference implementation files in this folder: `theme.css` (all tokens and components), `tokens.json` (same tokens), `index.html` (worked example, a computational project).

Principle: **One design language. Different research. Consistent clarity.**

---

## A. Design Identity

**Name:** Research Journal. A modern scientific publication crossed with technical documentation.

**Impression:** calm, precise, credible, content-first. It should look designed by a person who reads papers and writes code, not generated.

**Communicates:** scientific credibility, analytical thinking, technical competence, attention to detail.

**Principles**
1. Content over decoration. Every element must aid comprehension, navigation or trust.
2. Structure through typography, spacing and thin rules, not boxes.
3. Honest content. Real data only; placeholders are labelled; limitations are stated.
4. Visualisations are first-class content.
5. Same tokens and components on every repo. Variation comes from content, not styling.

**Must avoid:** gradients, glassmorphism, glows, blur, floating shapes, decorative icons or illustrations, decorative charts, oversized display type, card grids, SaaS landing layouts, filler sections, scroll or entrance animations, all-caps labels, eyebrow labels above headings, skill bars, fake metrics.

---

## B. Color System

Semantic tokens only. Never hard-code hex values in components.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--color-bg` | `#F8F7F3` | `#14161A` | Page background |
| `--color-surface` | `#FFFFFF` | `#1A1D22` | Figure/chart panels only |
| `--color-surface-sunken` | `#F0EEE8` | `#101215` | Code blocks, inline code, notes |
| `--color-text` | `#1B1D21` | `#E6E4DE` | Body and headings |
| `--color-text-muted` | `#5E636B` | `#A0A5AD` | Lede, captions, metadata labels |
| `--color-text-faint` | `#7A7F87` | `#80858D` | Non-essential only (not for body text) |
| `--color-border` | `#DDDAD2` | `#2C3036` | Section rules, table rows |
| `--color-border-strong` | `#BDB9AE` | `#444A52` | Table header rule, tag outline, placeholders |
| `--color-accent` | `#2B5CA8` | `#86AEE8` | Links, active nav, callout bar |
| `--color-accent-hover` | `#1F4786` | `#A9C7F2` | Link hover |
| `--color-accent-soft` | `#E8EEF7` | `#1D2838` | Key-finding callout background |
| `--color-success` | `#2F6B46` | `#6FBF8E` | Validated/passed states |
| `--color-warning` | `#8A5A00` | `#D9A441` | Caution callouts, unverified marks |
| `--color-error` | `#A32B2B` | `#E58A8A` | Errors, failed states |

**Data colors** (colour-blind-aware, use in order): `--data-1` `#2B5CA8`, `--data-2` `#C2570C`, `--data-3` `#1F7A74`, `--data-4` `#6B4C9A`, `--data-5` `#7A7F87` (dark equivalents in `theme.css`).

**Rules**
- Body text contrast ≥ 4.5:1 (light text on bg ≈ 15:1, muted ≈ 5.6:1, accent ≈ 6:1).
- One accent (blue). A project may add **one** restrained secondary hue only if it identifies the project, and only in its figures, never in chrome.
- Dark theme follows `prefers-color-scheme`; `data-theme="light|dark"` on `<html>` overrides. Light is the primary design.
- Never convey meaning by color alone; pair with labels, markers or line styles.

---

## C. Typography System

**Families:** Inter (400, 500, 600) for text; IBM Plex Mono (400, 500) for technical metadata, labels, identifiers, code.

| Role | Size | Weight | Line height | Letter spacing |
|---|---|---|---|---|
| h1 | `clamp(1.875rem, 1.4rem + 2vw, 2.5rem)` | 600 | 1.15 | −0.02em |
| h2 | 1.625rem | 600 | 1.25 | −0.015em |
| h3 | 1.25rem | 600 | 1.35 | −0.01em |
| Lede | 1.125rem | 400 | 1.6 | 0 |
| Body | 1.0625rem (17px) | 400 | 1.65 | 0 |
| Small / captions / tables | 0.8125rem | 400 | 1.5 | 0 |
| Mono label | 0.75–0.8125rem | 400 | 1.4 | 0 |

Rules
- Prose measure ≤ 42rem (about 70 characters). Headings are sentence case, never all caps.
- Only three heading levels. No heading skips.
- Mono is for: metadata labels, tags, project-kind line, code, filenames, identifiers, version numbers, table figures that need alignment. Do not use mono for headings or paragraphs.
- Numbers in tables and metrics use `font-variant-numeric: tabular-nums`.
- Scientific notation: use real typography, not ASCII. `1.2 × 10<sup>−3</sup>`, `H<sub>2</sub>O`, `p < 0.05`, `n = 24`, `μm`, `±`. Italicise statistical symbols and species names (*p*, *t*, *Danio rerio*). Put a thin space between number and unit (`5&#8239;mm`). Use `<math>`/MathML or KaTeX for equations; centre display equations within the prose column and number them if referenced.
- Inline code uses `<code>` on `--color-surface-sunken`.

---

## D. Spacing & Layout

**Spacing scale (4px base):** `--space-1` 0.25rem, `-2` 0.5, `-3` 0.75, `-4` 1, `-6` 1.5, `-8` 2, `-12` 3, `-16` 4, `-24` 6 (rem). Use only these.

**Widths:** prose `42rem`; wide (tables, figures, header) `64rem`; page container `72rem`; TOC column `13rem`. Container side padding: 1rem (<640px), 1.5rem (≥640px).

**Grid:** single column. At ≥1200px, a two-column grid (`13rem` TOC + content, gap 3rem) when the page has a TOC (`.rj-page.has-toc`). No other grids except the metadata row (auto-fit, min 9rem).

**Sections:** each top-level section has `border-top: 1px solid var(--color-border)` and block padding 3rem (<960px) / 4rem (≥960px). Text children are capped at prose width; opt in to wide with `.rj-wide`.

**Radius:** 4px for tags, code, figure panels. Nothing larger. No shadows.

**Breakpoints:** 640px, 960px, 1200px (min-width, mobile-first).

---

## E. Component Specifications

All classes are in `theme.css`, prefix `rj-`.

**Navigation** (`.rj-nav`). Sticky, bg color, 1px bottom border. Left: project name in mono (`.rj-nav-id`). Right: 3–6 links (`.rj-nav-links`), 13px muted, active link has `aria-current="page"` with a 2px accent underline. Always include a Repository link. Mobile: name on its own row, links on a second row, horizontally scrollable, no hamburger.

**Project header** (`.rj-header`). In order: kind line (`.rj-kind`, mono, muted, e.g. `computational model · agent-based simulation`), `h1`, lede (`.rj-lede`, one or two sentences), metadata row, tags, links. The header answers "what is this?" in under five seconds.

**Metadata row** (`.rj-meta`, a `<dl>`). Mono lowercase labels (`author`, `status`, `language`, `data`, `license`, `updated`), 13px values, rules above and below. Four to six items. Omit unknown items; never write "N/A".

**Tags** (`.rj-tag` in `.rj-tags`). Mono 12px, 1px strong border, transparent background, 4px radius. Non-interactive. Technologies, methods, domains only; max 6.

**Section heading.** `h2` inside `.rj-section`, plain text, no icons, no numbers (unless the content is a sequence), no eyebrow.

**Code block** (`pre.rj-code > code`). Sunken background, 1px border, horizontal scroll, never wrap. Optional filename/language line above with `.rj-code-title`. No syntax-highlight rainbow: if highlighting is needed use text, muted for comments and accent for keywords only.

**Table** (`.rj-table` inside `.rj-table-wrap`). No vertical lines, no zebra stripes. Header has a strong rule beneath; rows have light rules. Numeric columns: class `num`, right-aligned, mono. Caption (`<caption>`, shown below) starts with "Table n." and states units.

**Figure** (`figure.rj-figure`). Panel (`.rj-figure-body`, white surface, 1px border) plus `figcaption`: bold "Figure n." then one to three sentences stating what is shown, parameters, sample size, units. Images need meaningful `alt`.

**Chart container.** A figure whose body holds an `<svg>`/`<canvas>`/library chart. Must be responsive (see F). Placeholder state: `.rj-placeholder` with text beginning `placeholder:`.

**Callout** (`.rj-callout`). Default = key finding (accent bar, soft blue). `.is-caution` = limitation/caveat (warning bar). `.is-note` = neutral aside. Title in bold, 1–3 sentences. Max one or two per page; never stack.

**Citation / references.** In text, bracketed number `<sup class="rj-cite">[1]</sup>` linking to `#ref-1`. List in `ol.rj-refs`, with author, year, title, journal, DOI link. Unconfirmed references carry `<span class="rj-unverified">unverified</span>`.

**Footer** (`.rj-footer`). Author and affiliation left, repository/licence link right. Optional "last updated" in mono. Nothing else.

**Table of contents** (`.rj-toc`). Desktop only (≥1200px), sticky at `top: 5rem`, mono label "on this page", thin left rule, active item shown with accent left border and `aria-current="true"`. Hidden below 1200px (the top nav and short pages suffice). Active state may be driven by a small `IntersectionObserver`; this is the only permitted script in the baseline.

---

## F. Visualization Guidelines

- **Text:** Inter 12–13px, `--color-text-muted` for tick labels, `--color-text` for axis titles. Axis titles always include units, e.g. `Reaction time (ms)`.
- **Axes:** 1px `--color-border-strong` baseline; no top/right frame. Start bar charts at zero. State log scales in the axis title.
- **Gridlines:** horizontal only, 1px `--color-border`, no dashes unless showing a threshold.
- **Data color:** `--data-1…5` in order; mark categories also by line style or marker shape. Show raw points or error bars (state what they are: SD, SEM, 95% CI) wherever sample size allows.
- **Legends:** direct labels on lines when ≤4 series; otherwise a legend above the plot, left-aligned.
- **Annotations:** a thin line plus short text, only for something the reader must notice.
- **Captions:** every figure has one (see Figure component) including n, parameters and data source.
- **Tables:** follow the Table component; align decimals; same precision per column.
- **Responsive:** charts use `viewBox`/fluid width and keep aspect ratio ≥ 4:3 on mobile; reduce tick count and rotate nothing; if still unreadable, allow `overflow-x: auto` inside the figure body with a min width of 32rem. Never clip.
- **Accessibility:** `role="img"` with `aria-label` summarising the finding, or a visible data table / text description beside the chart. Contrast ≥ 3:1 for graphical elements.
- **No chart without real data.** If data is missing, use the placeholder.

---

## G. Page Architecture

Single page per repo by default (static HTML for GitHub Pages). Order and availability:

1. **Project header** (required)
2. Overview
3. Research question / problem statement
4. Methodology
5. Data & inputs
6. Results & findings
7. Technical implementation
8. Limitations
9. Future work
10. References & acknowledgements

All sections except the header are **optional**. Include one only when the repository holds real content for it. Never emit empty sections or "coming soon" headings. If a section is partially known, state what is known and mark gaps explicitly.

**Navigation:** nav links mirror the included sections (max 6; group the rest). Multi-page sites (e.g. a docs page) reuse the same nav and header pattern, with `aria-current="page"` on the active page.

**Hierarchy:** H1 once (project title) → `h2` per section → `h3` for subtopics. Put the most important result near the top (in the overview or a key-finding callout), not buried in Results.

---

## H. Interaction & Animation

- **Hover:** links get thicker underline and darker accent; nav/TOC links change from muted to text color. 120ms, `ease-out`. No lifts, scales or shadows.
- **Focus:** `2px solid var(--color-focus)`, offset 2px, always visible, never removed.
- **Active/current:** `aria-current` styling (accent underline or left bar). No pressed-state effects.
- **Transitions:** color/border-color only, 120ms.
- **Forbidden:** entrance or scroll animations, parallax, counters, typing effects, cursor effects, auto-playing media, smooth-scroll hijacking.
- **Reduced motion:** `prefers-reduced-motion: reduce` disables all transitions (already in `theme.css`).
- **Interactive figures** (sliders, toggles, simulation controls) are allowed when they show the science; animate only in response to user input and offer a pause control.

---

## I. Responsive Guidelines

- **Desktop (≥1200px):** TOC column + 42rem prose; figures and tables may extend to 64rem. Metadata row on one line.
- **Laptop/tablet (640–1199px):** single column, TOC hidden, container padding 1.5rem, metadata wraps to 2–3 columns.
- **Mobile (<640px):** padding 1rem, two-row nav, metadata one or two columns, h1 scales via clamp, section padding 3rem. Body text never below 16px.
- **Tables:** wrap in `.rj-table-wrap` (horizontal scroll). Keep the first column readable; do not hide columns. For narrow tables of ≤3 columns no scrolling is needed.
- **Charts:** see F. **Code:** scrolls horizontally.
- Touch targets ≥ 44px tall for nav and links in lists (nav links have 12–16px block padding).
- Do not hide content on mobile that exists on desktop.

---

## J. Do's and Don'ts

**Do**
- Use tokens and `rj-` components exactly as defined.
- Write plain, specific, sentence-case copy in active voice.
- State sample sizes, units, parameters, versions and data sources.
- State limitations plainly, including "not validated" where true.
- Link to the repository, paper, dataset and licence that actually exist.
- Keep pages light: system-friendly fonts as fallback, no JS frameworks needed.

**Don't**
- Add cards, badges rows, hero banners, stat counters, testimonials, icon grids, gradients, shadows, blur.
- Use ALL CAPS, eyebrow labels, "01 / 02" numbering (unless truly sequential), emoji, or a trailing arrow on links.
- Invent findings, metrics, citations, authorship, awards or deployment status.
- Add colors, fonts, radii or spacing outside the tokens.
- Include a section just to fill the template.

---

## K. Implementation Guidelines

**Architecture:** static HTML + `theme.css`, optionally split into partials by an SSG (Jekyll, Eleventy, Astro, plain includes). One component = one block of markup using `rj-*` classes. No CSS framework.

**Files per repo site:** `index.html`, `theme.css` (copy unchanged), optional `tokens.json`, `assets/` (figures). Place in `docs/` or the root for GitHub Pages.

**Token naming:** `--{category}-{name}[-{variant}]`, categories `color`, `text`, `space`, `width`, `font`, `data`, `radius`, `duration`. Components reference tokens only.

**CSS conventions:** class prefix `rj-`; state modifiers `is-*`; layout helpers `has-*`; low-specificity single-class selectors; no `!important` except the reduced-motion rule.

**Accessibility:** one `h1`; landmarks (`nav`, `main`, `footer`); skip link; `aria-label` on each `nav`; alt text; table `caption`/`th`; visible focus; language attribute; AA contrast; no information in hover only.

**Performance:** no JS by default; images in WebP/PNG/SVG with `width`/`height`, `loading="lazy"` below the fold; charts as static SVG when possible.

**Fonts:** load Inter (400, 500, 600) and IBM Plex Mono (400, 500) with `display=swap` and `preconnect`; or self-host WOFF2 and `<link rel="preload">` the two most used files. Fallback stacks are in the tokens.

---

## L. Project Adaptation Guidelines

**Fixed (never change):** tokens, fonts, nav pattern, header anatomy, section heading style, component styling, footer, spacing scale, heading hierarchy.
**Configurable:** which sections appear and their order (within the Section G order), nav link labels, tags, metadata items, figure/table content, one optional project accent used inside figures only, number of figures.

| Type | Emphasis | Typical sections | Header kind line example |
|---|---|---|---|
| **Research** | Editorial reading, argument, evidence | Overview, Research question, Methodology, Results, Limitations, References | `research project · behavioural neuroscience` |
| **Analytical** | Data first: charts, tables, datasets | Overview, Data & inputs, Methodology, Results (multiple figures, tables), Limitations | `analysis · ERA5-Land reanalysis` |
| **Computational** | Code, architecture, algorithms | Overview, Problem, Methodology (model rules), Technical implementation (code, structure, usage), Results, Limitations | `computational model · agent-based simulation` |

These are content variations only. A computational page may place Technical implementation earlier; a research page may add equations and a longer reference list. None changes visual styling.

---

## M. AI Implementation Instructions

Follow in order:
1. Read this file completely before starting.
2. Inspect the target repository (README, code, data, notebooks, figures, licence, commit history) and understand its real purpose.
3. Identify the content type: research, analytical or computational.
4. Copy `theme.css` unchanged and keep the visual identity.
5. Select only sections for which the repository has real content.
6. Use real project data, text, figures and links from the repository.
7. Never fabricate findings, metrics, achievements, references, dates or collaborators. Mark unknowns as placeholders (`placeholder:` text) or omit them, and tell the user what is missing.
8. Do not redesign the theme.
9. Use only the tokens and components defined here.
10. Make only necessary project-specific adaptations and list them in your final message.

Before finishing, verify: one `h1`; no empty sections; every figure has a caption and alt/label; all links resolve; contrast and focus intact; mobile width 360px has no horizontal page scroll; limitations stated honestly; nothing decorative remains.

Reference example: `index.html` (FearFlow). Match its markup patterns.
