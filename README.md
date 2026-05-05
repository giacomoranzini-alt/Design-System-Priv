# Guido Design System

> **Io guido — you drive, we handle the rest.**
>
> A design system for Guido (guido-mobility.ch), a Swiss vehicle-maintenance and repair platform connecting fleet managers, drivers, and certified garages.

---

## What Guido is

Guido is infrastructure for vehicle operations. It handles service bookings, MFK inspections, tire changes, repairs, invoicing, and fleet approvals in one place.

The product serves **two audiences at once**:
- **Fleet managers & CFOs** who need precision, auditability, and control across 10–500+ vehicles.
- **Individual drivers** who just want to book a tire change without friction.

The brand must feel equally at home for both — which means the visual language is **Swiss, reliable, effortless, and techy**. No flash, no sales-y gradients, no hand-drawn illustrations. The confidence of something that has already thought of everything.

---

## Sources used to build this system

- `uploads/Guido_Brand_Book.pdf` — the previous brand book (largely superseded — kept for reference only; user explicitly requested a near-from-scratch rework)
- `uploads/design-system.md` — the full export of the current Bubble-based design system (Barlow + Inter, 17-color Material tag system, extensive button/form/group catalogue). Used as a **starting point, not a copy target**.
- `uploads/primary-logo.svg`, `uploads/secondary-logo.svg`, `uploads/logo.png`, `uploads/primary-logo.png`, `uploads/secondary-logo.png` — master logo files. The source SVGs referenced external CSS classes; we've re-exported clean versions with inline fills into `/assets/`.

### Files NOT accessible to this process
- `uploads/logo.ai`, `uploads/logo.eps`, `uploads/Guido_Brand_Book.ai` — AI/EPS vector sources; not parseable in this environment. Kept in `uploads/` for reference when an Illustrator-capable tool is available.

---

## Major design decisions (vs. the old system)

1. **Barlow is retired.** All typography now uses **Inter** — headings, body, buttons. This was a direct user request (*"Barlow non mi piace"*). The result: one font family, better cross-rendering, tighter cohesion between product and marketing.
2. **Neutrals replaced by an 11-step slate ramp.** The old `Primary / Secondary 1–4` model couldn't support dashboard density. We keep full backward mapping (`#070808 → --slate-900`, `#3c4144 → --slate-700`, `#788287 → --slate-500`, `#c3cfd5 → --slate-300`, `#f5f8f9 → --slate-50`).
3. **New contrast accent — Guido Amber (`#ff8a00`).** The old palette was all blues. For decks, flyers, and marketing, an accent that plays *against* the cool blues was needed. Amber evokes Swiss signage and workshop markers without being loud. Use sparingly, primarily in marketing surfaces and to highlight single CTAs in presentations. **Awaiting user feedback — this is the strongest open question.**
4. **The 17-color Material "Tag Colors" system is dropped** in favor of a compact semantic set (success / warning / danger / info + brand + accent + neutral). Easier to maintain, clearer contrast guarantees, no more picking between 10 shades per color.
5. **Shadows are cool-tinted** (`rgba(15, 63, 85, 0.x)`) rather than neutral black — a small touch that makes elevated surfaces feel Swiss-precise on blue-heavy pages.
6. **Bootstrap Icons** remain the icon library (consistent with Bubble). CDN-loaded at 1.11.3.

---

## Index — file manifest

| File / Folder | Purpose |
|---|---|
| `README.md` | This file — context, foundations, conventions |
| `SKILL.md` | Agent-invocable skill doc (works in Claude Code as an Agent Skill) |
| `colors_and_type.css` | All color + typography + spacing + radius + shadow + motion tokens, plus semantic text classes (`.g-h1`, `.g-body`, etc.) |
| `components.css` | Low-level component classes (`.g-btn`, `.g-card`, `.g-badge`, `.g-input`, …) |
| `assets/` | Logos (primary, on-dark, mark) as SVG + PNG |
| `preview/` | Design-system review cards (colors, type, spacing, components, brand) — 18 cards wired into the Design System tab |
| `ui_kits/web_app/` | Full hi-fi recreation of the Guido fleet management web app (dashboard + booking drawer) |
| `uploads/` | Original user-provided materials (untouched) |

