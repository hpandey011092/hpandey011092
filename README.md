# ORR Rage

An open-source first-person driving game set on Bangalore's Outer Ring Road.
The traffic misbehaves exactly as it does at 9am. For once, you get to do
something about it.

> **Status: early playable prototype.** All geometry is procedural primitives —
> the silhouettes read correctly (a three-wheeled canopy is unmistakably an
> auto) but nothing is modelled yet.

## The design in one paragraph

Rage is **earned, not given**. The meter fills only from offences you actually
witness — in front of you, inside your field of view, or alongside in the
mirror. A vehicle that misbehaves in your sight turns red and stays actionable
for twelve seconds; that is your window, and nothing else on the road can be
touched. This single rule is what makes the game a justice fantasy rather than
indiscriminate violence, and it makes *reading the traffic* the core skill.

## Running it

```bash
cd game
npm install
npm run dev          # http://localhost:5173
npm test             # 98 unit tests
npm run e2e          # browser smoke tests, screenshots into e2e/shots/
npm run build        # production build into dist/
```

The e2e suite needs a Chromium. In a sandbox that already has one:

```bash
CHROMIUM_PATH=/path/to/chrome npm run e2e
```

## Content tiers

One codebase, three builds, selected at build time. Neither build ships the
other's content — the actions are filtered out of the bundle's behaviour by
tier, not hidden behind a flag in the UI.

```bash
VITE_CONTENT_TIER=clean  npm run build   # non-violent
VITE_CONTENT_TIER=mature npm run build   # default; the Play Store build
VITE_CONTENT_TIER=lethal npm run build   # separately distributed, not on Play
```

**The Play-listed app and any unrated build are separate products** — separate
names, separate pages, and the Play app must never link to the other. A link is
grounds for pulling the listing.

**Nothing in this game targets anyone by caste, religion, region, language or
ethnicity, and nothing ever will.** Offences are defined purely by driving
behaviour; there is a test (`tests/traffic.test.ts`) that fails the build if an
offence label strays into identity. The villain is the lane-cut, not a person.

## Architecture

The whole simulation runs in **route-relative coordinates**: distance *along*
the corridor and metres *across* it. Every interaction that matters on a road —
lane position, overtaking, following, collisions, targeting, field of view — is
natural in that frame. It makes handling stable on a phone, collisions scalar
comparisons, and nearly all the logic pure and testable without a renderer or a
physics engine.

| Area | Where |
|---|---|
| Corridor geometry, arc-length sampling | `src/world/route.ts`, `src/world/orr-route.ts` |
| Car handling | `src/player/car.ts` |
| Traffic agents and their offences | `src/traffic/` |
| Witness → rage → action chain | `src/systems/` |
| Content tables (vehicles, actions, offences) | `src/content/`, `src/traffic/offences.ts` |
| Rendering | `src/render/` |
| HUD (DOM, not canvas) | `src/ui/hud.ts`, `index.html` |

Adding an action or a vehicle is a data entry, not code.

### Notable deliberate choices

- **`curvatureAssist`** (`src/player/car.ts`) makes neutral steering follow the
  lane, so on a phone you only think about where to be and who to punish. Set it
  to 0 for simulator handling where a bend must be steered through.
- **The jam does not cap your car.** It blocks you by physically being in the
  way. Ploughing through costs half your speed and dents both parties.
- **Offence pacing is a tested contract** (`tests/pacing.test.ts`), not a feel
  setting: roughly one witnessed offence every two to six seconds at any speed,
  and fewer than six actionable vehicles at once. Retuning any offence interval
  has to answer to those bounds.

## Known gaps

- Route geometry is authored, not real OSM — see `LICENSES.md` and
  `tools/fetch-orr.mjs`.
- No audio yet.
- No Android package yet; the browser build runs on a phone today.
- Framerate has never been measured on a real device. The e2e figure comes from
  software GL and means nothing for a phone.

## Licence

MIT. Map data © OpenStreetMap contributors under ODbL — see `LICENSES.md`.
