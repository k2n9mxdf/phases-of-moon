# Moon, shadow and eclipses

A single-page 3D simulation for Year 5 science (a junior school in Jeju, Unit 3 Earth and Space, Lesson 3: the Moon and its phases). It shows why most full Moons are not lunar eclipses and most new Moons are not solar eclipses: the Moon's path is tilted about 5°, so it usually passes above or below Earth's shadow, and its own shadow usually misses Earth.

The whole app is `index.html`: HTML, CSS and one inline script. three.js r128 and its OrbitControls load from CDNs. There is no build step.

## Teaching purpose (keep this in mind for every change)

- Pupils design and critique models. The three model buttons exist so the class can discuss compromises: an honest model that is hard to see, an easy one that gives the wrong answer, and an adjusted one that gives the right answer for the wrong reason.
- The page carries no explanatory text, questions or answers. The teacher does the talking. Keep it to controls, short labels, the phase name and the colour key. Do not add status messages, model descriptions or prompts.
- What pupils see should match lived experience. The sky box shows what you would really see from the chosen place (Jeju by default), not a telescope view. The unlit part of the Moon must never be drawn as a dark disc against the sky.

## Layout

- Left column: the 3D stage (`#stage`) above a YouTube-style control bar (`.bar`).
- Inside the stage, top right: the sky box (`#frame` with a 2D `<canvas id="sky">`), its label (`#flab`, for example "Jeju, 7pm, looking south"; a button that opens the place pop-up `#locPop`) and the time-of-night slider (`#tod`, range 12 to 36 hours, so noon to noon, local clock time).
- Sun direction indicator (`#sunptr`): three parallel arrows at the screen edge on the Sun's side, pointing the way the sunlight travels (parallel to Earth's shadow). Hidden when the Sun is on screen or when it would overlap the sky box.
- Right column (`.side`): model buttons, phase name, a collapsible Counts box (closed by default: days, full Moons, lunar eclipses, solar eclipses), a collapsible "Eclipses to see" list (`EVENTS`), tilt slider, view buttons (Side view, View from above, Follow the Moon, Hide shadow), a "Sun in the centre" tick box and the colour key.
- Desktop: fixed 100vh with the side panel scrolling. Below 860px it stacks.

## Control bar

- ⏮ / ⏭ jump to the previous or next full Moon. ▶/⏸ plays or pauses.
- The date button (`#when`) opens `#datePop`: a date and a time in the place's local clock time (summer time included), Go and Now.
- The timeline covers one synodic month (default, new Moon to new Moon) or one calendar year. Drag or click to scrub; the white dots are full Moons and the hollow dots new Moons, and both can be clicked. Playback runs on into the next month or year.
- Playback slows to `ECL_SPEED·60/D` days a second within `ECL_ZONE·60/D` days of a full or new Moon that is an eclipse, and never jumps over one, so eclipses stay on screen for a few seconds at any speed.
- The cog opens a speed menu: Slow 0.5, Normal 4, Fast 15 days a second.
- Keyboard: space plays or pauses; left and right arrows step one day.
- The timeline and sky box block native drag and text selection (a past bug showed a drag ghost and froze the slider).

## Time and astronomy

