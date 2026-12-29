# Tivoli concept website: design

Status: awaiting approval. Nothing is built yet.

## Intent

An unofficial concept redesign of tivoli.dk for people reviewing the idea. It should feel
unmistakably like Tivoli, change character with the season, and make the park easy to explore.

- **Goals:** live season switching, an explorable map, five languages without reload, a believable
  mock purchase, honest sustainability reporting.
- **Non-goals:** backend, accounts, real payment, CMS, surveyed map positions.
- **Failure would be:** generic theme-park look, effects that make the page slow or hard to read,
  invented facts presented as true, or anyone mistaking it for the official site.

## Decisions

| Topic | Decision | Decided by |
|---|---|---|
| Stack | Vite, React, TypeScript, Tailwind on CSS custom properties; static output | User |
| Map | Custom SVG with own pan, pinch and zoom | User |
| Landmarks | Extensive, 28+ (30 listed below) | User |
| Languages | DA, EN, DE, SV, NO. French dropped | User |
| Effects | Rich animation | User |
| Imagery | Original SVG illustrations, text wordmark, no Tivoli logo or photos | User |
| State | React context and reducers; no state library or router | Builder |
| Default language | Browser language if supported, else Danish; choice remembered | Builder |

### Approaches considered

- **Stack:** React was chosen over vanilla TS (smaller, more hand-written code) and a single HTML file
  (easy to email, cannot be split between subagents).
- **Map:** SVG was chosen over Leaflet (extra dependency and restyling) and canvas (harder to make
  accessible and to recolour).

## Visual design

### Idea: Tivoli is a garden that gets lit

The bulb string is the one ornamental motif. The hero is an illustrated poster panorama of the park.
Each season changes its sky, planting and light. On a season switch, the bulbs go out and come back
on from left to right in the new colours, in under 900 ms. The rest of the page stays quiet.

Cream with serif type and terracotta is a common default look. Here cream and brown come from the
brief, so the distinct character comes from the poster panorama, the swash lettering, the bulb string
and the season skies. No repeated card grids, no all-caps labels, no single accented headline word.

### Colour

| Token | Value | Use |
|---|---|---|
| `--paper` | `#FBF3E1` | Page background, every season |
| `--ink` | `#2B1C10` | Body text (14.9:1 on paper) |
| `--bark` | `#56371B` | Primary buttons, headings (9.7:1) |
| `--copper` | `#B26634` | Large type, ornament, illustration |
| `--copper-text` | `#9A5428` | Copper for small text (5.2:1) |
| `--sky` | `#587DBE` | Large areas, illustration |
| `--sky-text` | `#3F62A0` | Blue for small text and links (5.5:1) |
| `--bulb` | `#F2B632` | Lit bulbs; text only on dark backgrounds |

`#B26634` reaches 3.9:1 and `#587DBE` 3.7:1 on this cream. Normal text needs 4.5:1, so both brand
colours stay for large elements and each gets a darker text version.

Three layers: **base** (above), **season** (`data-season` on `<html>`), **component** (such as
`--button-bg`). Components never read base or season tokens directly when a component token exists.

| Season | `--season-accent` on paper | Hero sky | Hero light |
|---|---|---|---|
| Easter | `#3D6B33` (5.7:1) | Pale morning blue to primrose | Daylight, blossom |
| Summer | `#3F62A0` (5.5:1) | Clear blue to warm evening | Late sun, first bulbs |
| Halloween | `#A63F16` (5.7:1) | Plum dusk to pumpkin | Lanterns, low mist |
| Christmas | `#A3202B` (6.8:1) | Deep green-blue night | All bulbs, snow |
| New Year's Eve | `#1C2750` (13.1:1) | Midnight blue | Bulbs and fireworks |

Season tokens: `--season-accent`, `--season-on-accent`, `--season-sky-1..3`, `--season-foliage`,
`--season-ground`, `--season-bulb`, `--season-hero-text`.

### Type

- **Display:** Elsie Swash Caps, headings from 28 px up. Ornate Bodoni-like swashes.
- **Body and interface:** Alegreya Sans, 400/500/700. Warm, legible, clearly different from the display.
- Self-hosted latin subsets with `font-display: swap`. Check æ, ø, å, ä, ö, ü and ß in the first
  screenshot; if the display face fails, use Berkshire Swash.
- Fluid scale: 16, 18, 22, 28, 40, 56 and 88 px at desktop. Text measure at most 68 characters.

### Layout

Left-aligned text. The hero and map run full width; other content sits in a 1200 px frame.

