# MINIMAL_SWISS.md — Single-File Website Design Spec (v2.0)

**Self-contained, copy-paste-ready specification for any GitHub repository website by Shrayansh Tiwari.**  
Drop this single `.md` file into any repository and prompt an AI:  
> *"Read `MINIMAL_SWISS.md` completely and build this repository's website in `docs/` (or root)."*

No external files (`theme.css`, `tokens.json`, `index.html`) are needed—everything is embedded below.

---

## 1. Design Identity (Design 03: Minimal Swiss)

**Principle:** **Strict grid. Flush-left ragged type. Heavy top rules.**

- **Impression:** crisp, structural, high-contrast, unadorned. International Typographic Style applied to scientific and technical documentation.
- **Core rules:**
  1. **Strict grid:** on desktop (`≥960px`), every top-level section (`h2`) hangs in a `15rem` left column while prose, tables, code, and figures occupy the right column.
  2. **Flush-left, ragged-right** typography throughout. Never justify text or centre headings.
  3. **Heavy top rules:** `2px solid var(--color-border-strong)` separates major sections, table headers, code blocks, figures, and the footer.
  4. **Sharp geometry:** `0px` border radius everywhere. No shadows, gradients, or blurs.
  5. **Honest content:** real data only; label placeholders (`placeholder: ...`); state limitations plainly.
- **Must avoid:** rounded corners, shadows, gradients, glassmorphism, glows, blur, floating shapes, decorative icons/illustrations/charts, card grids, SaaS landing layouts, filler sections, scroll/entrance animations, all-caps labels, eyebrow labels above headings, skill bars, fake metrics, trailing arrows on links.

---

## 2. Color System & Tokens

Semantic tokens only. Never hard-code hex values in components.

| Token | Light (Primary) | Dark (`prefers-color-scheme` / `data-theme="dark"`) | Use |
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

- **Data colors** (colour-blind-aware, use in order):
  - Light: `#C8102E`, `#000000`, `#005A9C`, `#B45309`, `#525252`
  - Dark: `#FF4D6A`, `#FFFFFF`, `#60A5FA`, `#FBBF24`, `#A3A3A3`
- **Contrast:** all body/UI text pairs pass WCAG AA (`≥4.5:1`): light `text` on `bg` = `21.00:1`, `text-muted` = `7.81:1`, `accent` = `5.88:1`; dark `text` on `bg` = `19.44:1`, `text-muted` = `7.70:1`, `accent` = `6.04:1`.
- **Accent rule:** one accent (Swiss red). A project may add **one** restrained secondary hue only in its figures, never in chrome.
- **Never convey meaning by color alone**; pair with labels, markers, or line styles.

---

## 3. Typography & Layout Rules

- **Fonts (zero external requests):**
  - Sans: `"Helvetica Neue", Helvetica, Arial, system-ui, sans-serif`
  - Mono: `ui-monospace, "SFMono-Regular", Menlo, Consolas, "Liberation Mono", monospace`
- **Scale:**
  - `h1`: `clamp(2rem, 1.5rem + 2.2vw, 2.75rem)`, weight `700`, line-height `1.1`, letter-spacing `-0.025em`
  - `h2` (hanging): `1.25rem`, weight `700`, line-height `1.25`, letter-spacing `-0.01em`
  - `h3`: `1.125rem`, weight `700`, line-height `1.35`
  - Lede: `1.125rem`, weight `400`, line-height `1.55`
  - Body: `1rem` (16px), weight `400`, line-height `1.6`
  - Small / captions / tables: `0.8125rem`
  - Mono labels: `0.75–0.8125rem`
