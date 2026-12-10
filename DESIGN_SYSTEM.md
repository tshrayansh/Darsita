# DESIGN_SYSTEM.md — Minimal Swiss (v2.0)

Standalone design contract for every GitHub repository website by Shrayansh Tiwari, based on **Design 03: Minimal Swiss**. Read it completely before building. Reference implementation files in this folder: `theme.css` (all tokens and components), `tokens.json` (same tokens), `index.html` (worked example, a computational project).

Principle: **Strict grid. Flush-left ragged type. Heavy top rules.**

---

## A. Design Identity

**Name:** Minimal Swiss. International Typographic Style applied to scientific and technical documentation.

**Impression:** crisp, structural, high-contrast, unadorned. Structure comes from a strict two-column grid, heavy black top rules, and Swiss red accents—not boxes, cards, or decoration.

**Communicates:** analytical precision, structural clarity, technical competence, honesty about data and limitations.

**Principles**
1. Strict grid: on desktop (≥960px), section headings (`h2`) hang in a `15rem` left column while body prose, tables, code, and figures occupy the right column.
2. Flush-left, ragged-right typography throughout. Never justify text or centre headings.
3. Heavy top rules (`2px solid var(--color-border-strong)`) separate major sections, table headers, code blocks, figures, and the footer.
4. Sharp geometry: `0px` border radius everywhere. No shadows, gradients, or blurs.
5. Honest content. Real data only; placeholders are labelled; limitations are stated.

**Must avoid:** rounded corners, shadows, gradients, glassmorphism, glows, blur, floating shapes, decorative icons or illustrations, decorative charts, card grids, SaaS landing layouts, filler sections, scroll or entrance animations, all-caps labels, eyebrow labels above headings, skill bars, fake metrics.

---

## B. Color System

Semantic tokens only. Never hard-code hex values in components.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--color-bg` | `#FFFFFF` | `#0D0D0D` | Page background |
| `--color-surface` | `#FFFFFF` | `#161616` | Figure/chart panels |
| `--color-surface-sunken` | `#F4F4F4` | `#1C1C1C` | Code blocks, inline code, notes |
| `--color-text` | `#000000` | `#FFFFFF` | Body and headings |
| `--color-text-muted` | `#525252` | `#A3A3A3` | Lede, captions, metadata labels |
| `--color-text-faint` | `#737373` | `#737373` | Non-essential only (not for body text) |
| `--color-border` | `#D4D4D4` | `#2E2E2E` | Table rows, subtle dividers |
| `--color-border-strong` | `#000000` | `#FFFFFF` | Heavy top rules, nav/footer rules, tag outlines |
| `--color-accent` | `#C8102E` | `#FF4D6A` | Swiss red: links, active nav, kind line, callout bar |
| `--color-accent-hover` | `#9E0B22` | `#FF7A90` | Link hover |
| `--color-accent-soft` | `#FBEAEC` | `#2B1217` | Key-finding callout background |
| `--color-success` | `#166534` | `#4ADE80` | Validated/passed states |
| `--color-warning` | `#854D0E` | `#FBBF24` | Caution callouts, unverified marks |
| `--color-error` | `#C8102E` | `#FF4D6A` | Errors, failed states |

**Data colors** (colour-blind-aware, use in order): `--data-1` `#C8102E`, `--data-2` `#000000`, `--data-3` `#005A9C`, `--data-4` `#B45309`, `--data-5` `#525252` (dark equivalents in `theme.css`).

**Rules**
- Body text contrast ≥ 4.5:1 (light `text` on `bg` = 21.00:1, `text-muted` = 7.81:1, `accent` = 5.88:1; dark `text` on `bg` = 19.44:1, `text-muted` = 7.70:1, `accent` = 6.04:1).
- One accent (Swiss red `#C8102E`). A project may add **one** restrained secondary hue only if it identifies the project, and only in its figures, never in chrome.
- Dark theme follows `prefers-color-scheme`; `data-theme="light|dark"` on `<html>` overrides. Light (`#FFFFFF`) is the primary design.
- Never convey meaning by color alone; pair with labels, markers or line styles.

---

## C. Typography System

**Families:** Helvetica Neue / Arial (`"Helvetica Neue", Helvetica, Arial, system-ui, sans-serif`) for text; system monospace (`ui-monospace, "SFMono-Regular", Menlo, Consolas, "Liberation Mono", monospace`) for technical metadata, labels, identifiers, code. Zero external font requests required.

| Role | Size | Weight | Line height | Letter spacing |
|---|---|---|---|---|
| h1 | `clamp(2rem, 1.5rem + 2.2vw, 2.75rem)` | 700 | 1.1 | −0.025em |
| h2 (hanging) | 1.25rem | 700 | 1.25 | −0.01em |
| h3 | 1.125rem | 700 | 1.35 | 0 |
| Lede | 1.125rem | 400 | 1.55 | 0 |
| Body | 1rem (16px) | 400 | 1.6 | 0 |
| Small / captions / tables | 0.8125rem | 400 | 1.5 | 0 |
| Mono label | 0.75–0.8125rem | 400 | 1.4 | 0 |

