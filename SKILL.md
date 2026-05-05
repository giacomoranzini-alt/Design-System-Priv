---
name: guido-design
description: Use this skill to generate well-branded interfaces and assets for Guido, either for production or throwaway prototypes/mocks/etc. Contains essential design guidelines, colors, type, fonts, assets, and UI kit components for prototyping.
user-invocable: true
---

Read the `README.md` file within this skill, and explore the other available files.

If creating visual artifacts (slides, mocks, throwaway prototypes, etc), copy assets out and create static HTML files for the user to view. If working on production code, you can copy assets and read the rules here to become an expert in designing with this brand.

If the user invokes this skill without any other guidance, ask them what they want to build or design, ask some questions, and act as an expert designer who outputs HTML artifacts _or_ production code, depending on the need.

## Quick-reference for Guido

- **Brand promise**: *Io guido — you drive, we handle the rest.*
- **Audience**: fleet managers/CFOs (precision, auditability) AND individual drivers (friction-free). Both matter equally.
- **Vibe**: Swiss, reliable, effortless, techy. Never flashy. Never salesy.
- **Fonts**: Inter everywhere (display + body). JetBrains Mono for identifiers (plates, VINs, codes). **Barlow is retired — do not use.**
- **Primary brand color**: `#36a9e1` (Guido Blue).
- **Primary UI action color**: `#070808` (slate-900) — the "Primary" button is always ink-black.
- **Marketing/contrast accent**: `#ff8a00` (Guido Amber) — use in decks, flyers, landing pages; never as a standard UI action color.
- **Icons**: Bootstrap Icons v1.11.3 via CDN (`bi bi-…`). Never hand-roll SVG icons, never use emoji.
- **Corner radius default**: `10px` (buttons, inputs, cards).
- **No gradients, no blurs, no textures, no bounces.** Flat fills, subtle shadows, Swiss ease curves.

## Files in this skill

- `README.md` — full context, content fundamentals, visual foundations, iconography
- `colors_and_type.css` — all tokens (colors, type, spacing, radius, shadow, motion) + semantic text classes
- `components.css` — low-level component classes (`.g-btn`, `.g-card`, `.g-badge`, `.g-input`)
- `assets/` — logo SVG + PNG (primary, on-dark, mark)
- `preview/` — design-system review cards
- `ui_kits/web_app/` — hi-fi recreation of the Guido fleet web app with Sidebar, TopBar, VehicleTable, AppointmentList, BookingDrawer

## How to use this in a design task

1. In an HTML artifact, link `colors_and_type.css` and `components.css`.
2. Link Bootstrap Icons: `<link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">`.
3. Copy any needed assets (logos, especially) into the target project — don't reference them from the skill folder.
4. For Italian-first copy, keep sentences short, declarative, and use Swiss number formatting (`64'200 km`, `CHF 18'420`).
5. When building new surfaces, mirror the conventions in `ui_kits/web_app/index.html` — sticky sidebar, non-sticky top bar, card + badge patterns, 4px grid spacing.

## Content conventions

- Sentence case (never title case).
- No emoji — ever.
- Status is communicated via colored dots and badges (`.g-badge-*`).
- Dates: `14 Apr 2026`. Currency: `CHF 18'420`. Kilometers: `64'200 km`.
- Voice: calm Swiss concierge. *"Io guido."* / *"Handled."* / *"Book your MFK in minutes."*