- **Spacing scale (4px base):** `--space-1` (`0.25rem`), `-2` (`0.5rem`), `-3` (`0.75rem`), `-4` (`1rem`), `-6` (`1.5rem`), `-8` (`2rem`), `-12` (`3rem`), `-16` (`4rem`), `-24` (`6rem`).
- **Widths:** prose `42rem`, wide `64rem`, page `72rem`, left hanging-title column `15rem`, radius `0px`.
- **Breakpoints:** `640px`, `960px`, `1200px` (mobile-first).
- **Scientific notation:** use real typography (`1.2 × 10<sup>−3</sup>`, `H<sub>2</sub>O`, `p < 0.05`, `n = 24`, `μm`, `±`), italicise statistical symbols and species names (*p*, *t*, *Danio rerio*), thin space between number and unit (`5&#8239;mm`), and `tabular-nums` in tables.

---

## 4. Page Architecture & Components (`ms-*`)

Single static HTML page (`index.html` + `theme.css`) by default. Include only sections for which the repository has real content (never emit empty sections or "coming soon" headings):

1. **Project header** (required): `.ms-kind` (mono, accent red), `h1`, `.ms-lede` (1–2 sentences), `.ms-meta` (`<dl>` with 4–6 lowercase mono labels; omit unknowns, never write "N/A"), `.ms-tags` (max 6 mono tags), `.ms-links`, and optional `.ms-toc` (numbered contents index).
2. Overview
3. Research question / problem statement
4. Methodology
5. Data & inputs
6. Results & findings (put the most important result near the top, not buried)
7. Technical implementation
8. Limitations
9. Future work
10. References & acknowledgements

**Component rules:**
- **Navigation (`.ms-nav`):** sticky, `2px solid var(--color-border-strong)` bottom border, project name left (`.ms-nav-id`), 3–6 links right (`.ms-nav-links`, always include Repository), `aria-current="page"` on active page.
- **Sections (`.ms-section`):** `2px solid var(--color-border-strong)` top rule. On desktop (`≥960px`), `h2` hangs in column 1 (`15rem`), content sits in column 2 (`max-width: 42rem`; use `.ms-wide` for full right-column width).
- **Code (`.ms-code-title` + `pre.ms-code > code`):** sunken bg, `2px` top rule, `1px` bottom rule, horizontal scroll. No rainbow syntax highlighting.
- **Tables (`.ms-table-wrap > table.ms-table`):** no vertical lines or zebra stripes; `2px` top/bottom rules on `thead th`; `num` class for right-aligned mono numbers; `<caption>` below starting with `Table n.`.
- **Figures (`figure.ms-figure`):** `.ms-figure-body` + `figcaption` starting with `<b>Figure n.</b>` stating parameters, `n`, units. Use `.ms-placeholder` (`placeholder: ...`) when real figures are missing.
- **Visualizations:** Helvetica Neue / Arial 12–13px, `1px` baseline axes (no top/right frame), horizontal gridlines only, direct labels when `≤4` series, responsive `viewBox` SVG, `role="img"` + `aria-label`, contrast `≥3:1`.
- **Callouts (`.ms-callout`):** default (key finding, accent bar + soft red bg), `.is-caution` (warning bar), `.is-note` (strong border bar). Max 1–2 per page; never stack.
- **References (`.ms-cite` + `ol.ms-refs`):** bracketed superscripts linking to `#ref-n`; mark unconfirmed citations with `<span class="ms-unverified">unverified</span>`.
- **Footer (`.ms-footer`):** `2px` top rule, author/affiliation left, repo/licence link right.
- **Interaction:** `120ms ease-out` color/border transitions only; visible `2px solid var(--color-focus)` focus outline; `prefers-reduced-motion: reduce` supported; zero JS required.

---

## 5. Project Adaptation Guide

| Type | Emphasis | Typical sections | Header `.ms-kind` example |
|---|---|---|---|
| **Research** | Editorial reading, argument, evidence | Overview, Research question, Methodology, Results, Limitations, References | `research project · behavioural neuroscience` |
| **Analytical** | Data first: charts, tables, datasets | Overview, Data & inputs, Methodology, Results, Limitations | `analysis · ERA5-Land reanalysis` |
| **Computational** | Code, architecture, algorithms | Overview, Problem, Methodology, Technical implementation, Results, Limitations | `computational model · agent-based simulation` |