- `day` is days since 1 January 00:00 UTC of the current year (`YEAR0`); it can be any date (the date box allows years 1 to 9999; browsers' date boxes cannot show year 0). Dates use the Gregorian calendar throughout, even before 1582. Build dates with `utc()`, not `Date.UTC`, which reads years 0 to 99 as 1900 to 1999. The page opens on `Date.now()`.
- Positions are accurate, from Meeus, *Astronomical Algorithms* (`AST`): the Moon from the main terms of chapter 47 (`LT`, `BT`), the Sun from chapter 25, Greenwich sidereal time from chapter 12, with nutation, aberration and ΔT (`deltaT`: about 69 s now; Espenak and Meeus before 2005, about 2.8 hours in AD 1; a long-term parabola after 2100, about 2.5 days by 9999 and very uncertain). The obliquity uses Laskar's formula (good to ±10,000 years). `AST.drift` gives how far real new Moons drift from the fixed `P`; `kOf(d)` uses it so first guesses stay close in far-off years. Checked for AD 33: the full Moon of 1 April (Gregorian) is 7 minutes from NASA's greatest eclipse. Checked against NASA's eclipse catalogue for 2026 to 2035: every solar and lunar eclipse, its type and its time of greatest eclipse match, mostly to within a minute.
- Scene coordinates: y is ecliptic north and ecliptic longitude L points along (cos L, 0, −sin L). `eq2scene` converts equatorial vectors. Earth's axis `EARTH_N` is fixed by the obliquity; the Earth mesh turns with sidereal time, so the texture and the observer dot stay together (the texture's continents are made up).
- Model scaling (`moonPos`): the Moon's real direction and distance are scaled so the mean distance is `D`, and its real latitude is multiplied by `tilt / 5°`, so the slider at 5° is the true orbit. The orbit line turns with the real node.
- New and full Moons are found exactly (`syzAt(k)`, k counts half-months: even new, odd full; cached). `OFF` and `P` only give the first guess. The month timeline runs from exact new Moon to new Moon; the year timeline is the calendar year.
- Shadows use the Sun's real angular radius (`AST.sun(d).rad`, about 0.27°). Earth's umbra radius at distance t is `1.02·(1 − t·s)` (the 1.02 allows for the atmosphere), about 0.73 `RE` at the Moon. Lunar eclipse (`lunarInfo`): the Moon touches the umbra; total when it is wholly inside. Penumbral-only eclipses do not count, as they are barely visible. Solar eclipse somewhere on Earth (`solarEcl`): the Moon's penumbra, radius `RM + t·s`, touches Earth.
- Eclipse counts at real scale: about 1.4 lunar and 2.3 solar a year (the true averages); close model about 7 and 8; adjusted (15°) about 2.1 and 2.2. 2026 at real scale: 2 lunar, 2 solar.
- Places (`PLACES`): name, latitude, longitude and IANA time zone. `tzOff(d)` gives the clock offset with summer time. Southern places face north by default. The place pop-up also sets the view direction (N, E, S, W); the panorama spans 240° centred on it.
- The clock: while paused the model time is always at the chosen time of night (`hour`) on that night (`nightAt`), so the 3D view, the observer dot and the sky box agree; the timeline, arrows and ⏮/⏭ keep that time of night. The date box and the eclipse list set an exact moment (`setMoment`), which also sets `hour`. While playing, the 3D view runs continuously and the sky box shows the chosen time on each night (a Moon diary); within the eclipse slow-down zone (`slowing`) the sky box shows the real time instead. Pausing in the zone keeps that moment.
- Sky box (`drawSky`, at `skyTime()`): uses the observer's real position and local vertical, and the Moon's direction from the observer (parallax), so a solar eclipse shows only where it is really seen. The Moon is drawn as a lit-only shape with its bright limb towards the Sun. The Sun is drawn when up. Sun and Moon are drawn larger than life, and twice as large again while an eclipse is visible; near the zenith they are kept inside the box. Eclipses keep their true proportions: the Sun's angular radius maps to the drawn radius. A partial or annular solar eclipse shows the Moon only where it covers the Sun; at totality the sky darkens, stars appear and a corona is drawn around the Moon, which is never painted against the sky. A lunar eclipse draws Earth's umbra (`rU/RM` times the Moon's size) clipped to the Moon, as a radial gradient: dark red at the shadow's centre, brighter orange towards its edge, so a deep eclipse looks darker than a shallow one and one side of the blood moon is brighter. While only part of the Moon is in the umbra, the shadowed part is dark grey-brown (the bright part dazzles the eye); it turns red as the Moon goes fully in (`li.depth` from 0.75 to 1). The Moon's white glow fades and reddens with depth, so a blood moon has no bright halo.
- `EVENTS` lists real eclipses with a place that sees each well and the UTC time of best view there, computed with the same code and checked against NASA. Choosing one switches to Real scale, sets the place and moment, and faces the Sun or Moon.
- Playback slows to `ECL_SPEED·60/D` days a second within `ECL_ZONE·60/D` days of an eclipse and never jumps over one.

## Models (`MODELS`)

| Key | Moon distance `D` (Earth radii) | Moon radius `RM` | Tilt | Purpose |
|---|---|---|---|---|
| `real` | 60.27 | 0.2724 | 5° | True scale; real eclipse numbers and dates; Moon hard to see |
| `close` | 20 | 0.4 | 5° | Easy to see; far too many eclipses (about 7 lunar and 8 solar a year) |
| `fixed` | 20 | 0.4 | 15° | Easy to see and about 2 of each a year, but the tilt is wrong |

`applyModel()` rescales the Moon, shadow cones, ecliptic plane and Sun, clears the eclipse cache and resets the view. Moving the tilt slider (0° to 20°) clears the model buttons. The Sun is always far too close and small (at `3.7·D`); this is deliberate and a discussion point.

## "Sun in the centre"

Earth, the Moon and all the helpers live in the group `sys`. In Sun-centred mode `sys` is moved to `−S·3.7D` and the Sun sits at the origin, with a faint Earth orbit line. Use world positions (`moonW`, `sys.position`) for anything outside `sys`.

## Rendering notes

- Helpers are on layer 1 (the main camera sees layers 0 and 1).
- There is no shadow map. Eclipse shadows are computed in the Lambert shaders (`shadowPatch`, uniforms `earthU` and `moonU`): an umbra with a soft penumbra edge (and the annular case), on Earth from the Moon and on the Moon from Earth. The Moon's copper glow shows only inside Earth's umbra, on its sunward half, and is brighter towards the umbra's edge.
- Textures are drawn on canvases with a seeded random generator: a mottled Sun with limb darkening (custom `ShaderMaterial`) and an additive glow sprite; an Earth with blob continents and ice caps; a Moon whose near side has maria and a rayed crater, with a mostly cratered far side. `moon.lookAt(earth)` keeps the same face towards Earth.
- Shadow cones (`buildShadows`): Earth's umbra (`tube`), the Moon's umbra (`moonUmb`, narrowing to a point about 59 Earth radii away at real scale, so it only just reaches Earth) and the Moon's penumbra (`moonPen`, fainter, widening). The Hide shadow button toggles all three.

## Conventions

- British English, Oxford style. No em dashes in UI text.
- Keep the page within the claude.ai artifact rules if it goes back there: one self-contained HTML file, scripts only from cdnjs.cloudflare.com or cdn.jsdelivr.net/npm, no remote images or fetches.
- After editing, syntax-check the inline script, for example by extracting it to a `.js` file and running `node --check`. Most bugs so far were found by the teacher by eye in a real browser, so test there. The Claude desktop app's built-in browser does render WebGL, but it has no network: test a copy with three.js and OrbitControls saved locally and served over http.

## Publishing

The page is hosted on GitHub Pages from the `main` branch of https://github.com/k2n9mxdf/phases-of-moon, at https://k2n9mxdf.github.io/phases-of-moon/. Pushing to `main` updates the site within a minute or two.

The live version is a public claude.ai artifact: https://claude.ai/artifact/UyksxnSrDKX2eMtLzSHBED (slug `e2936fa5-8659-4217-a47d-bc0220d5b856`). Changes made in Claude Code do not update it automatically. Republish from a claude.ai chat or host the file elsewhere.

## Ideas not yet built

- A real Earth texture, so the observer dot sits on the right country (the continents are made up).
- Show the Moon's position in the sky box when it is below the horizon (for example a faint marker or edge arrow).
- Stamp the Moon's position on the sky box each night while playing (the diary mode already shows the same time each night).