---

## CONTENT FUNDAMENTALS

### Voice
Guido speaks like a **competent, calm Swiss concierge**. It never hypes, never over-promises, never uses exclamation marks outside urgent notifications. The voice is the confidence of infrastructure: *"already thought of everything."*

### Tone by surface
- **Marketing / decks** → aspirational but quiet. Short declaratives. "Io guido." / "You drive." / "Handled."
- **Product UI** → task-focused, fast. Italian-first copy with Swiss-German and French translations in production.
- **Notifications** → precise. *"MFK scaduto da 12 giorni."* — no emoji, no exclamation.
- **Errors** → specific and actionable. *"VIN must be 17 characters."* not *"Oops, something went wrong!"*

### Person
- **"You"** (tu/vous/Sie per market) for drivers. Direct, warm.
- **"We"** is used sparingly — only when Guido is taking action on your behalf ("We'll notify the garage").
- **"I/io"** appears only in the brand promise ("Io guido").

### Casing & mechanics
- **Sentence case** everywhere except the `Overline` style (all-caps, 0.08em tracking). Never title case.
- **Swiss number formatting**: `64'200 km`, `CHF 18'420`. Apostrophe (not comma) as thousand separator.
- **Dates**: `14 Apr 2026` or `14.04.2026` in tabular contexts.
- **Currency**: `CHF` prefix, non-breaking space, two decimals only when fractional.

### Emoji & unicode
- **No emoji.** Ever. Status is communicated via colored dots and badges.
- Unicode glyphs (`·`, `—`, `→`) are fine as typographic separators.

### Sample copy
> "Book your MFK in minutes."
> "Prossimo servizio in 1'240 km."
> "Certified Swiss garages. One platform. No chase-ups."
> "Your fleet CFO report is ready — Q1, 42 vehicles, CHF 18'420 total service cost."

---

## VISUAL FOUNDATIONS

### Colors
- **Brand blue** (`#36a9e1`) anchors trust and identity. Used for active states, primary links, icons, key data highlights.
- **Guido Amber** (`#ff8a00`) is the **marketing & contrast** accent. Never the primary UI action color — reserved for decks, flyers, and single-slide emphasis.
- **Slate-900** (`#070808`) is the primary button and ink. Deliberately not pure black.
- **Semantic** (success / warning / danger / info) handles all status. Success is muted-green, not neon; danger is Bootstrap-red adjacent for legibility.

### Type
- **Inter everywhere** (retired Barlow). Weights: 300 / 400 / 500 / 600 / 700 / 800.
- **JetBrains Mono** for code, plate numbers, VINs, vehicle IDs — anything alphanumeric-identifier-like.
- Tight negative tracking on headings (`-0.02em`) for Swiss-poster feel.
- Generous line-height (1.5) on body for long forms and approval flows.

### Spacing & layout
- **4px base grid.** Components never break this rhythm.
- Card padding: 20px; sidebar nav items: 10/12; table cells: 14/20.
- Page margin: 32px desktop, 20px tablet, 16px mobile. Top bar always pinned.

### Backgrounds
- **No gradients.** Flat fills only. The only blur we use is the booking-drawer scrim (`rgba(7,8,8,0.4)`).
- **No repeating patterns / textures.** Swiss cleanliness.
- Marketing may use **full-bleed photography** of vehicles, workshops, or Swiss alpine roads — always natural, cool-to-neutral white balance, slight film grain optional. Never saturated or warm.

### Animation
- Standard ease: `cubic-bezier(0.2, 0, 0, 1)` — calm, Swiss.
- Durations: `120ms` (fast), `200ms` (standard), `320ms` (drawer / panel entries).
- **No bounces.** No elastic overshoot. Fades and slides only.
- Button `:active` → `translateY(0.5px)`. Subtle.