---

## 6. Complete `theme.css` (Copy Verbatim)

Save this exact CSS as `theme.css` beside `index.html` and link it with `<link rel="stylesheet" href="theme.css">`:

```css
/* Minimal Swiss theme v2.0 — Design 03: strict grid, hanging section titles, flush-left ragged type, heavy top rules.
   Tokens first, then base, then components (ms-*). Do not edit tokens per project. */
:root{
  color-scheme:light dark;
  /* color */
  --color-bg:#FFFFFF; --color-surface:#FFFFFF; --color-surface-sunken:#F4F4F4;
  --color-text:#000000; --color-text-muted:#525252; --color-text-faint:#737373;
  --color-border:#D4D4D4; --color-border-strong:#000000;
  --color-accent:#C8102E; --color-accent-hover:#9E0B22; --color-accent-soft:#FBEAEC;
  --color-success:#166534; --color-warning:#854D0E; --color-error:#C8102E;
  --color-focus:#C8102E;
  --data-1:#C8102E; --data-2:#000000; --data-3:#005A9C; --data-4:#B45309; --data-5:#525252;
  /* type */
  --font-sans:"Helvetica Neue",Helvetica,Arial,system-ui,sans-serif;
  --font-mono:ui-monospace,"SFMono-Regular",Menlo,Consolas,"Liberation Mono",monospace;
  --text-xs:.75rem; --text-sm:.8125rem; --text-base:1rem; --text-md:1.125rem;
  --text-h3:1.125rem; --text-h2:1.25rem; --text-h1:clamp(2rem,1.5rem + 2.2vw,2.75rem);
  /* space (4px base) */
  --space-1:.25rem; --space-2:.5rem; --space-3:.75rem; --space-4:1rem; --space-6:1.5rem;
  --space-8:2rem; --space-12:3rem; --space-16:4rem; --space-24:6rem;
  /* layout */
  --width-prose:42rem; --width-wide:64rem; --width-page:72rem; --width-sidebar:15rem; --radius:0px;
  --duration:120ms;
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --color-bg:#0D0D0D; --color-surface:#161616; --color-surface-sunken:#1C1C1C;
    --color-text:#FFFFFF; --color-text-muted:#A3A3A3; --color-text-faint:#737373;
    --color-border:#2E2E2E; --color-border-strong:#FFFFFF;
    --color-accent:#FF4D6A; --color-accent-hover:#FF7A90; --color-accent-soft:#2B1217;
    --color-success:#4ADE80; --color-warning:#FBBF24; --color-error:#FF4D6A; --color-focus:#FF4D6A;
    --data-1:#FF4D6A; --data-2:#FFFFFF; --data-3:#60A5FA; --data-4:#FBBF24; --data-5:#A3A3A3;
  }
}
:root[data-theme="dark"]{
  --color-bg:#0D0D0D; --color-surface:#161616; --color-surface-sunken:#1C1C1C;
  --color-text:#FFFFFF; --color-text-muted:#A3A3A3; --color-text-faint:#737373;
  --color-border:#2E2E2E; --color-border-strong:#FFFFFF;
  --color-accent:#FF4D6A; --color-accent-hover:#FF7A90; --color-accent-soft:#2B1217;
  --color-success:#4ADE80; --color-warning:#FBBF24; --color-error:#FF4D6A; --color-focus:#FF4D6A;
  --data-1:#FF4D6A; --data-2:#FFFFFF; --data-3:#60A5FA; --data-4:#FBBF24; --data-5:#A3A3A3;
}

/* base */
*,*::before,*::after{box-sizing:border-box}
html{-webkit-text-size-adjust:100%;scroll-padding-top:4.5rem}
body{margin:0;background:var(--color-bg);color:var(--color-text);font:400 var(--text-base)/1.6 var(--font-sans);
  -webkit-font-smoothing:antialiased;text-rendering:optimizeLegibility;text-align:left}
h1,h2,h3{font-weight:700;color:var(--color-text);margin:0;text-align:left}
h1{font-size:var(--text-h1);line-height:1.1;letter-spacing:-.025em}
h2{font-size:var(--text-h2);line-height:1.25;letter-spacing:-.01em}
h3{font-size:var(--text-h3);line-height:1.35}
p,ul,ol{margin:0 0 var(--space-4)}
a{color:var(--color-accent);text-underline-offset:.2em;text-decoration-thickness:1px;transition:color var(--duration) ease-out}
a:hover{color:var(--color-accent-hover);text-decoration-thickness:2px}
:focus-visible{outline:2px solid var(--color-focus);outline-offset:2px}
::selection{background:var(--color-accent-soft)}
code,kbd,pre{font-family:var(--font-mono);font-size:.875em}
sub,sup{line-height:0}
.ms-num{font-variant-numeric:tabular-nums}
.ms-mono{font-family:var(--font-mono);font-size:var(--text-sm)}
.ms-skip{position:absolute;left:-999px}
.ms-skip:focus{left:var(--space-4);top:var(--space-4);background:var(--color-surface);color:var(--color-text);
  border:2px solid var(--color-border-strong);padding:var(--space-2) var(--space-3);z-index:20}

/* layout */
.ms-container{width:100%;max-width:var(--width-page);margin-inline:auto;padding-inline:var(--space-4)}
.ms-page{display:block}
.ms-main{min-width:0}
.ms-section{padding-block:var(--space-8) var(--space-12);border-top:2px solid var(--color-border-strong)}
.ms-section>*{max-width:var(--width-prose)}
.ms-section>.ms-wide{max-width:none}
.ms-section>h2{margin-bottom:var(--space-6)}
.ms-section h3{margin:var(--space-6) 0 var(--space-3)}
@media(min-width:640px){.ms-container{padding-inline:var(--space-6)}}
@media(min-width:960px){
  .ms-section{padding-block:var(--space-12) var(--space-16);display:grid;
    grid-template-columns:var(--width-sidebar) minmax(0,1fr);column-gap:var(--space-12);align-items:start}
  .ms-section>h2{grid-column:1;margin-bottom:0}
  .ms-section>:not(h2){grid-column:2;max-width:var(--width-prose)}
  .ms-section>.ms-wide{max-width:none}
}

/* navigation */
.ms-nav{position:sticky;top:0;z-index:10;background:var(--color-bg);border-bottom:2px solid var(--color-border-strong)}
.ms-nav .ms-container{display:flex;align-items:center;gap:var(--space-6);min-height:3.25rem}
.ms-nav-id{font:700 var(--text-sm)/1 var(--font-sans);color:var(--color-text);text-decoration:none;white-space:nowrap}
.ms-nav-links{display:flex;gap:var(--space-6);margin-left:auto;overflow-x:auto;scrollbar-width:none;
  list-style:none;padding:0;margin-bottom:0}
.ms-nav-links::-webkit-scrollbar{display:none}
.ms-nav-links a{font-size:var(--text-sm);color:var(--color-text-muted);text-decoration:none;white-space:nowrap;
  padding-block:var(--space-4);border-bottom:2px solid transparent;transition:color var(--duration) ease-out}
.ms-nav-links a:hover{color:var(--color-text)}
.ms-nav-links a[aria-current="page"]{color:var(--color-text);font-weight:700;border-bottom-color:var(--color-accent)}
@media(max-width:639px){.ms-nav .ms-container{flex-wrap:wrap;gap:0 var(--space-4)}
  .ms-nav-id{padding-top:var(--space-3);width:100%}.ms-nav-links{margin-left:0;width:100%;gap:var(--space-4)}
  .ms-nav-links a{padding-block:var(--space-3)}}

/* project header */
.ms-header{padding-block:var(--space-12) var(--space-8)}
.ms-header .ms-kind{font:400 var(--text-sm)/1.4 var(--font-mono);color:var(--color-accent);margin:0 0 var(--space-3)}
.ms-header h1{max-width:var(--width-wide);margin-bottom:var(--space-4)}
.ms-lede{font-size:var(--text-md);line-height:1.55;color:var(--color-text-muted);max-width:var(--width-prose);margin-bottom:var(--space-6)}
.ms-links{display:flex;flex-wrap:wrap;gap:var(--space-2) var(--space-6);list-style:none;padding:0;margin:var(--space-6) 0 0;font-size:var(--text-sm)}
.ms-links a{font-weight:700}

/* metadata row */
.ms-meta{display:grid;grid-template-columns:repeat(auto-fit,minmax(9rem,1fr));gap:var(--space-4) var(--space-6);
  margin:var(--space-6) 0 0;padding:var(--space-4) 0;border-top:2px solid var(--color-border-strong);border-bottom:1px solid var(--color-border)}
.ms-meta dt{font:400 var(--text-xs)/1.4 var(--font-mono);color:var(--color-text-muted)}
.ms-meta dd{margin:var(--space-1) 0 0;font-size:var(--text-sm);color:var(--color-text);font-weight:500}

/* tags */
.ms-tags{display:flex;flex-wrap:wrap;gap:var(--space-2);list-style:none;padding:0;margin:var(--space-4) 0 0}
.ms-tag{font:400 var(--text-xs)/1 var(--font-mono);color:var(--color-text);padding:.3rem .5rem;
  border:1px solid var(--color-border-strong);border-radius:var(--radius);background:transparent}

/* table of contents (inline index in header) */
.ms-toc{margin-top:var(--space-8);padding-top:var(--space-4);border-top:1px solid var(--color-border)}
.ms-toc-title{font:700 var(--text-xs)/1.4 var(--font-mono);color:var(--color-text-muted);margin:0 0 var(--space-3)}
.ms-toc ol{list-style:none;padding:0;margin:0;display:grid;grid-template-columns:repeat(auto-fit,minmax(12rem,1fr));gap:var(--space-1) var(--space-6)}
.ms-toc a{display:inline-block;padding:var(--space-1) 0;font-size:var(--text-sm);color:var(--color-text);text-decoration:none}
.ms-toc a:hover{color:var(--color-accent);text-decoration:underline}

/* code */
pre.ms-code{margin:var(--space-6) 0;padding:var(--space-4);background:var(--color-surface-sunken);
  border-top:2px solid var(--color-border-strong);border-bottom:1px solid var(--color-border);
  border-radius:var(--radius);overflow-x:auto;line-height:1.55;tab-size:2}
:not(pre)>code{background:var(--color-surface-sunken);padding:.1em .35em}
.ms-code-title{font:400 var(--text-xs)/1 var(--font-mono);color:var(--color-text-muted);margin:var(--space-6) 0 calc(var(--space-6)*-1 + var(--space-2))}

/* tables */
.ms-table-wrap{overflow-x:auto;margin:var(--space-6) 0;-webkit-overflow-scrolling:touch}
.ms-table{width:100%;border-collapse:collapse;font-size:var(--text-sm);font-variant-numeric:tabular-nums}
.ms-table caption{text-align:left;color:var(--color-text-muted);caption-side:bottom;padding-top:var(--space-2)}
.ms-table th,.ms-table td{padding:var(--space-2) var(--space-4) var(--space-2) 0;text-align:left;vertical-align:top;
  border-bottom:1px solid var(--color-border)}
.ms-table thead th{font-weight:700;border-top:2px solid var(--color-border-strong);border-bottom:2px solid var(--color-border-strong);white-space:nowrap}
.ms-table td.num,.ms-table th.num{text-align:right;font-family:var(--font-mono)}

/* figures and charts */
.ms-figure{margin:var(--space-8) 0}
.ms-figure-body{background:var(--color-surface);border-top:2px solid var(--color-border-strong);border-bottom:1px solid var(--color-border);padding:var(--space-4) 0}
.ms-figure img,.ms-figure svg,.ms-figure canvas{display:block;max-width:100%;height:auto}
.ms-figure figcaption{margin-top:var(--space-3);font-size:var(--text-sm);line-height:1.5;color:var(--color-text-muted);max-width:var(--width-prose)}
.ms-figure figcaption b{color:var(--color-text);font-weight:700}
.ms-placeholder{display:flex;align-items:center;justify-content:center;min-height:14rem;text-align:center;
  border:1px dashed var(--color-border-strong);color:var(--color-text-muted);font:400 var(--text-sm)/1.5 var(--font-mono);padding:var(--space-6)}

/* callout (key finding / note / caution) */
.ms-callout{margin:var(--space-6) 0;padding:var(--space-3) var(--space-4);border-left:4px solid var(--color-accent);background:var(--color-accent-soft)}
.ms-callout>:last-child{margin-bottom:0}
.ms-callout-title{font-weight:700;margin:0 0 var(--space-1)}
.ms-callout.is-caution{border-left-color:var(--color-warning);background:var(--color-surface-sunken)}
.ms-callout.is-note{border-left-color:var(--color-border-strong);background:var(--color-surface-sunken)}

/* references */
.ms-refs{list-style:none;padding:0;font-size:var(--text-sm);line-height:1.55;counter-reset:ref}
.ms-refs li{counter-increment:ref;padding-left:2.25rem;position:relative;margin-bottom:var(--space-3)}
.ms-refs li::before{content:"["counter(ref)"]";position:absolute;left:0;font-family:var(--font-mono);color:var(--color-text-muted)}
.ms-cite{font-size:.85em;vertical-align:baseline}
.ms-unverified{color:var(--color-warning);font-family:var(--font-mono);font-size:var(--text-xs)}

/* footer */
.ms-footer{border-top:2px solid var(--color-border-strong);margin-top:var(--space-16);padding-block:var(--space-8);
  font-size:var(--text-sm);color:var(--color-text-muted)}
.ms-footer .ms-container{display:flex;flex-wrap:wrap;gap:var(--space-2) var(--space-8);justify-content:space-between}
.ms-footer p{margin:0}

@media(prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important;scroll-behavior:auto!important}}
@media print{.ms-nav{display:none}body{background:#fff;color:#000}.ms-section{break-inside:avoid-page}}
```