```
+--------------------------------------------------------------+
| Tivoli koncept   Map  Tickets  Season  Green   DA v  Login  2|
| o--o--o--o--o--o--o--o--o--o--o--o--o--o--o--o  bulb string  |
|                                                              |
|  New Year's Eve            *   .  '  *                       |
|  in the Gardens         illustrated panorama                 |
|  Copy, date, [Buy tickets] [Explore the map]                 |
|  ~~~ towers, pagoda, coaster, lake reflections ~~~~~~~~~~~~  |
+--------------------------------------------------------------+
| This season: one large event + two short listings            |
+--------------------------------------------------------------+
| Map   [All][Thrill][Family][Food][Shows][Green]  [Reset]     |
|  full-width SVG park                      | detail drawer    |
+--------------------------------------------------------------+
| Tickets: four ticket-shaped rows with quantity controls      |
+--------------------------------------------------------------+
| Green Tivoli: the footprint drawn to scale, then the facts   |
+--------------------------------------------------------------+
| Footer: unofficial concept notice, sources                   |
+--------------------------------------------------------------+
            ( season preview pill, bottom centre )
```

On phones, navigation collapses to a menu, the map drawer becomes a bottom sheet, and the season pill
collapses to one button.

## Season engine

- `getSeason(date): { theme, status: 'open' | 'closed', opensOn? }`, a pure function that works in
  Europe/Copenhagen time. Preview choice: `?season=` first, then the pill, then the date.
- When the park is between seasons, the next theme shows with an "Opens on ..." line.

| Theme | Dates used | Confidence |
|---|---|---|
| Christmas | 13 Nov to 26 Dec 2026, closed 24 Dec | Several third-party sources agree |
| New Year's Eve | 27 Dec 2026 to 3 Jan 2027 | Builder's split of the Christmas season |
| Closed | 4 Jan to 18 Mar 2027 | Third-party sources agree |
| Easter | 19 to 29 Mar 2027 | Most sources agree |
| Summer | 30 Mar to 26 Sep 2027 | Most sources agree |
| Halloween | 8 Oct to 7 Nov 2027 | Sources disagree; another says 2 Oct to 1 Nov |

Dates live in one table. Outside its range, the engine uses the same month and day, with Easter
calculated from the calendar.

### Effects

One canvas layer behind the hero text, loaded only when needed, plus CSS for bulbs, mist and glow.
Petals for Easter; drifting light and butterflies for summer; mist, bats and lantern flicker for
Halloween; layered snow for Christmas; launched fireworks for New Year's Eve.

- Effects stay in the hero and at the page edges, never over body text.
- Pause when the hero is off screen or the tab is hidden. Fewer particles on small screens.
- A visible "Pause effects" button. With `prefers-reduced-motion`, a still scene with lit bulbs.
- No full-screen flashing; at most three bright bursts per second.

## Map

- One SVG, `viewBox 0 0 1600 1100`. The transform is applied to a single group. Zoom 1x to 5x.
- Wheel, drag, pinch, double-tap, +/- buttons, arrow keys. Page scroll is not hijacked: wheel zoom
  needs Ctrl/Cmd or a focused map.
- Pins are real buttons with names. A text list of the filtered places mirrors the map.
- Selecting a place animates to it (about 600 ms, instant with reduced motion) and opens the drawer.
- Drawer: description, category, height and ticket info, fun facts, history, "Add ride pass" or
  "Save to plan". The plan is a short saved list in the header drawer.
- Labels appear by zoom level so 30 names never collide.
- Positions are illustrative and labelled as such.

### Places (30)

| Filter | Places |
|---|---|
| Thrill rides (8) | Rutschebanen, Dæmonen, Himmelskibet, Det Gyldne Tårn, Aquila, Fatamorgana, Monsunen, Tyfonens Øje |
| Family rides (9) | Veteranbilerne, Den Flyvende Kuffert, Ballongyngen, Mælkevejen, Minen, Dragebådene, Den lille Drage, Dyrekarrusellen, Det Hjemsøgte |
| Food & drink (5) | Nimb, Det Japanske Tårn, Tivoli Food Hall, Grøften, Færgekroen |
| Shows (4) | Pantomimeteatret, Plænen, Glassalen, Tivolis Koncertsal |
| Green spots (3) | Parterrehaven, Tivoli Søen, Boblespringvandet |
| All only (1) | Hovedindgangen |

**Tornado is replaced by Tyfonens Øje.** Searches place Tornado at Bakken, a different park.
Tivoli's current high-speed spinning ride is The Typhoon's Eye in the Hikari area. The Danish name
is a translation and needs checking.

Confirmed on tivoli.dk: Dæmonen 132 cm, Monsunen 140 cm (listed as closed for maintenance), Den lille
Drage from age 3 with no height limit, Det Hjemsøgte no height limit. Vertigo has closed and is left out.
Every place not confirmed there, and every conflicting height, shows "Check on site" instead of a number.

