# Moon, shadow and eclipses

A single-page 3D simulation for Year 5 science (a junior school in Jeju, Unit 3 Earth and Space, Lesson 3: the Moon and its phases). It shows why most full Moons are not lunar eclipses and most new Moons are not solar eclipses: the Moon's path is tilted about 5°, so it usually passes above or below Earth's shadow, and its own shadow usually misses Earth.

The whole app is `index.html`: HTML, CSS and one inline script. three.js r128 and its OrbitControls load from CDNs. There is no build step.

## Teaching purpose (keep this in mind for every change)

- Pupils design and critique models. The three model buttons exist so the class can discuss compromises: an honest model that is hard to see, an easy one that gives the wrong answer, and an adjusted one that gives the right answer for the wrong reason.
- The page carries no explanatory text, questions or answers. The teacher does the talking. Keep it to controls, short labels, the phase name and the colour key. Do not add status messages, model descriptions or prompts.
- What pupils see should match lived experience. The sky box shows what you would really see from Jeju, not a telescope view. The unlit part of the Moon must never be drawn as a dark disc against the sky.

## Layout

- Left column: the 3D stage (`#stage`) above a YouTube-style control bar (`.bar`).
- Inside the stage, top right: the sky box (`#frame` with a 2D `<canvas id="sky">`), its label (`#flab`, for example "Jeju, 7pm, looking south") and the time-of-night slider (`#tod`, range 12 to 36 hours, so noon to noon).
- Sun direction indicator (`#sunptr`): three parallel arrows at the screen edge on the Sun's side, pointing the way the sunlight travels (parallel to Earth's shadow). Hidden when the Sun is on screen or when it would overlap the sky box.
- Right column (`.side`): model buttons, phase name, a collapsible Counts box (closed by default: days, full Moons, lunar eclipses, solar eclipses), tilt slider, view buttons (Side view, View from above, Follow the Moon, Hide shadow), a "Sun in the centre" tick box and the colour key.
- Desktop: fixed 100vh with the side panel scrolling. Below 860px it stacks.

## Control bar

- ⏮ / ⏭ jump to the previous or next full Moon. ▶/⏸ plays or pauses.
- The timeline covers one synodic month (default, new Moon to new Moon) or one calendar year. Drag or click to scrub; the white dots are full Moons and the hollow dots new Moons, and both can be clicked. Playback runs on into the next month or year.
- Playback slows to `ECL_SPEED·60/D` days a second within `ECL_ZONE·60/D` days of a full or new Moon that is an eclipse, and never jumps over one, so eclipses stay on screen for a few seconds at any speed.
- The cog opens a speed menu: Slow 0.5, Normal 4, Fast 15 days a second.
- Keyboard: space plays or pauses; left and right arrows step one day.
- The timeline and sky box block native drag and text selection (a past bug showed a drag ghost and froze the slider).

## Time and astronomy

- `day` is days since 1 January 00:00 UTC of the current year (`YEAR0`). The page opens on `Date.now()`, so the phase matches tonight's sky.
- Synodic month `P = 29.530588853`. `OFF` is the Moon's age at `YEAR0`, worked out from the new Moon of 6 January 2000, 18:14 UTC. New Moon happens when `(day + OFF) / P` is a whole number.
- Sun direction: `sunDir(day)` puts the ecliptic longitude at `2π·day/Y` in the x–z plane (y is ecliptic north).
- Earth's axis `EARTH_N` is tilted 23.44° towards the Sun direction on day 171 (June solstice). The Earth mesh sits in `earthPivot`, aligned to that axis, and spins once a day.
- Moon: ecliptic longitude = Sun longitude + elongation; latitude `asin(sin(tilt)·sin(λ − node))`. The node `nodeAt(day)` is anchored to the total lunar eclipse of 3 March 2026, 11:33 UTC, and regresses once every 18.61 years. The orbit line rotates with the node.
- Lunar eclipse test: the perpendicular distance from the Moon to the anti-Sun axis is less than `RE + RM` (cylindrical shadow of radius `RE`). A real-scale check gives 3 March and 28 August 2026, which match reality. Average orbits only, so phases and eclipses can be up to about a day out.
- Solar eclipse test (`solarPerp`): the same distance on the Sun's side of Earth is less than `RE + RM`, that is the Moon's shadow tube (radius `RM`) touches Earth. At real scale this gives about 2 a year: 12 August 2026, 6 February and 2 August 2027, 26 January and 22 July 2028 all match reality (it misses a few grazing ones, such as 17 February 2026). The close model gives about 7 a year and the adjusted model about 2, the same as for lunar eclipses.
- The phase card says "Lunar eclipse" or "Solar eclipse" only, not total or partial, because the cylinder shadow is wider than the real umbra (0.73 `RE`) and would mislabel some partial eclipses as total.
- Sky box: observer at latitude 33.5°N. Its meridian is the Sun's direction projected onto the equatorial plane, rotated by `(hour − 12) × 15°` about `EARTH_N`. The hour is local solar time; Korean clock time runs about 30 minutes ahead in Jeju. The panorama maps azimuth 60° to 300° (E to W through S) across the width and altitude 0° to 86° up the height. The Moon is drawn as a lit-only shape, with its bright limb towards the Sun. Sky colour, sunset glow and stars follow the Sun's altitude.
- The Sun is drawn in the sky box when it is up, at the same exaggerated size as the Moon. Eclipses in the sky box are magnified around the Sun or Moon so they keep their true proportions: the Sun's real angular radius `SUN_R` (0.27°) maps to the drawn radius.
- Solar eclipse in the sky box: uses the Moon's direction from Jeju, not from Earth's centre (parallax), so it only shows if Jeju is under the Moon's shadow. A partial eclipse shows a dark bite out of the Sun, clipped to the Sun's disc. At totality the sky darkens, stars appear and a corona is drawn around the Moon; the Moon itself is never painted against the sky. In the close model the Moon looks 4.5 times wider than the Sun, so the corona is hidden.
- Lunar eclipse in the sky box: Earth's shadow is drawn as a circle `RE/RM` times the Moon's size, clipped to the Moon, so a partial eclipse shows a dark curved bite and a total one is copper.
- The orange-red dot and arrow on Earth (`obsDot`, `obsArrow`) show the observer and the view direction (south, 30° up, length 10% of the orbit radius). They follow the time slider, not the spinning Earth texture, so when the model is playing the land slides under the dot. This is a known limitation; the teacher has been told.