---

## 7. HTML Markup Skeleton

Match these exact `ms-*` patterns in `index.html`:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Project Name: short subtitle</title>
<meta name="description" content="One-sentence summary.">
<link rel="stylesheet" href="theme.css">
</head>
<body>
<a class="ms-skip" href="#main">Skip to content</a>

<nav class="ms-nav" aria-label="Site">
  <div class="ms-container">
    <a class="ms-nav-id" href="#top">ProjectName</a>
    <ul class="ms-nav-links">
      <li><a href="#top" aria-current="page">Overview</a></li>
      <li><a href="#methodology">Methodology</a></li>
      <li><a href="#results">Results</a></li>
      <li><a href="https://github.com/user/repo">Repository</a></li>
    </ul>
  </div>
</nav>

<div class="ms-container ms-page" id="top">
  <main class="ms-main" id="main">
    <header class="ms-header">
      <p class="ms-kind">project type · domain</p>
      <h1>Project title</h1>
      <p class="ms-lede">One or two sentences explaining what this is and why it matters.</p>
      <dl class="ms-meta">
        <div><dt>author</dt><dd>Shrayansh Tiwari</dd></div>
        <div><dt>status</dt><dd>Status</dd></div>
        <div><dt>language</dt><dd>Python</dd></div>
      </dl>
      <ul class="ms-tags" aria-label="Technologies">
        <li class="ms-tag">tag-1</li><li class="ms-tag">tag-2</li>
      </ul>
      <ul class="ms-links">
        <li><a href="https://github.com/user/repo">GitHub repository</a></li>
      </ul>
      <nav class="ms-toc" aria-label="Contents">
        <p class="ms-toc-title">contents</p>
        <ol>
          <li><a href="#overview">1. Overview</a></li>
          <li><a href="#methodology">2. Methodology</a></li>
          <li><a href="#results">3. Results</a></li>
          <li><a href="#limitations">4. Limitations</a></li>
        </ol>
      </nav>
    </header>

    <section class="ms-section" id="overview">
      <h2>1 Overview</h2>
      <p>Plain, active-voice prose.</p>
    </section>

    <section class="ms-section" id="methodology">
      <h2>2 Methodology</h2>
      <p>Method details with citation<sup class="ms-cite"><a href="#ref-1">[1]</a></sup>.</p>
      <p class="ms-code-title">example.py</p>
      <pre class="ms-code"><code># code here</code></pre>
    </section>

    <section class="ms-section" id="results">
      <h2>3 Results</h2>
      <figure class="ms-figure ms-wide">
        <div class="ms-figure-body"><div class="ms-placeholder" role="img" aria-label="Placeholder">placeholder: replace with real output</div></div>
        <figcaption><b>Figure 1.</b> Description, parameters, and sample size.</figcaption>
      </figure>
      <div class="ms-table-wrap">
        <table class="ms-table">
          <caption>Table 1. Summary with units.</caption>
          <thead><tr><th>Metric</th><th class="num">Value</th></tr></thead>
          <tbody><tr><td>Example</td><td class="num">0.61</td></tr></tbody>
        </table>
      </div>
    </section>

    <section class="ms-section" id="limitations">
      <h2>4 Limitations</h2>
      <div class="ms-callout is-caution">
        <p class="ms-callout-title">Limitations</p>
        <p>Honest statement of scope and validation status.</p>
      </div>
    </section>

    <section class="ms-section" id="references">
      <h2>5 References</h2>
      <ol class="ms-refs">
        <li id="ref-1">Author (Year). Title. <i>Journal</i>. <span class="ms-unverified">unverified</span></li>
      </ol>
    </section>
  </main>