## Languages

- `src/i18n/{da,en,de,sv,no}.json`, one shared TypeScript key type. The active language loads first,
  the others when the browser is idle, so switching is instant.
- `<html lang>` updates. Prices and dates use `Intl`. A test fails on missing, extra or empty keys and
  on mismatched placeholders.
- Danish names of rides and venues stay Danish in every language, with a short explanation.
- Translations are machine-written and need a native reader before any public use.

## Tickets, cart and login

| Product | Example price |
|---|---|
| Entrance, adult | 180 DKK |
| Entrance, child 3-7 | 90 DKK |
| Turpas (ride pass) | 269 DKK |
| Combo: entrance + Turpas | 429 DKK, 20 less than separately |
| Tivoli Pass (yearly card) | 479 DKK |

Prices are examples within ranges found on third-party sites and are labelled "Example price".

- Cart: quantities 0 to 20, live total, remembered in the browser. Mock checkout asks for no personal
  or card details and ends on a confirmation saying nothing was bought.
- Login: email, password and passkey UI with a persistent "Concept demo, do not enter real details"
  notice. Submitting shows the demo message. Values are never read, stored or sent.

## Green Tivoli

Lead visual: Tivoli's 2023 emissions drawn to scale, about 1,122 t for scope 1 and 2 beside 32,050 t
for scope 3. The 90% cut is real, but it covers roughly 3% of that total. Showing both is what makes
the page transparent.

| Claim in the brief | Finding | On the site |
|---|---|---|
| 90% cut in scope 1 and 2 vs 2019 by end of 2025 | Confirmed, 2025 annual report | As stated |
| Remaining ~10% compensated from 2026 | Confirmed | As stated, called compensation, not reduction |
| Electric vehicles, machinery and tram in 2025 | Confirmed | As stated |
| Scope 3 down 25% by 2030 | Narrower: scope 3.1, purchased goods and services, vs 2022 | Corrected |
| Uniforms recycled internally | Confirmed | As stated |
| Green Attraction certified | Confirmed, awarded 2022 | As stated |
| First amusement park; 240 benchmarks | Not confirmed; one source says 248 | Shown as "not independently confirmed" |
| Pollinators, overwintering, 1995 peace tree | Not found in searches | Shown as "not independently confirmed" |

"Confirmed" means seen in search excerpts of Tivoli's own documents; the documents themselves could
not be opened from the build environment. Each fact shows its source status on the page.

## Components and files

```
src/
  contracts/      shared types: season, place, product, i18n keys     main agent
  styles/         tokens.css, seasons.css, base.css                   A
  season/         engine, provider, SeasonPill, BulbString            A
  hero/           Hero, panorama illustrations, effects/              A
  map/            ParkMap, usePanZoom, FilterChips, PlaceDrawer       B
  data/places.ts  ids, coordinates, category, heights (no prose)      B
  i18n/           five dictionaries, provider, LanguageMenu, tests    C
  cart/ auth/     CartDrawer, Checkout, Tickets, LoginModal           D
  green/          GreenTivoli, FootprintScale, FactList               D
  ui/             Dialog (focus trap, Esc), Button, QuantityStepper   main agent
  layout/ plan/   Header, SeasonProgramme, PlanDrawer, Footer, App    main agent
docs/facts.md     sourced copy every text is written from             main agent
```

## Build and dispatch

1. **Main, first:** scaffold, `contracts/`, `ui/`, token names, `docs/facts.md`, and the complete
   English dictionary as source text. This gives every agent stable interfaces.
2. **Parallel, each in its own folders:**
   - **A** tokens, season engine and pill, bulb string, hero scenes, effects
   - **B** map artwork, pan and zoom, filters, place drawer, place data
   - **C** Danish, German, Swedish and Norwegian dictionaries, provider, language menu, key tests
   - **D** tickets, cart, mock checkout, login, Green Tivoli
   Agents must not edit another agent's folder, `contracts/`, or `package.json`. They return a list of
   needed text keys or contract changes, which the main agent applies.
3. **Main, last:** layout, plan drawer, integration, verification, fixes.

## Done when

- Unit tests pass: season dates and boundaries, cart totals, zoom limits, dictionary keys.
- Playwright passes at 390, 768 and 1440 px: no console errors, no sideways scroll, every season and
  language, map selection, filters, cart to confirmation, login notice.
- `Esc` closes the topmost layer only, and focus returns to the control that opened it.
- Season and language switches update the page in under 100 ms, excluding decorative animation.
- Automated accessibility scan finds no serious issues. Text contrast is at least 4.5:1.
- First load is at most 130 KB of compressed JavaScript, with effects loaded separately.
- "Unofficial concept" is visible in the header and footer, and the page is marked `noindex`.