## Models (`MODELS`)

| Key | Moon distance `D` (Earth radii) | Moon radius `RM` | Tilt | Purpose |
|---|---|---|---|---|
| `real` | 60 | 0.27 | 5° | True scale; gives about 2 eclipses a year; Moon hard to see |
| `close` | 20 | 0.4 | 5° | Easy to see; far too many eclipses (about 7 a year) |
| `fixed` | 20 | 0.4 | 15° | Easy to see and about 2 a year, but the tilt is wrong |

`applyModel()` rescales the Moon, shadow tube, ecliptic plane, Sun and shadow camera, and resets the view. Moving the tilt slider (0° to 20°) clears the model buttons. The Sun is always far too close and small (at `3.7·D`); this is deliberate and a discussion point.

## "Sun in the centre"

Earth, the Moon and all the helpers live in the group `sys`. In Sun-centred mode `sys` is moved to `−S·3.7D` and the Sun sits at the origin, with a faint Earth orbit line. Use world positions (`moonW`, `sys.position`) for anything outside `sys`.

## Rendering notes

- Helpers are on layer 1 (the main camera sees layers 0 and 1).
- The directional light casts shadows (`PCFSoftShadowMap`). The shadow camera bounds are set in `applyModel()`.
- Textures are drawn on canvases with a seeded random generator: a mottled Sun with limb darkening (custom `ShaderMaterial`) and an additive glow sprite; an Earth with blob continents and ice caps; a Moon whose near side has maria and a rayed crater, with a mostly cratered far side. `moon.lookAt(earth)` keeps the same face towards Earth.
- During a lunar eclipse the Moon glows copper only where it is inside Earth's shadow tube: `moonMat.onBeforeCompile` patches the Lambert shader with uniforms `moonU` (Earth centre, anti-Sun direction, Moon centre, shadow radius).
- The Moon has its own shadow tube (`moonTube`, radius `RM`, length `D + 4`), shown and hidden with Earth's by the Hide shadow button. At a solar eclipse it touches Earth, and the shadow map puts a dark spot on Earth.

## Conventions

- British English, Oxford style. No em dashes in UI text.
- Keep the page within the claude.ai artifact rules if it goes back there: one self-contained HTML file, scripts only from cdnjs.cloudflare.com or cdn.jsdelivr.net/npm, no remote images or fetches.
- After editing, syntax-check the inline script, for example by extracting it to a `.js` file and running `node --check`. Most bugs so far were found by the teacher by eye in a real browser, so test there: WebGL does not render in headless preview tools.

## Publishing

The page is hosted on GitHub Pages from the `main` branch of https://github.com/k2n9mxdf/phases-of-moon, at https://k2n9mxdf.github.io/phases-of-moon/. Pushing to `main` updates the site within a minute or two.

The live version is a public claude.ai artifact: https://claude.ai/artifact/UyksxnSrDKX2eMtLzSHBED (slug `e2936fa5-8659-4217-a47d-bc0220d5b856`). Changes made in Claude Code do not update it automatically. Republish from a claude.ai chat or host the file elsewhere.

## Ideas not yet built

- Link the observer dot to the spinning Earth (the Jeju time slider and the model clock are independent).
- A Moon-diary mode: step one day at a time at a fixed hour and stamp the Moon's position on the sky box.
- Show the Moon's position in the sky box when it is below the horizon (for example a faint marker or edge arrow).
- Penumbral vs umbral eclipses (the shadow is currently a cylinder of radius `RE`; the real umbra at the Moon's distance is about 0.73 `RE`).
