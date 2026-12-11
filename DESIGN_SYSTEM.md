# DESIGN_SYSTEM.md — Swiss Scientific (Design 03)

Standalone design contract for every scientific, analytical and computational GitHub repository website by Shrayansh Tiwari. Read all of it before building. It describes the design as implemented in `design-03-colour.html` (the reference page); where this file and that page disagree, fix the page.

Principle: **One design language. Different research. Consistent clarity.**

---

## 1. Identity

**Name:** Swiss Scientific. A strict-grid, typography-led light theme: flush-left ragged text, hanging section titles, hairline and heavy rules, almost no colour in the interface, and colour reserved for data.

**Communicates:** precision, credibility, restraint. It should look like a carefully set scientific publication, not a website template.

**Principles**
1. Typography and alignment do the work. No decoration.
2. Structure comes from rules and a left title column, not boxes or cards.
3. Interface is black, white and grey. Colour appears in the accent (small) and in data (meaningful).
4. Charts are first-class content, styled as carefully as text.
5. Real content only. Illustrative content is labelled as such.

**Light theme only.** Never use dark backgrounds, dark sections or a dark mode.

**Never use:** gradients, shadows, blur, glassmorphism, glows, rounded cards, pills, badges, decorative icons or illustrations, hero banners, giant type, entrance or scroll animation, stat counters, three-column card grids, emoji, all-caps labels, red as an accent.

---

## 2. Colour

### 2.1 Interface tokens (fixed)

| Token | Hex | Use |
|---|---|---|
| `--bg` | `#FFFFFF` | Page background |
| `--fg` | `#000000` | Text, headings, heavy rules, chart axes |
| `--mute` | `#555555` | Lede, captions, labels, chart tick text (contrast 7.5:1 on white) |
| `--rule` | `#CFCFCF` | Hairlines, table rows, gridlines, figure borders |
| `--tint` | `#F5F5F5` | Code block background only |
| `--acc` | `#332288` | Accent (default indigo): links, section numbers, focus ring |
| `--ok` | `#117733` | Success / validated |
| `--warn` | `#8A5A00` | Caution, "unverified" marks |
| `--err` | `#A32B2B` | Errors only; never an accent |

### 2.2 Accent (configurable, one per project)

Default **indigo `#332288`** (contrast ≈ 12:1 on white). It matches the first colour of the default chart palette. Permitted alternatives: petrol `#0B5563`, forest `#1F5A3C`, umber `#7A4B1E`. One accent per site. Use the accent only for: links, section numbers, focus outlines, and the active state of navigation. Never for large fills, backgrounds, buttons or headings.

### 2.3 Categorical data palettes (choose one per site; never mix)

Colour-blind-safe schemes from Paul Tol and from Okabe and Ito. Apply colours **in order**. Maximum 3–4 series per chart; if more are needed, facet the chart.

| Palette | Colours in order | Use |
|---|---|---|
| **Tol muted (default)** | `#332288` `#CC6677` `#117733` `#88CCEE` `#DDCC77` `#AA4499` `#44AA99` `#882255` `#999933` | General categories; best on white |
| **Tol bright** | `#4477AA` `#EE6677` `#228833` `#CCBB44` `#66CCEE` `#AA3377` `#BBBBBB` | Thin lines needing more contrast |
| **Okabe–Ito** | `#0072B2` `#D55E00` `#009E73` `#E69F00` `#56B4E9` `#CC79A7` `#F0E442` | Journal-conventional alternative |

Series CSS variables used by the reference page: `--s1`, `--s2`, `--s3` = first three colours of the chosen palette (default `#332288`, `#CC6677`, `#117733`). Neutral/"other"/control series: `#BBBBBB` or `--mute`. Do not use yellows (`#F0E442`, `#CCBB44`, `#DDCC77`) for lines or text on white; use them only for filled areas.

*Verification note:* the schemes were confirmed by search; only `#4477AA` was visible in the retrieved sources. Check the remaining hex values against Paul Tol's technical note (SRON/EPS/TN/09-002) before publishing.

### 2.4 Sequential and diverging data

