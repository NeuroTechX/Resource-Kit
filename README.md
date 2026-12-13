# NeuroTechX Brand & Graphics Resource Kit

Official logos, vector marks, color palettes, typography references, and presentation templates for **[NeuroTechX](https://neurotechx.org)** city chapters, student clubs, and community events.

- **Website:** [https://neurotechx.org](https://neurotechx.org)
- **Chapter & Club Guide:** [https://neurotechx.org/guide](https://neurotechx.org/guide)
- **Starting a Chapter:** [https://neurotechx.org/community/start-a-chapter](https://neurotechx.org/community/start-a-chapter)
- **Starting a Student Club:** [https://neurotechx.org/students/start-a-club](https://neurotechx.org/students/start-a-club)

---

## Directory Guide

| Path | Contents | Best For |
| :--- | :--- | :--- |
| **`svg/`** | Clean, resolution-independent SVG marks & wordmarks (`ntx-mark-dark.svg`, `ntx-mark-light.svg`, `ntx-wordmark-dark.svg`, `ntx-wordmark-light.svg`) | Websites, event pages, GitHub READMEs, posters |
| **`slides/`** | 2026–27 LaTeX Beamer slide theme (`beamerthemeNeuroTechX.sty`) + starter deck (`template.tex`); see [`BRAND.md`](BRAND.md) | Talks, workshops, chapter introductions |
| **`Logo/`** | Adobe Illustrator vectors (`neurotechX_vector.ai` + city chapter `.ai` files for AMS, BCN, BOS, LAX, LDN, MTL, NYC, PAR, SF, TLV, TO), layered `.psd` files, and 1500px transparent PNGs (`ntx_black_1500*`, `ntx_white_1500*`, `ntx_blue_1500*`) | Print banners, stickers, chapter lockups |
| **`NTX-*.png`** | Standalone root PNG marks & wordmarks (`NTX-Logo.png`, `NTX-Black.png`, `NTX-Blue.png`, `NTX-Logo-BlackSquare.png`, `NeuroTechX-Text.png`) | Quick slide/social embeds |
| **`Font/`** | Classic display typefaces (`Aldrich`, `Orbitron`) | Legacy chapter lockups & eyebrows |
| **`Backgrounds/`** | High-resolution network & neuron wallpapers (`1920x1080` / `2560x1600`) | Event banners & stream backdrops |
| **`substack/`** | Newsletter branding for `neurotechx.substack.com`: square logo (`ntx-substack-logo`, 1024×1024), text-only header wordmark (`ntx-substack-wordmark-text`, 1344×256) and mark + text lockup (`ntx-substack-wordmark-lockup.png`), all on `#08090D` | Substack publication logo & header wordmark |

---

## Color Systems (2026)

### 1. Web System (`neurotechx.org` Dark UI)

| Role | Hex | Notes |
| :--- | :--- | :--- |
| Primary Background | `#08090D` | Layered near-black canvas |
| Card / Surface 1 | `#0F1117` | Elevated container surface |
| Surface 2 / Muted | `#161922` | Secondary surface |
| Primary Foreground | `#F3F4F7` | Headings & primary copy |
| Muted Foreground | `#9AA1AD` | Secondary descriptions |
| **Electric Cyan Accent** | **`#22D3EE`** | Primary brand accent (`--neuro-accent`) |
| Strong Cyan | `#06B6D4` | Hover / high-contrast cyan |
| Violet Partner | `#818CF8` | Gradient companion (`--neuro-accent-2`) |

### 2. Editorial & Presentation System (`2026–27` Slide Theme)

Full LaTeX macro reference in [`BRAND.md`](BRAND.md):

| Role | Hex | Token |
| :--- | :--- | :--- |
| Warm Ivory Canvas | `#F7F5F0` | `NTXPaperBase` |
| Warm Stone Canvas | `#EDE9E0` | `NTXSand` |
| Slate Ink / Dark Canvas | `#1D2229` | `NTXInk` / `NTXSlate` |
| Secondary Body (Light) | `#535C67` | `NTXMuted` |
| **Petrol Teal Accent (Light)** | **`#0B6B70`** | `NTXTeal` |
| **Cyan-Teal Accent (Dark)** | **`#4CC3C9`** | `NTXTealOnDark` |
| Hairline Rule | `#CFC8BA` | `NTXRule` |

### 3. Classic Print Swatches (`color palette__with hex codes/`)

`#23B2C6` (NTX Cyan) · `#000000` (Black) · `#2C2C2C` (Charcoal) · `#C4C4C4` (Silver) · `#FFFFFF` (White)

### 4. Substack Newsletter (`neurotechx.substack.com`)

The newsletter uses the Web System: background `#08090D`, accent `#22D3EE`, body font **Inter**. Assets in [`substack/`](substack/) are rendered from `svg/ntx-mark-light.svg` and the text of `svg/ntx-wordmark-light.svg` with `rsvg-convert`; the wordmark needs Inter installed (`brew install --cask font-inter`). Substack wants a square logo of at least 256×256 and a wide wordmark of at least 1344×256.

---

## Typography

- **Web (`neurotechx.org`):** **Inter** (UI, headings, and body) + **Aldrich** (reserved for display wordmarks and small uppercase eyebrow labels).
- **Slides (`slides/beamerthemeNeuroTechX.sty`):** **EB Garamond** (display & slide titles, fallback *Palatino*) + **Public Sans** (eyebrows, body, tables & footers, fallback *TeX Gyre Heros*).

---

## Name & Logo Usage Guidelines

Per the [NeuroTechX Chapter & Student Club Guide](https://neurotechx.org/community/start-a-chapter):

1. **Use the logo as provided** in this kit — do not redraw, stretch, or recolor the mark.
2. **Recognized chapters & student clubs** may use the NeuroTechX name and logo to promote chapter events and student-club activities (e.g., *"NeuroTechX Lisbon"* or *"part of the NeuroTechX student club network"*).
3. **Keep commercial, lab, or personal brands separate** from the chapter or club identity, and speak on behalf of your local chapter/club rather than NeuroTechX as a whole.
4. Questions or custom vector requests: write to [chapters@neurotechx.org](mailto:chapters@neurotechx.org), [studentclubs@neurotechx.org](mailto:studentclubs@neurotechx.org), or [info@neurotechx.org](mailto:info@neurotechx.org).