</div>

<footer class="ms-footer">
  <div class="ms-container">
    <p>Shrayansh Tiwari · IISER Thiruvananthapuram</p>
    <p><a href="https://github.com/user/repo">Source on GitHub</a></p>
  </div>
</footer>
</body>
</html>
```

---

## 8. AI Execution Checklist

Follow in order:
1. Inspect the target repository (`README`, code, data, notebooks, figures, licence, commit history) to understand its real purpose.
2. Identify the content type: research, analytical, or computational.
3. Write `theme.css` verbatim from Section 6 and build `index.html` using Section 7's `ms-*` patterns.
4. Select only sections with real content; never fabricate findings, metrics, citations, dates, or collaborators. Mark unknowns as `placeholder:` or omit them.
5. Link the published GitHub Pages site (`https://<owner>.github.io/<repo>/`):
   - Add a clear link to the live project page in the repository's `README.md`.
   - Set the GitHub repository's **About → Website / Homepage** URL (and/or repo description) to the live Pages link (e.g., via `gh repo edit --homepage "<pages-url>"` if `gh` CLI is available, or remind the user to add it in the GitHub repo's About settings).
6. Verify before finishing: one `h1`; no empty sections; every figure has a caption and `alt`/`aria-label`; all links resolve; AA contrast and focus intact; no horizontal page scroll at `360px` width; limitations stated honestly; nothing decorative remains.