- **Sequential (heatmaps, density, magnitude): viridis.** Five stops: `#440154` `#3B528B` `#21908C` `#5DC863` `#FDE725`, interpolated linearly. Low = dark purple, high = yellow.
- **Diverging (change from a reference, correlations): Tol BuRd** (blue ↔ red through a pale centre) or ColorBrewer RdBu-like scales, centred on a meaningful zero. Never use a rainbow or jet scale.
- Print the value in each heatmap cell when there are ≤ 25 cells. Cell text: white if the cell luminance < 140, otherwise black.

### 2.5 Rules
- Never use colour alone to carry meaning. Pair with line style, marker shape, direct label or printed values.
- Text contrast ≥ 4.5:1; graphical elements ≥ 3:1.
- Do not use red/green as the only contrast between two series.
- Each colour keeps the same meaning across all figures on a site (e.g. "Chemical cue" is always `--s1`).

---

## 3. Typography

**Families**
- Text and headings: `"Helvetica Neue", Helvetica, Arial, "Liberation Sans", "Noto Sans", system-ui, sans-serif` (system fonts, no web-font download).
- Code and technical identifiers: `"IBM Plex Mono", ui-monospace, Menlo, monospace`. Loading IBM Plex Mono (400) is optional; the fallback is acceptable.
- No serif in this theme.

| Role | Size | Weight | Line height | Tracking | Colour |
|---|---|---|---|---|---|
| h1 | 2.1rem (1.75rem on mobile) | 700 | 1.15 | −0.025em | `--fg` |
| Lede | 1.12rem | 400 | 1.55 | 0 | `--mute` |
| h2 (section title) | 0.95rem | 700 | 1.3 | 0 | `--fg` |
| Body | 1rem | 400 | 1.55 | 0 | `--fg` |
| Kind line (above h1) | 0.82rem | 400 | 1.4 | 0 | `--mute` |
| Metadata label (dt) | 0.78rem | 700 | 1.4 | 0 | `--fg` |
| Metadata value (dd) | 0.92rem | 400 | 1.4 | 0 | `--fg` |
| Captions, notes | 0.86rem | 400 | 1.5 | 0 | `--mute` |
| Table text | 0.9rem | 400 | 1.45 | 0 | `--fg` |
| Chart text | 12px | 400 (labels 700) | — | 0 | `--mute` |
| Code | 0.8rem | 400 | 1.55 | 0 | `--fg` |

Rules
- Text is **flush left, ragged right**. Never justify. Never centre body text.
- Prose fills the fluid right column cleanly according to screen size. Headings are sentence case.
- Only h1 and h2 are used in the baseline; add an h3 at 1rem/700 only when needed.
- Section titles are small and bold (0.95rem) on purpose; hierarchy comes from position and rules, not size.
- Table figures use `font-variant-numeric: tabular-nums`; numeric columns right-aligned.
- Scientific notation: use real typography: `1.2 × 10<sup>−3</sup>`, `H<sub>2</sub>O`, `p < 0.05`, `n = 50`, `μm`, `±`, thin space between number and unit. Italicise statistical symbols and species names. Use KaTeX or MathML for equations.

---

## 4. Spacing and layout

**Spacing scale (rem):** 0.25, 0.5, 0.75, 1, 1.5, 2, 2.25, 3. Use only these.
- Page container: `width: 100%` (`max-width: none`), padding `2rem clamp(1rem, 2vw, 2.5rem) 4rem` so it fits the full viewport width with no empty side margins.
- Section gap: 2.25rem above each section. Space after paragraph: 1em.
- Radius: 0 everywhere. Shadows: none.

**Rules (the main structural device)**
- Header top: 4px solid `--fg`.
- Metadata row top: 1px solid `--fg`.
- Each section top: 1px solid `--fg`, with 0.8rem padding below it.
- Hairlines (table rows, figure borders, gridlines): 1px `--rule`.

