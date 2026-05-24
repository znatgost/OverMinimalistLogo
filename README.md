# over minimalist logo

> one letter. your brand.

A single-file web app that generates ultra-minimal logo marks — one centered letter, nothing else.

---

## Usage

No build step. No dependencies. No server needed.

```bash
# open directly
open index.html

# or serve locally (recommended — ensures fonts load correctly)
npx serve .
python3 -m http.server
```

> **The file must be named `index.html`** — some browsers and local servers won't resolve other filenames correctly.

---

## Features

| | |
|---|---|
| **Input** | Type brand name → first letter extracted, forced lowercase, centered |
| **Typefaces** | 16 fonts across serif / display / sans (see list below) |
| **Style** | Italic / Bold / Light |
| **Colors** | Letter + background color pickers, 8 one-click presets |
| **Canvas** | 1:1 · 4:3 · 16:9 · 4:5 · 2:3 · A4 |
| **Letter size** | Slider 15–92% of canvas |
| **Auto-fit** | `measureText()` prevents any letter from overflowing its canvas |
| **Brand Kit** | Live previews at 64 / 48 / 32 / 16 px |
| **Export PNG** | Longest side = 2000 px. Exact dimensions shown live before download |
| **Export SVG** | Vector with embedded Google Fonts `@import` |

---

## Fonts (16)

All fonts are free via Google Fonts.

**Serif**
| Name | Google Fonts family |
|---|---|
| Cormorant | Cormorant Garamond |
| Playfair | Playfair Display |
| Bodoni | Bodoni Moda |
| Garamond | EB Garamond |
| DM Serif | DM Serif Display |
| Spectral | Spectral |
| Fraunces | Fraunces |
| Italiana | Italiana |

**Display**
| Name | Google Fonts family |
|---|---|
| Abril | Abril Fatface |
| Cinzel | Cinzel |
| Poiret | Poiret One |
| Bebas | Bebas Neue *(caps-only, auto-uppercased)* |

**Sans**
| Name | Google Fonts family |
|---|---|
| Josefin | Josefin Sans |
| Raleway | Raleway |
| Space | Space Grotesk |
| Tenor | Tenor Sans |

---

## PNG export resolution

Longest side is always **2000 px**. The exact output size is shown in the UI before you download.

| Canvas ratio | PNG output |
|---|---|
| 1:1 | 2000 × 2000 px |
| 16:9 | 2000 × 1125 px |
| 4:5 | 1600 × 2000 px |
| 4:3 | 2000 × 1500 px |
| 2:3 | 1333 × 2000 px |
| A4 | 1414 × 2000 px |

---

## Tech

Single `index.html` (~990 lines). Vanilla JS, CSS custom properties, no frameworks.

- **Centering** — `position: absolute; top: 50%; left: 50%; transform: translate(-50%,-50%)` with `display: block; line-height: 1` eliminates inline baseline gap
- **Overflow fix** — `measureText()` probes actual glyph bounding box at 400 px, scales font down proportionally if it would overflow; `overflow: hidden` as safety net
- **PNG** — Canvas 2D API, same `fitFontSize()` used for preview and export so they always match
- **SVG** — Blob download with embedded Google Fonts `@import`
- **Grain** — SVG `feTurbulence` filter as CSS `background-image`, fixed overlay
- **Fonts** — Syne (UI) + 16 logo fonts from Google Fonts CDN

---

## License

MIT
