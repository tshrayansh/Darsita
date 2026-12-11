# Swiss Scientific theme (Design 03)

Shared website theme for scientific, analytical, and computational GitHub repositories.  
Strict-grid, typography-led light theme: flush-left ragged text, hanging left-column section titles, hairline and heavy rules, system fonts, and colour-blind-safe data palettes.

- **Live showcase & copy-paste kit:** https://tshrayansh.github.io/Design-Ideation/
- **Worked example (FearFlow):** https://tshrayansh.github.io/Design-Ideation/example.html

---

## Files

| File | Purpose |
|---|---|
| `DESIGN_SYSTEM.md` | Complete design contract. Give this file to an AI alongside any repository. |
| `theme.css` | All tokens and components (`.head`, `.meta`, `.n`, `.fig`, `.fb`, `.illus`, `.callout`, `.refs`, `.nav`). Copy unchanged into each repo site. |
| `tokens.json` | Interface tokens, accents, data palettes, typography, spacing, and layout in JSON. |
| `index.html` | Live showcase of the design system, palettes, typography, and copy-paste instructions. |
| `example.html` | Full dummy repository page (FearFlow) demonstrating an end-to-end project site. |

---

## How to use this repo for your own project

### Option 1: With an AI coding assistant
1. Copy `DESIGN_SYSTEM.md` and `theme.css` into your repository (e.g., inside `docs/`).
2. Prompt your AI:
   > `Read DESIGN_SYSTEM.md completely. Inspect this repository (README, code, data, figures, licence) and build its static website in docs/ using theme.css unchanged. Use only real repository content and label any placeholders explicitly.`
3. Review the generated `docs/index.html`, then enable GitHub Pages in **Settings → Pages** (**Deploy from a branch** → `main` → `/docs`).

### Option 2: Manual copy-paste
1. Copy `theme.css` into your repository's `docs/` folder (or root).
2. Copy `example.html` as `docs/index.html` and replace the header, metadata, sections, figures, tables, and references with your project's real content.
3. Keep `<link rel="stylesheet" href="theme.css">` in `<head>`. No build step, CSS framework, or JavaScript is required.
4. Enable GitHub Pages in **Settings → Pages** and add the live Pages URL to your repo's `README.md` and **About → Website** field.

---

## Colour & palettes

The interface is **light-theme only** (`#FFFFFF` background, `#000000` text and heavy rules, `#555555` muted labels, `#CFCFCF` hairlines, `#F5F5F5` code tint). Colour is reserved for a single small UI accent and meaningful data.

### Configurable UI accents (pick one per site)
Used only for links, section numbers (`.n`), focus rings, and active navigation—never for backgrounds, buttons, headings, or red accents:

| Accent | Hex | Contrast on `#FFFFFF` |
|---|---|---|
| **Indigo** (default) | `#332288` | 12.17:1 |
| **Petrol** | `#0B5563` | 8.42:1 |
| **Forest** | `#1F5A3C` | 8.12:1 |
| **Umber** | `#7A4B1E` | 7.36:1 |

### Colour-blind-safe data palettes (choose one per site)
Applied in order (`--s1`, `--s2`, `--s3`), always paired with line style, marker shape, or direct labels:

- **Tol muted (default):** `#332288` `#CC6677` `#117733` `#88CCEE` `#DDCC77` `#AA4499` `#44AA99` `#882255` `#999933`
- **Tol bright:** `#4477AA` `#EE6677` `#228833` `#CCBB44` `#66CCEE` `#AA3377` `#BBBBBB`
- **Okabe–Ito:** `#0072B2` `#D55E00` `#009E73` `#E69F00` `#56B4E9` `#CC79A7` `#F0E442`
- **Viridis (sequential heatmaps):** `#440154` `#3B528B` `#21908C` `#5DC863` `#FDE725`

---

## Typography & fonts

- **Sans-serif (`--font-sans`):** `"Helvetica Neue", Helvetica, Arial, "Liberation Sans", "Noto Sans", system-ui, sans-serif`
  - Uses system-native grotesque fonts with **zero external font downloads** so sites load instantly and work offline.
  - Includes `"Liberation Sans"` and `"Noto Sans"` before `sans-serif` so Ubuntu/Linux systems render cleanly instead of falling back to Nimbus Sans.
  - Sets `font-variant-ligatures: none` on `body` so `fi`/`fl` ligatures do not merge the dot of lowercase `i` into `f` on Linux or macOS.
- **Monospace (`--font-mono`):** `"IBM Plex Mono", ui-monospace, Menlo, monospace` for code blocks, inline code, and `.num` tabular table columns.
- **Hierarchy:** Flush-left, ragged-right type; `h1` at `2.1rem` (`1.75rem` mobile), body at `1rem`, and hanging `h2` section titles at `0.95rem` bold in the left grid column.
