# RetailOS: Retail ERP & Accounting SRS

An interactive, single-file **Software Requirements Specification (SRS)** for a complete Retail ERP & Accounting Management System. It presents the product vision, module map, functional requirements, business rules, architecture, integrations, delivery roadmap, acceptance criteria and scope sign-off in a polished, scroll-driven web page with **Night and Day themes**.

---

## Table of Contents

- [Features](#features)
- [Preview](#preview)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Document Contents](#document-contents)
- [Theme System](#theme-system)
- [Typography](#typography)
- [Visual Effects](#visual-effects)
- [Customization](#customization)
- [Accessibility](#accessibility)
- [Printing & PDF Export](#printing--pdf-export)
- [Browser Support](#browser-support)
- [Performance Notes](#performance-notes)
- [Known Limitations](#known-limitations)
- [License](#license)

---

## Features

- **Single HTML file.** No build step, no frameworks, no dependencies beyond Google Fonts.
- **Night / Day mode** with a circular view-transition wipe from the toggle button. The choice is saved in `localStorage` and follows the OS preference on first visit.
- **16 structured sections** covering the full scope, from vision to sign-off.
- **Sticky sidebar navigation** with active-section highlighting, and a mobile menu below 900px.
- **Live dashboard preview** with animated charts, KPI cards and floating status chips.
- **Interactive sign-off.** The approval button unlocks only when every scope statement is confirmed.
- **Reduced-motion and print support** built in.
- **Bilingual-ready typography** with Bengali (বাংলা) font support.

---

## Preview

| Mode | Look & feel |
|---|---|
| 🌙 **Night** | Deep navy background, aurora glow, lime / cyan / violet accents |
| ☀️ **Day** | Soft off-white background, fresh lime / teal / violet accents, lighter glass surfaces |

---

## Quick Start

1. Download or copy the file and save it as `index.html`.
2. Open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. Click the theme toggle in the top-right corner to switch between Night and Day.

No installation or server is required. For a local preview with live reload, you can optionally use:

```bash
# Python
python -m http.server 8000

# or Node.js
npx serve .
```

Then visit `http://localhost:8000`.

---

## Project Structure

```
retailos-srs/
├── index.html    # The entire application (HTML + CSS + JS)
└── README.md     # This file
```

Inside `index.html`, the file is organized as follows:

| Part | Purpose |
|---|---|
| `<head>` | Meta tags, Google Fonts, and a small inline script that applies the saved theme before first paint (prevents a white flash) |
| `<style>` | Design tokens (`[data-theme="night"]` and `[data-theme="day"]`), components, responsive rules, reduced-motion and print styles |
| `<body>` | Ambient background, top bar, sidebar, hero, and 16 content sections |
| `<script>` | Theme switching, scroll effects, reveal animations, count-up numbers, cursor and tilt effects, mobile menu, sign-off logic |

---

## Document Contents

| # | Section | Summary |
|---|---|---|
| 01 | Product vision | Objectives and target audience |
| 02 | Approved configuration | Business sizes, organization models, accounting levels, channels, localization, deployment |
| 03 | Product map | 33 connected module groups |
| 04 | Functional requirements | Detailed requirements per module (dashboard, catalog, procurement, GRN, POS, sales, accounting, payroll, and more) |
| 05 | Connected workflows | Procurement-to-settlement and sale-to-reporting flows, plus credit, returns, daily closing and branch transfers |
| 06 | Business rules | 12 non-negotiable controls (BR-001 to BR-012) |
| 07 | User experience | Responsive, bilingual, POS-first and operational clarity goals |
| 08 | Quality requirements | Performance, security, reliability, backup and availability targets |
| 09 | Deployment models | Standalone vs. SaaS, plus Starter / Professional / Enterprise tiers |
| 10 | Technical architecture | Recommended stack and core design entities |
| 11 | Integrations | Payments, banking, messaging, sales channels, couriers and hardware |
| 12 | Delivery roadmap | 8 proposed delivery phases |
| 13 | Acceptance criteria | Functional, accounting, security and user acceptance tests |
| 14 | Deliverables | 14 project deliverables |
| 15 | Scope boundaries | Items requiring separate agreement, plus assumptions |
| 16 | Sign-off | Interactive approval checklist and signature blocks |

### Recommended Stack (as documented)

- **Frontend:** Next.js, TypeScript, Tailwind CSS, Zustand
- **Backend:** Django, Django REST Framework
- **Database:** PostgreSQL
- **Background processing:** Redis, Celery, file storage

---

## Theme System

Theming is driven entirely by CSS custom properties on the `data-theme` attribute of `<html>`.

```html
<html lang="en" data-theme="night">   <!-- or "day" -->
```

**How it works**

1. An inline script reads `localStorage['retailos-theme']` and sets `data-theme` before the page renders.
2. Clicking the toggle calls `document.startViewTransition()`. The new theme expands as a circle from the button's position.
3. Browsers without the View Transitions API receive a smooth color fade instead.
4. The chosen theme is stored in `localStorage` and is reapplied on the next visit.

**Core tokens**

| Token | Night | Day | Purpose |
|---|---|---|---|
| `--bg` | `#05070d` | `#f4f6fb` | Page background |
| `--ink` | `#f1f5f9` | `#0b1220` | Primary text |
| `--accent` | `#a3e635` | `#84cc16` | Buttons and highlights |
| `--g1` / `--g2` / `--g3` | Lime / Cyan / Violet | Deep lime / Teal / Violet | Gradient stops |
| `--surface` | Translucent navy | Translucent white | Glass panels |
| `--border` | `rgba(255,255,255,.08)` | `rgba(15,23,42,.08)` | Dividers and outlines |

---

## Typography

| Role | Font | Used for |
|---|---|---|
| Display | **Space Grotesk** | Headings, brand name, KPI values |
| Body | **Inter** | Paragraphs, lists, tables |
| Mono | **JetBrains Mono** | Tags, IDs (BR-001), eyebrows, labels |
| Bengali | **Noto Sans Bengali** | বাংলা text, used as the fallback for Bengali glyphs |

All fonts load from Google Fonts with `display=swap`, so text remains visible while fonts download.

---

## Visual Effects

| Effect | Where | Behavior |
|---|---|---|
| Aurora background | Entire page | Three slowly drifting blurred color blobs |
| Film grain | Entire page | Subtle SVG noise overlay (lower opacity in Day mode) |
| Cursor glow | Desktop only | Soft light follows the pointer with easing |
| Spotlight borders | Cards, modules, stats, steps | Gradient border and glow tracking the cursor |
| 3D tilt | Cards and dashboard preview | Perspective rotation based on pointer position |
| Magnetic buttons | CTA buttons | Buttons drift slightly toward the cursor |
| Light sweep | Buttons | Diagonal shine on hover |
| Line reveal | Hero headline | Each line slides up in sequence |
| Shimmer text | `.gradient-text` | Animated gradient across highlighted words |
| Count-up | Hero metrics | Numbers animate from zero on load |
| Staggered reveal | Grids and timeline | Elements fade and rise as they enter the viewport |
| Animated timeline | Roadmap | Connecting line fills as you scroll |
| Bar animation | Dashboard preview | Bars grow in sequence |
| Floating elements | Orb, status chips | Gentle vertical float |
| Progress bar | Top of page | Reflects scroll position |
| Back-to-top ring | Bottom-right | Circular progress ring shows how far you have read |
| Toast notification | Sign-off | Confirmation message after approval |

All motion respects `prefers-reduced-motion: reduce`.

---

## Customization

### Change the default theme

```html
<html lang="en" data-theme="day">
```

### Change the brand colors

Edit the gradient tokens in both theme blocks:

```css
[data-theme="night"] {
  --accent: #a3e635;
  --g1: #a3e635;   /* primary */
  --g2: #22d3ee;   /* secondary */
  --g3: #a78bfa;   /* tertiary */
}
```

### Change fonts

Update the Google Fonts `<link>` and the font variables:

```css
:root {
  --font-display: 'Your Display Font', sans-serif;
  --font-body: 'Your Body Font', sans-serif;
  --font-mono: 'Your Mono Font', monospace;
}
```

### Change the product name

Search for `RETAIL` and `RetailOS` in the HTML and replace them throughout the file (brand, hero, PDF footer and sign-off line).

### Add or remove sections

Each section follows this pattern:

```html
<section class="section anchor" id="your-id">
  <div class="reveal">
    <div class="section-kicker">17 / Your section</div>
    <h2>Heading <span class="gradient-text">highlight.</span></h2>
    <p class="lead">Introduction text.</p>
  </div>
  <!-- cards, tables, flows, notes... -->
</section>
```

Then add matching links to the top bar, the sidebar (`.side-nav`) and the mobile menu (`.mobile-nav`).

### Disable heavy effects

For low-powered devices or a cleaner look:

- Remove the `<div class="grain">` element to drop the noise overlay.
- Remove the `<div class="cursor-glow">` element to drop the cursor light.
- Remove the `.preview` block to simplify the hero.

### Add or change approval items

Add a checkbox inside `.approvals`. The sign-off button enables automatically once all items with the class `approve-check` are checked.

```html
<label class="approve">
  <input type="checkbox" class="approve-check">
  <span>Your new confirmation statement.</span>
</label>
```

---

## Accessibility

- Semantic HTML: `header`, `nav`, `main`, `section`, `article`, `table`, `label`.
- Keyboard-accessible controls with visible focus indicators inherited from the browser.
- `aria-label` on icon-only buttons (theme toggle, back-to-top).
- `aria-live` on the toast notification.
- Sufficient color contrast in both themes. Verify custom colors with a contrast checker before publishing.
- Full support for `prefers-reduced-motion`, which disables animations and cursor effects.
- Mouse-only effects (cursor glow, tilt, magnetic buttons) are enhancements only. All content remains usable without them.

---

## Printing & PDF Export

The **Print / Save as PDF** buttons open the browser print dialog. The print stylesheet:

- Forces a clean white background and black text
- Hides navigation, ambient effects, the dashboard preview and the marquee
- Removes shadows and blur for faster rendering
- Shows all reveal content immediately

Recommended settings: **Paper size A4**, **Background graphics on** (optional), **Margins: Default**.

---

## Browser Support

| Browser | Support | Notes |
|---|---|---|
| Chrome / Edge 111+ | Full | Circular theme wipe via View Transitions API |
| Firefox | Full | Theme switches with a color fade |
| Safari 16+ | Full | Theme switches with a color fade; `backdrop-filter` supported |
| Mobile Safari / Chrome | Full | Cursor and tilt effects disabled automatically on touch devices |

Older browsers degrade gracefully. Content stays readable even where advanced CSS features are unavailable.

---

## Performance Notes

- Single HTML file with inline CSS and JS keeps requests minimal.
- Only Google Fonts is loaded externally.
- Animations use `transform` and `opacity` where possible for GPU acceleration.
- Scroll handlers are throttled with `requestAnimationFrame`.
- Intersection Observers handle reveals and active-section tracking, avoiding costly scroll listeners.
- The grain texture is an inline SVG data URI, so no image file is needed.

For best results, avoid stacking many `backdrop-filter` elements on low-end mobile devices. Remove the grain overlay and the aurora blobs if frame rates drop.

---

## Known Limitations

- The page requires an internet connection for Google Fonts. Self-host the fonts for offline use.
- The circular theme transition depends on the View Transitions API. Other browsers use a fade.
- The sign-off section is a visual confirmation only. It does not submit data anywhere. Connect the approve button to your own backend or form service if you need to record approvals.
- Dashboard values in the hero preview are static sample data.
- Content reflects a proposed scope. Dates, estimates and pricing are placeholders until technical discovery is complete.

---

## Contributing

1. Fork or copy the file.
2. Make changes in `index.html`, keeping the design tokens and section pattern consistent.
3. Test in both Night and Day modes, at mobile and desktop widths, and with reduced motion enabled.
4. Test printing before sharing a PDF export.

---

## License

Specify your license here (for example, MIT, or "All rights reserved" for client deliverables).

---

## Credits

- Fonts: [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk), [Inter](https://fonts.google.com/specimen/Inter), [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono), [Noto Sans Bengali](https://fonts.google.com/specimen/Noto+Sans+Bengali). All are licensed under the SIL Open Font License or Apache 2.0.
- Icons: Inline SVG and Unicode symbols. No external icon library is required.

---

**RetailOS SRS · Version 1.0 · Proposed scope subject to technical discovery**