Rules
- Flush-left, ragged-right type. Prose measure ≤ 42rem (about 70 characters). Headings are sentence case, never all caps.
- Only three heading levels. No heading skips.
- Mono is for: metadata labels, tags, project-kind line, code, filenames, identifiers, version numbers, table figures that need alignment. Do not use mono for headings or paragraphs.
- Numbers in tables and metrics use `font-variant-numeric: tabular-nums`.
- Scientific notation: use real typography, not ASCII. `1.2 × 10<sup>−3</sup>`, `H<sub>2</sub>O`, `p < 0.05`, `n = 24`, `μm`, `±`. Italicise statistical symbols and species names (*p*, *t*, *Danio rerio*). Put a thin space between number and unit (`5&#8239;mm`). Use `<math>`/MathML or KaTeX for equations; left-align display equations within the prose column and number them if referenced.
- Inline code uses `<code>` on `--color-surface-sunken`.

---

## D. Spacing & Layout

**Spacing scale (4px base):** `--space-1` 0.25rem, `-2` 0.5, `-3` 0.75, `-4` 1, `-6` 1.5, `-8` 2, `-12` 3, `-16` 4, `-24` 6 (rem). Use only these.

**Widths:** prose `42rem`; wide (header, full-width figures) `64rem`; page container `72rem`; hanging-title left column `15rem`. Container side padding: 1rem (<640px), 1.5rem (≥640px).

**Grid:** single column below 960px. At ≥960px, every `.ms-section` forms a strict two-column grid (`15rem` left column for `h2` + `minmax(0, 1fr)` right column for content, column gap `3rem`). No other grids except the metadata row and inline contents index (`auto-fit`).

**Sections:** each top-level section has a heavy top rule (`border-top: 2px solid var(--color-border-strong)`) and block padding `2rem`–`3rem` (<960px) / `3rem`–`4rem` (≥960px). Text children in the right column are capped at prose width (`42rem`); opt in to full right-column width with `.ms-wide`.

**Radius:** `0px` everywhere. No shadows.

**Breakpoints:** 640px, 960px, 1200px (min-width, mobile-first).

---

## E. Component Specifications

All classes are in `theme.css`, prefix `ms-`.

**Navigation** (`.ms-nav`). Sticky, bg color, `2px solid var(--color-border-strong)` bottom border. Left: project name in bold sans (`.ms-nav-id`). Right: 3–6 links (`.ms-nav-links`), 13px muted, active link has `aria-current="page"` with a 2px accent underline. Always include a Repository link. Mobile: name on its own row, links on a second row, horizontally scrollable, no hamburger.

**Project header** (`.ms-header`). In order: kind line (`.ms-kind`, mono, accent red, e.g. `computational model · agent-based simulation`), `h1`, lede (`.ms-lede`, one or two sentences), metadata row, tags, links, and optional numbered contents index (`.ms-toc`). The header answers "what is this?" in under five seconds.

**Metadata row** (`.ms-meta`, a `<dl>`). Mono lowercase labels (`author`, `status`, `language`, `data`, `license`, `updated`), 13px values, `2px solid var(--color-border-strong)` top rule and `1px solid var(--color-border)` bottom rule. Four to six items. Omit unknown items; never write "N/A".

**Tags** (`.ms-tag` in `.ms-tags`). Mono 12px, `1px solid var(--color-border-strong)` border, transparent background, `0px` radius. Non-interactive. Technologies, methods, domains only; max 6.

**Section heading.** `h2` inside `.ms-section`, hanging in the `15rem` left column on desktop (≥960px), plain text, no icons, no eyebrow. Numbered prefixes (e.g., `1 Overview`) are allowed when matching a numbered contents index.

**Code block** (`pre.ms-code > code`). Sunken background, `2px solid var(--color-border-strong)` top rule, `1px solid var(--color-border)` bottom rule, horizontal scroll, never wrap. Optional filename/language line above with `.ms-code-title`. No syntax-highlight rainbow: if highlighting is needed use text, muted for comments and accent for keywords only.

**Table** (`.ms-table` inside `.ms-table-wrap`). No vertical lines, no zebra stripes. Header has `2px solid var(--color-border-strong)` top and bottom rules; rows have `1px solid var(--color-border)` rules. Numeric columns: class `num`, right-aligned, mono. Caption (`<caption>`, shown below) starts with "Table n." and states units.

**Figure** (`figure.ms-figure`). Panel (`.ms-figure-body`, `2px solid var(--color-border-strong)` top rule, `1px solid var(--color-border)` bottom rule) plus `figcaption`: bold "Figure n." then one to three sentences stating what is shown, parameters, sample size, units. Images need meaningful `alt`.

**Chart container.** A figure whose body holds an `<svg>`/`<canvas>`/library chart. Must be responsive (see F). Placeholder state: `.ms-placeholder` with text beginning `placeholder:`.

**Callout** (`.ms-callout`). Default = key finding (`4px solid var(--color-accent)` left bar, soft red background). `.is-caution` = limitation/caveat (warning bar, sunken background). `.is-note` = neutral aside (strong border bar, sunken background). Title in bold, 1–3 sentences. Max one or two per page; never stack.