### Hover & press
- **Default surfaces** → border darkens to `--slate-900` on hover (buttons, cards, inputs).
- **Brand buttons** → shift one step darker (`--guido-blue-500` → `--guido-blue-600`).
- **Ghost buttons** → pick up a `--slate-100` background.
- **Press** → `translateY(0.5px)` + no color change.
- **Disabled** → `opacity: 0.55`, `cursor: not-allowed`. No graying of text.

### Borders & dividers
- Default card border: `1px solid --border-subtle (#dfe5ea)`.
- Input borders step up a tone: `--border-default (#c3cfd5)`.
- Dividers: 1px `--border-subtle`. No decorative rules.

### Shadows
Five-step system, all cool-tinted (`rgba(15, 63, 85, …)`):
- `shadow-xs` — subtle card lift
- `shadow-sm` — default elevated card
- `shadow-md` — modal backdrop, popover
- `shadow-lg` — sheet / drawer
- `shadow-xl` — overlay / dialog
Plus `--shadow-focus` and `--shadow-focus-danger` for accessible keyboard focus.

### Corner radii
- `4px` — inline code chips
- `6px` — small icon buttons, keyboard hints
- **`10px` — the default. Buttons, inputs, cards.**
- `14px` — larger cards, drawer surfaces
- `20px` — pills and chips
- `full` — avatars, dot indicators

### Cards
- **White fill**, `1px solid --border-subtle`, `10–14px` radius, `20px` padding, `shadow-xs` by default.
- Variants: `g-card-raised` (floating), `g-card-brand` (blue tinted), `g-card-accent` (amber tinted), `g-card-inverse` (slate-900 bg), `g-card-flat` (no shadow, for table wrappers).

### Transparency & blur
- Used sparingly. Drawer scrim is the only blur-free overlay (`rgba(7,8,8,0.4)`). We avoid `backdrop-filter` entirely to keep rendering fast and printable.

### Fixed elements
- Sidebar is `position: sticky; top: 0; height: 100vh`.
- Top bar is NOT sticky by default (it's a page header, not a toolbar) — becomes sticky on long list pages only.
- Bookings drawer is fixed-position, right-anchored, 460px wide.

---

## ICONOGRAPHY

**Library: Bootstrap Icons v1.11.3** (CDN-loaded, consistent with the Bubble web app).

- **Format**: icon font (`<i class="bi bi-…"></i>`). SVG sprite option also available from the same package.
- **Sizes**: 16px inline, 18–22px in buttons and lists, 24–28px in navigation.
- **Color**: always `currentColor` — icons inherit the surrounding text color. Never hard-coded.
- **Stroke/fill**: filled variants (`-fill` suffix) for key nouns (vehicle = `bi-car-front-fill`), outlined for verbs and secondary actions.
- **Emoji**: not used. Unicode typographic glyphs (`·`, `—`, `→`, `⌘K`) are allowed.

### Canonical icon map
| Concept | Icon |
|---|---|
| Vehicle | `bi-car-front-fill` |
| Service / tools | `bi-tools`, `bi-wrench-adjustable` |
| Booking / appointment | `bi-calendar-check` |
| Garage / location | `bi-geo-alt` |
| Invoice / receipt | `bi-receipt` |
| MFK / inspection | `bi-shield-check` |
| Mileage / speed | `bi-speedometer2` |
| Fleet / team | `bi-people` |
| Document | `bi-file-earmark-text` |
| Notifications | `bi-bell` |
| Settings | `bi-gear` |

### Flag / substitution
**No substitution required** — Bootstrap Icons is the incumbent, and we've kept it. If a needed icon is missing from Bootstrap Icons, we preview a Lucide equivalent and flag it to the user for approval; we do not hand-roll SVG icons.

---

## Font substitution flag

`Inter` and `JetBrains Mono` are both free via Google Fonts and loaded via CDN in `colors_and_type.css`. **No local TTF files are required** — and no substitution was needed.

If offline/embedded use is required later, both families are freely redistributable and can be dropped into `fonts/`.

---

## Ask for iteration

See the bottom of the chat — we have open questions on the amber accent, density preferences, and whether to split the UI kit into driver-app vs. fleet-manager-app surfaces.
