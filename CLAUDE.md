# CLAUDE.md — golden hour

Instructions for any Claude working on this repo. Read this whole file before editing.

## Who and what
- **Project:** golden hour — a festival planning system. The system builds each attendee's festival around their **energy, body, heat and shade**.
- **Team:** Aviv Cohen + Yuval, 4th-year Visual Communication, Bezalel. Course: "עוצרים. חושבים. ממשקים".
- **Talk to the team in Hebrew.** All text on the site stays in **English, lowercase-friendly** (headlines lowercase, labels UPPERCASE mono).
- **Live site:** https://avivcohendesign.github.io/golden-hour/ (GitHub Pages, branch `main`, root). It updates about 1 minute after a commit.

## How to work — always
1. **Get the latest `index.html` from GitHub before every edit.** The other teammate (or her Claude) may have changed it. Never edit an old copy.
2. Change **only what was asked**. Don't reformat, rename or "clean up" other parts.
3. Test: open the file in a browser and click through the screens you touched. Check the console for errors.
4. Commit to `main` with a short summary in English (e.g. `map: bigger stage labels`), then check the live site.
5. Tell the person what changed in 2–4 lines, in Hebrew.
6. If the two teammates might be editing at the same time, say so before you push — a push can overwrite the other's work.

## The file
Everything is **one self-contained file: `index.html`** (HTML + CSS + JS, no build, no frameworks). Fonts come from Google Fonts: **Geist** (900 for headlines) and **Geist Mono** (400/500 for everything else).

Inside `index.html`, in order:
- `<style>` — CSS, split by comments: header, steps, screens, HOME, INTRO, QUESTION, MUSIC, BUILDING, PLAN, PHONE, wipe transition, cursor, TICKETS FLOW, MAP, ABOUT, LINEUP.
- `<header>` (logo, nav, MY TICKET) and `.steps` (the 4-step bar), then `<main id="main">` — screens are rendered into `main`.
- A `<script>` with `const GLYPH = {...}` — the hand-drawn glyphs as SVG paths, plus `glyph(name)` which returns an `<svg>`.
- The main `<script>`:
  - **data:** `S` (state: answers, genres, day, locks, swaps), `QUESTIONS`, `GENRES`, `DAYS` (the 3-day plan, rows = `[time, name, place, type, why, energy%]`, type = `body` | `set`), `ALTS`, `STAGES`, `ORDER`, `STEP_OF` (which step-bar item each screen lights up), `TIX`, `STEP_SETS`.
  - **`SCREENS`** — one function per screen that returns its HTML.
  - **`INIT`** — one function per screen with its interactions; runs after the screen is rendered.
  - **router:** `go(name)` plays the 3-color wipe, renders `SCREENS[name]()`, then runs `INIT[name]`. Any element with `data-go="screenname"` navigates.
  - Later blocks add screens with `Object.assign(SCREENS,{...})` / `SCREENS.map = ...`: tickets flow (`T`, `ADDONS`), map (`PLACES`, `TREES`, `WATER`), about (`ESTATES`), lineup (`SETS`, `LU`).

### Screens (names used in `go()`)
`home` · `lineup` · `map` · `about` · tickets flow: `tickets` → `details` → `pay` → `done` · plan flow: `intro` → `q` (3 questions) → `music` → `build` → `plan` → `phone` (inside the phone: app "today" list + activity page `act`).

### Adding a screen
1. Add CSS in its own commented section (before the `@media` block).
2. Add `SCREENS.myscreen = () => \`...\`` and, if needed, `INIT.myscreen = (sc) => {...}` (always use `$(sel, sc)` / `$$(sel, sc)` scoped to `sc`, and set `document.onkeydown=null` unless the screen uses keys).
3. Link to it with `data-go="myscreen"`. Add it to `STEP_OF` only if it belongs to a flow with the step bar.

## Design language (direction 2 — Yuval's)
- **Grid of 1px black lines** (`#212121`) on white. Screens are tables: cells, rows, columns. Bottom bar is always 60px: back · info · info/CTA.
- **Color = meaning. Never decorative:**
  - **pink `#fa83c9` — your body:** rest, food, water, shade, "about you".
  - **green `#50a85f` — your music:** sets you chose / ♥ locked, "your music".
  - **blue `#4545c8` — the system:** what golden hour does for you — building, routing, NOW line, map route.
  - **black `#212121` — you decide:** current step, CTA buttons, selected items.
  - **yellow `#f8f2a8`** — text on colored/black blocks, and the glyphs.
- **Type:** headlines Geist 900, tight tracking (-0.045em), line-height .88, lowercase. Labels Geist Mono 500 UPPERCASE. Body Geist Mono 400, 13–15px. `♥` `✓` `₪` use a system font fallback.
- **Glyphs (hand-drawn by Yuval):** `sun` (the splat) = energy / heat — its **size** can show energy; `hands` = people, crowd, food; `palm` (open hand) = shade, rest, water. Usually yellow, big, behind headlines or in colored cells.
- **Motion:** headline lines reveal from a mask; elements with `data-r` fade up; screen change = pink/green/blue wipe; hover fills slide in from the left with `cubic-bezier(.7,0,.2,1)`. Custom yellow cursor grows on `[data-cursor]` elements and shows that word.
- **Plan logic:** energy is 0–100. charged 75+, running 50–74, low 25–49, drained 0–24. Locked (♥) sets never move; body blocks protect energy.

## Don'ts
- Don't add libraries, frameworks or build steps. Keep it one file.
- Don't change the color meanings or swap fonts.
- Don't call it a "desert festival" — it's a music festival in the Negev.
- Don't put real people's photos or real band names on the site.
- Payment screen is a demo: keep the fake card number and the "DEMO" warning.
