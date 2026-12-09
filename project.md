# FAB HAUS — Homepage

## Overview
Single-page, full-screen hero homepage for **FAB HAUS**, an architecture and prefabrication firm (Architecture, Interiors, Pre-Fab / LGSF, Modular).
The page is a full-bleed auto-rotating project slider with a fixed top bar (3-zone navigation, dark/light mode toggle, and a gold looped marquee ribbon).

- **Status:** Homepage hero complete. Inner pages not built yet.
- **Entry file:** `index.html` (single file, no build step)

## Tech Stack
- Plain HTML + vanilla JavaScript (no framework)
- Tailwind CSS via CDN: `https://cdn.tailwindcss.com/3.4.17` (pinned version)
- Google Fonts: Josefin Sans (weights 300, 400, 600, 700)
- Custom CSS inside `<style>` for theme variables, SVG grain texture, slider transitions, hover underline, and marquee

## File Structure
```
/
├── assets/
│   └── logo.png   # brand logo asset (also used as favicon)
├── index.html     # entire page: markup, styles, scripts
└── PROJECT.md     # this file
```

## Design System

**Theme Support (Dark & Light Mode)**
- **Dark Mode (default, `:root`)**: Pure black (`#000000`) surfaces with subtle SVG noise (`--texture-overlay`), pure white (`#FFFFFF`) text, neutral grey (`#7F7F7F`) borders/subtitles, and brand burgundy (`#94313B`) accents & CTAs.
- **Light Mode (`[data-theme="light"]`)**: Crisp white (`#FFFFFF`) surfaces, pure black (`#000000`) text, neutral grey (`#7F7F7F`) muted labels/borders, and brand burgundy (`#94313B`) accents & CTAs.
- **Brand Ribbon**: Both modes use a `#94313B` burgundy gradient (`--bg-ribbon`) with crisp white (`#FFFFFF`) uppercase text and alternating white/black diamond separators.

**Colors** (defined in `tailwind.config` & CSS variables):
| Token         | Hex       | Use                                        |
|---------------|-----------|--------------------------------------------|
| `ivory`       | `#FFFFFF` | Pure white (primary text in dark, bg in light) |
| `charcoal`    | `#000000` | Pure black (primary bg in dark, text in light) |
| `crimson`     | `#94313B` | Brand burgundy (CTAs, underlines, ribbon, progress) |
| `muted`       | `#7F7F7F` | Brand neutral grey (dividers, secondary labels) |

**Typography**
- Primary & Display font: `Josefin Sans` (Regular 400, Bold 700, Light 300, SemiBold 600)
- Nav, labels, body: uppercase with wide letter-spacing (`tracking-[0.18em]`)

## Page Structure (top to bottom)

### 1. Fixed top bar — `#top-bar`
A fixed wrapper (`z-50`) holding two stacked parts:
1. **Header / nav** (`<header>`, 72px height, 3-zone grid `grid-cols-[auto_1fr_auto]`):
   - **Left**: Brand wordmark "FAB HAUS" + gold "Design Studio" subtitle.
   - **Center**: Desktop navigation (`Home`, `Projects`, `Architecture`, `Interior`, `Modular`, `Pre-Fab`, `About Us`) with `.nav-link` 2px red (`#D11F30`) hover underline.
   - **Right**: Dedicated `Contact Us` CTA button, Dark/Light mode toggle button (`#theme-toggle`), and mobile menu hamburger (`#mobile-toggle`).
2. **Gold looped text band** directly under the header (`h-16 md:h-[72px]`, `text-base md:text-lg`).

- **Mobile:** burger button `#mobile-toggle` opens full-screen overlay `#mobile-menu` with the same links.

### 2. Looped text band (marquee)
- Prominent gold ribbon (`h-16 md:h-[72px]`) under the nav, 16px–18px uppercase tracked text, crimson and dark diamond separators.
- CSS-only infinite loop: `.marquee-track` holds two identical `.marquee-group` blocks and animates `translateX(0 → -50%)` over **40s**, linear, infinite.
- Both groups must stay identical for a seamless loop. The second group is `aria-hidden`.

### 3. Hero slider — `<main>`
Four full-bleed slides (`.slide`), one `.active` at a time, the rest `.inactive` (`0.5s` crossfade + subtle scale transition).

| # | Title                     | Category                | Location                     | Year |
|---|---------------------------|-------------------------|------------------------------|------|
| 1 | The Monolith Pavilion     | Architecture & Interiors| Engadin Valley, Switzerland  | 2024 |
| 2 | Atelier Noire Residence   | Architecture & Interiors| Milan, Italy                 | 2023 |
| 3 | Komorebi Forest Sanctuary | Modular Solutions       | Kyoto Prefecture, Japan      | 2024 |
| 4 | Aeroform Kinetic Pavilion | Pre-Fab & LGSF          | Basel, Switzerland           | 2023 |

Slide metadata lives in `data-*` attributes (`data-title`, `data-category`, `data-location`, `data-year`, `data-excerpt`) and is read by JS to update the overlay text.

**Overlays on the hero:**
- Upper-left: category, year, project title (`#project-title`), excerpt (`#project-excerpt`), location (`#location-text`), and "Know More →" CTA with red hover underline.
- Bottom-center: "View Projects →" CTA link (`#projects`) with red hover underline.
- Bottom-center (below): clickable progress dots (`#loading-dots`, built in JS) with a red circular timer ring on the active dot.
- Bottom-right: counter (`#current-slide` / 04) and prev/next buttons (`#prev-btn`, `#next-btn`).
- Bottom edge: thin red progress line (`#progress-indicator`).

## JavaScript Behavior
All logic is in one IIFE at the bottom of `index.html`.

- **Autoplay:** `const SLIDE_DURATION = 3000;` (3 seconds per slide, applies to all slides). A `requestAnimationFrame` loop tracks elapsed time and calls `nextSlide()` at the limit without terminating the loop.
- **Looping:** `nextIndex = (currentIndex + 1) % totalSlides`, so slide 4 returns to slide 1.
- **`updateSlide(index)`:** swaps `active`/`inactive` classes (`0.5s` transition), fades and updates overlay text (`200ms`), updates counter, progress line and dots, resets the timer once the `500ms` transition completes.
- **Theme Toggle:** `#theme-toggle` toggles `data-theme="light"` on `<html>`, swaps sun/moon icons, and persists the choice in `localStorage` (`fabhaus-theme`).
- **Manual controls:** prev/next buttons, dots, keyboard arrows (left/right), touch swipe (50px threshold).
- **Pause:** while hovering `<main>`, and while the browser tab is hidden.
- **Mobile menu:** toggles `#mobile-menu` and swaps burger/close icons.

## Known Placeholders / To Do
- [ ] Most nav links point to `#` or section anchors (`#projects`, `#architecture`, `#interior`, `#contact`). Wire to real pages or sections.
- [ ] Marquee band text is sample copy. Replace with real announcements or messaging.
- [ ] Hero images are remote placeholder URLs (`lh3.googleusercontent.com`). Replace with real project photos, hosted locally or on the final host.
- [ ] For production, replace the Tailwind CDN with a compiled build.