**Grid (desktop ≥ 900px)**
- Each section is a two-column grid: `clamp(11rem, 18vw, 18rem)` title column + `minmax(0, 1fr)` content column, column gap `clamp(1.5rem, 3vw, 3.5rem)`. The `h2` (with its number) sits in the left column; all other content sits in the right column.
- All content (prose, lists, figures, paired figures, tables, code blocks) fills the fluid right column according to screen size.
- Header (`.head`) and `footer` span the full page container width (`100%`).
- Paired figures may sit side by side in a 2-column grid (gap 2rem) when each stays legible.

**Mobile (< 900px):** single column; the section title sits above its content; metadata wraps in an auto-fit grid (`repeat(auto-fit, minmax(9rem, 1fr))`).

**Breakpoints:** 600px (stack palette rows, h1 shrink), 900px (two-column sections and paired figures).

---

## 5. Components

All components are plain HTML with the classes below.

**Header** (`.head`): 4px top rule, then kind line (`Computational model · agent-based simulation`), h1, lede (1–2 sentences). Answers "what is this?" in five seconds.

**Metadata row** (`dl.meta`): 3–6 items (Author, Status, Language, Data, Licence, Repository). Bold label above value. 1px black rule above. Omit unknown items; never write "N/A".

**Section** (`section > h2 + content`): `h2` contains `<span class="n">n</span>` (the number, in `--acc`) then the title. Numbering is sequential across the page.

**Links:** `--acc`, underlined, no arrows. Hover: no colour change required; keep underline.

**Table:** no vertical lines, no zebra. Header cell bottom border 1px black, bold; body rows 1px `--rule`. Caption below, starting `Table n.` in bold then description with units. Wrap in a horizontally scrollable container on mobile.

**Figure** (`figure.fig`): 1px `--rule` frame, 0.75rem padding, white background; caption below, `Figure n.` in bold, then one to three sentences with sample size, parameters, units and data source.

**Code block:** `--tint` background, 1px `--rule` border, horizontal scroll, never wrap; Plex Mono 0.8rem. No syntax rainbow: comments `--mute`, keywords `--acc` at most.

**Illustrative note** (`.illus`): used whenever data is invented or placeholder. 0.85rem `--mute`, 2px `--rule` left bar. Text begins "Illustrative content."

**Callout (only if needed):** 3px left border in `--acc` (finding) or `--warn` (caution), no background fill, bold title line. Max one per page.

**References:** numbered list, 0.9rem; author, year, title, journal, DOI. Anything not verified carries `(unverified)` in `--warn`. Never invent a reference.

**Footer:** author, affiliation, repository link, optional "last updated". One line, 0.86rem `--mute`, 1px black rule above.

**Navigation (multi-page sites):** a single text row at the top, 0.86rem, `--mute`; current page `--fg` with a 2px black underline. No hamburger, no icons.

---

## 6. Charts and visualisation

**Container:** a figure as above. SVG (preferred) with `viewBox="0 0 640 300"` and `width: 100%`; scales fluidly. Include `role="img"` and an `aria-label` that states the finding (or a `<title>`).

**Axes and grid**
- Axis line: 1px `--fg` (x-axis baseline only; no frame, no top/right axes).
- Gridlines: horizontal only, 1px `--rule`.
- Tick labels: 12px `--mute`; y labels right-aligned 8px from the axis.
- Axis titles: 12px `--mute`, include units: `Time to 50% alarmed (steps)`.
- Start bar charts at zero; state log scales in the axis title.

**Series**
- Palette: §2.3 in order. Line width 2.25px. Bars: solid fill, no outline, 8px gap between bars in a group.
- Differentiate lines also by dash: solid, `6 4`, `1.5 3.5`.
- Label lines directly at their ends or mid-curve in the series colour, bold 12px. Use a small legend (square swatch + text, 0.82rem) for bar charts.
- Error bars: 1px black, with caps; state SD / SEM / 95% CI in the caption. Show raw points where n allows.

**Heatmaps:** viridis (§2.4), cell values printed, colour bar at the right with min and max labelled, axis titles with units.

**Responsive:** charts scale with width; keep text ≥ 11px effective. If a chart becomes illegible below 480px, allow horizontal scroll inside the figure frame (min width 32rem) rather than shrinking text.