**Citation / references.** In text, bracketed number `<sup class="ms-cite">[1]</sup>` linking to `#ref-1`. List in `ol.ms-refs`, with author, year, title, journal, DOI link. Unconfirmed references carry `<span class="ms-unverified">unverified</span>`.

**Footer** (`.ms-footer`). `2px solid var(--color-border-strong)` top rule. Author and affiliation left, repository/licence link right. Optional "last updated" in mono. Nothing else.

**Contents index** (`.ms-toc`). Placed at the bottom of `.ms-header`, mono label "contents", multi-column grid of anchor links to the page's numbered sections. Pure HTML, zero JS required.

---

## F. Visualization Guidelines

- **Text:** Helvetica Neue / Arial 12–13px, `--color-text-muted` for tick labels, `--color-text` for axis titles. Axis titles always include units, e.g. `Reaction time (ms)`.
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

**Navigation:** nav links mirror the primary sections (max 6; group the rest). Multi-page sites (e.g. a docs page) reuse the same nav and header pattern, with `aria-current="page"` on the active page.

**Hierarchy:** H1 once (project title) → `h2` per section (hanging in the left column) → `h3` for subtopics. Put the most important result near the top (in the overview or a key-finding callout), not buried in Results.

---

## H. Interaction & Animation

- **Hover:** links get thicker underline and darker accent; nav links change from muted to text color. 120ms, `ease-out`. No lifts, scales or shadows.
- **Focus:** `2px solid var(--color-focus)`, offset 2px, always visible, never removed.
- **Active/current:** `aria-current` styling (accent underline). No pressed-state effects.
- **Transitions:** color/border-color only, 120ms.
- **Forbidden:** entrance or scroll animations, parallax, counters, typing effects, cursor effects, auto-playing media, smooth-scroll hijacking.
- **Reduced motion:** `prefers-reduced-motion: reduce` disables all transitions (already in `theme.css`).
- **Interactive figures** (sliders, toggles, simulation controls) are allowed when they show the science; animate only in response to user input and offer a pause control.

---

## I. Responsive Guidelines

- **Desktop (≥960px):** two-column `.ms-section` grid (`15rem` hanging `h2` + `42rem` prose/content column). Metadata row on one line.
- **Tablet (640–959px):** single column, `h2` stacks above section content, container padding `1.5rem`, metadata wraps cleanly.
- **Mobile (<640px):** padding `1rem`, two-row nav, metadata one or two columns, `h1` scales via clamp, section padding `2rem`–`3rem`. Body text never below `16px`.
- **Tables:** wrap in `.ms-table-wrap` (horizontal scroll). Keep the first column readable; do not hide columns. For narrow tables of ≤3 columns no scrolling is needed.
- **Charts:** see F. **Code:** scrolls horizontally.
- Touch targets ≥ 44px tall for nav and links in lists (nav links have 12–16px block padding).
- Do not hide content on mobile that exists on desktop.

---

## J. Do's and Don'ts

**Do**
- Use tokens and `ms-` components exactly as defined.
- Write plain, specific, sentence-case, flush-left copy in active voice.
- State sample sizes, units, parameters, versions and data sources.
- State limitations plainly, including "not validated" where true.
- Link to the repository, paper, dataset and licence that actually exist.
- Keep pages light: system-native Swiss fonts, zero external dependencies, zero JS required.

**Don't**
- Add rounded corners, cards, badges rows, hero banners, stat counters, testimonials, icon grids, gradients, shadows, blur.
- Use ALL CAPS, eyebrow labels, justified text, centred titles, emoji, or a trailing arrow on links.
- Invent findings, metrics, citations, authorship, awards or deployment status.
- Add colors, fonts, radii or spacing outside the tokens.
- Include a section just to fill the template.

---

## K. Implementation Guidelines

**Architecture:** static HTML + `theme.css`, optionally split into partials by an SSG (Jekyll, Eleventy, Astro, plain includes). One component = one block of markup using `ms-*` classes. No CSS framework.

**Files per repo site:** `index.html`, `theme.css` (copy unchanged), optional `tokens.json`, `assets/` (figures). Place in `docs/` or the root for GitHub Pages.

**Token naming:** `--{category}-{name}[-{variant}]`, categories `color`, `text`, `space`, `width`, `font`, `data`, `radius`, `duration`. Components reference tokens only.

**CSS conventions:** class prefix `ms-`; state modifiers `is-*`; layout helpers `has-*`; low-specificity single-class selectors; no `!important` except the reduced-motion rule.

**Accessibility:** one `h1`; landmarks (`nav`, `main`, `footer`); skip link; `aria-label` on each `nav`; alt text; table `caption`/`th`; visible focus; language attribute; AA contrast; no information in hover only.

**Performance:** zero JS by default; zero external font requests; images in WebP/PNG/SVG with `width`/`height`, `loading="lazy"` below the fold; charts as static SVG when possible.

---

## L. Project Adaptation Guidelines

**Fixed (never change):** tokens, fonts, nav pattern, header anatomy, hanging left-column section heading style, heavy top rules, component styling, footer, spacing scale, heading hierarchy.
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