**Accessibility:** colour + shape/dash/label; contrast ≥ 3:1 for marks; provide a table or textual description for key charts.

**Data honesty:** never invent data. Missing data → a framed placeholder reading `placeholder:` plus what belongs there.

---

## 7. Page architecture

Required: header. Optional sections, in this order, included only when real content exists: Overview, Research question, Methodology, Data and inputs, Results and findings, Technical information, Limitations, Future work, Colour/figure notes (if relevant), References and acknowledgements. Never create empty sections.

Put the most important result near the top (in the lede or Overview). Always state limitations plainly, including "not validated against experimental data" when true.

---

## 8. Interaction and motion

- Hover: links keep the underline; nav items go from `--mute` to `--fg`. 120ms colour change only.
- Focus: `2px solid var(--acc)`, offset 2px, always visible.
- No animation, parallax, scroll effects or auto-playing media. Respect `prefers-reduced-motion`.
- Interactive controls (when they illuminate the science) use text buttons: 1px `--rule` border, 0 radius; selected state has a black border and bold text.

---

## 9. Implementation

**Token block (copy as-is)**
```css
:root{
  --bg:#FFFFFF; --fg:#000000; --mute:#555555; --rule:#CFCFCF; --tint:#F5F5F5;
  --acc:#332288; --ok:#117733; --warn:#8A5A00; --err:#A32B2B;
  --s1:#332288; --s2:#CC6677; --s3:#117733;   /* Tol muted, in order */
  --font-sans:"Helvetica Neue",Helvetica,Arial,"Liberation Sans","Noto Sans",system-ui,sans-serif;
  --font-mono:"IBM Plex Mono",ui-monospace,Menlo,monospace;
  --measure:none; --page:100%; --title-col:clamp(11rem,18vw,18rem);
}
```
- Static HTML + one CSS file; no framework required. Class names are short and semantic (`.head`, `.meta`, `.n`, `.fig`, `.fb`, `.illus`).
- Charts: inline SVG using the CSS variables (`stroke: var(--s1)`), so changing palette needs no chart code changes.
- Accessibility: one h1, landmarks, alt/aria on charts, table captions, visible focus, `lang` attribute, AA contrast.
- Performance: system fonts, no JS by default, optimised images with width/height.

---

## 10. Adapting to project types

**Fixed:** tokens, fonts, rules, grid, header anatomy, section style, component styling, chart conventions.
**Configurable:** which sections appear, nav labels, metadata items, accent (from §2.2), chart palette (from §2.3), number of figures.

| Type | Emphasis | Typical sections |
|---|---|---|
| Research | Argument and evidence | Overview, Research question, Methodology, Results, Limitations, References |
| Analytical | Charts, tables, datasets | Overview, Data and inputs, Methodology, Results (several figures), Limitations |
| Computational | Code and architecture | Overview, Methodology, Technical information (code, structure, usage), Results, Limitations |

These are content variations only, not visual themes.

---

## 11. Do and don't

**Do:** keep the grid; hang section titles in the left column; use rules for structure; label axes with units; give every figure a caption; keep colour for data; state sample sizes and limitations; label illustrative content.
**Don't:** add cards, shadows, rounded corners, gradients, icons, badges, dark sections, serif fonts, justified text, red accents, rainbow colour scales, or invented findings.

---

## 12. Instructions for AI tools

1. Read this file completely before starting.
2. Inspect the target repository (README, code, data, notebooks, figures, licence) and understand its real purpose.
3. Identify the type: research, analytical or computational.
4. Preserve the visual identity; do not redesign the theme.
5. Use only the tokens, components and chart conventions defined here.
6. Include only sections for which real content exists.
7. Use real project data. Never fabricate findings, metrics, references, dates or authorship. Mark placeholders and illustrative content explicitly.
8. Pick the accent (§2.2) and chart palette (§2.3) once per site and use them consistently.
9. Make only necessary project-specific adaptations and list them in your final message.
10. Before finishing, check: one h1; no empty sections; every figure captioned with units and n; colour never the only cue; no horizontal page scroll at 360px; links resolve; no dark or decorative elements.
