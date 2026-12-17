# STRIKE 3.0

Classic Graphics. Smooth Performance. Built for Low-End PCs.

Stable release. A lightweight, offline, first-person arcade shooter for **Game Vibes**
(Omarchy), built for old laptops such as a Dell Inspiron 5558 (Intel i5-5250U,
Intel HD Graphics 6000, 1366×768, 8 GB RAM). One HTML file, three.js, Web Audio, no network.
Fictional and stylized: no real-world weapons, tactics or violence beyond arcade hit markers.

The essential manual checks were verified by the owner (pointer lock and mouse look, audio and
mute, exit to Game Vibes and relaunch); pause/resume and standalone execution were verified by
the agent. Optional items (physical gamepad, Firefox, NVIDIA 920M) remain unverified and are not
advertised as supported. See `KNOWN_ISSUES.md` and `MANUAL_TEST_CHECKLIST.md`.

## What is new in 3.0

- Stable release label. No gameplay or render changes since 2.6.0-rc.2: the RC.2 performance
  results still apply (the rendering and simulation code is unchanged).
- Verified manual checks recorded in `TESTING.md`.
- Original tagline: *Classic Graphics. Smooth Performance. Built for Low-End PCs.*

## What is new in 2.6

- **Optional gamepad support** (standard mapping, dead zone and sensitivity, menu navigation).
- **Six interface themes**: classic, desert amber, industrial blue, monochrome, retro green, high contrast.
- **Profile export/import** with validation and confirmation, plus a separate profile reset.
- **Adaptive quality information** and crosshair reset.
- **Objective polish**: course countdown, medals and best time in the HUD.
- **Benchmark power and cadence reporting** (2.6.0-rc.2): the result records the optional Battery
  Status API state and the measured frame cadence, and says when a low cadence - not the game's FPS
  limiter - is limiting the numbers.

## What is new in 2.5

- **Frame pacing work**: hot-path allocations removed (collision, line of sight, bot fire, player
  shots, radar), map textures and shader programs prepared while loading instead of mid-fight.
- **Distance LOD** for nonessential decoration, with hysteresis and a 2 Hz update.
- **POTATO keeps landmarks**: signs, lights, plants and large furniture stay; only small trim is hidden.
- **Actual map previews**: real STRIKE screenshots in `previews/`, loaded lazily with a procedural fallback.
- **Expanded customization**: crosshair thickness, opacity and dot style; left-handed viewmodel.
- **Complete key remapping** for movement, actions, slots, pause, help and mute, with conflict detection.
- **Benchmark diagnostics**: 120 s runs, maximum frame time, frames over 33 ms and 50 ms, slowest
  frames, browser string, FPS cap and CSV export.
- **Standalone edition**: `strike-standalone.zip` runs without Game Vibes, with three.js included.

## What is new in 2.4

- **Four new environments**: WAREHOUSE, CITY, TRAINING and NIGHT. Seven maps total.
- **Three objective modes**: OBSTACLE COURSE, EXPLORATION CHALLENGE and COLLECTION CHALLENGE,
  with per-map personal records.
- **Platform physics**: raised geometry can be stepped onto, jumped onto and fallen from; the
  TRAINING course is built on it.
- **Lazy map loading**: a map is built when selected, two maps are kept in a cache, and shared
  resources are reference counted and disposed safely.
- **Procedural material library**: 15 cached canvas textures (sandstone, plaster, concrete, brick,
  wood, plywood, painted metal, corrugated metal, carpet, ceramic tile, industrial floor, asphalt,
  pavement, fabric, signs), plus instanced scenery to keep draw calls low.
- **Redesigned menu** with a left navigation column, featured map preview, map cards, mode cards,
  statistics and customization panels.
- **Settings tabs**: Graphics, Controls, Audio, Interface, Accessibility, Advanced.
- **Pause menu** and a **match summary** (map, mode, score, session time, XP, achievements, average FPS).
- **Audio buses** (master, effects, ambience, interface, music), per-map ambience and optional
  original music.
- **Rebindable keys**, profile schema 3 with map statistics and records, migrated from older profiles.

## System requirements

- A WebGL browser (Chromium or Firefox) with hardware acceleration.
- Omarchy with Game Vibes for the launcher integration.
- Target: 1366×768, 60 Hz, Intel HD Graphics 6000, Intel i5-5250U, 8 GB RAM.
- No server, npm, Node.js or internet connection is needed to play.

## Installation

```bash
omarchy games vibes install <repo-url>
```

Then open **Game Vibes** from the app launcher (Super + Space) and pick **STRIKE**.
Without Game Vibes, unzip the files into a folder inside a `vibes` directory that has
`three.min.js` one level up, then open `index.html` in a browser.

`three.min.js` is a shared dependency kept by Game Vibes beside the games, not inside this game.
If it is missing, STRIKE shows a clear error screen instead of a blank page.

## Controls

| Key | Action |
|---|---|
| W A S D | Move and strafe |
| Arrow keys | Turn and walk without a mouse; on the title screen, change the map |
| Mouse | Aim (left click grabs the pointer) |
| Left click / Enter | Fire |
| Space | Jump |
| Right mouse | Scope, with the sniper |
| 1 / 2 / 3 | Pistol, rifle, sniper |
| R | Reload |
| Shift | Sprint |
| C | Crouch |
| F | Fullscreen |
| Esc / P | Pause, resume |
| M | Sound on or off |
| ? | Help overlay |
| Q | Back to Game Vibes (when paused) |

Keys can be rebound in Settings › Controls: movement, jump, fire, reload, sprint, crouch, weapon
slots, pause, help, mute and exit. Conflicting keys are refused with a warning, and RESTORE
DEFAULTS resets everything.

Crosshair colour, size, thickness, opacity and style (cross or dot), HUD scale, radar size/opacity,
UI scale and high contrast are in Settings › Interface and Accessibility. Left-handed viewmodel is
in Customization.

## Gamepad

Optional: a standard gamepad can be used when one is connected (Settings › Controls). Left stick
moves, right stick looks, A confirms/jumps, B cancels/pauses, RT fires, Start pauses. Dead zone and
sensitivity are adjustable. It was tested with synthetic input only: no physical controller was
available, so hardware compatibility is **NOT TESTED**. Keyboard and mouse always work.

## Weapons

| Slot | Weapon | Magazine | Notes |
|---|---|---|---|
| 1 | Pistol | 12 | semi-auto |
| 2 | Rifle | 30 | automatic, starting weapon |
| 3 | Sniper | 5 | high damage, right mouse scopes |

## Bots

Rifler (red), Rusher (orange, fast and close), Marksman (magenta, keeps distance, laser sight),
Heavy (yellow, big and tough). Points: 1 / 1 / 2 / 3.

## Maps

| Map | Look |
|---|---|
| DUST | Desert town: sandstone, plaster, arches, a market courtyard, warm daylight |
| OFFICE | Commercial office: desks, partitions, plants, windows, indoor light |
| NUKE | Industrial facility: reactor block, machinery, pipes, hazard markings |
| WAREHOUSE | Industrial storage: shelving rows, containers, overhead lights |
| CITY | Compact downtown: shopfronts, sidewalks, lamps, benches, daylight |
| TRAINING | Obstacle course: platforms, gaps, a stepped ramp, checkpoints |
| NIGHT | Dark district: deep blue sky, lit windows, neon signs, restrained light |

Maps are built on demand. Only the selected map (and the previous one) is in memory.

## Game modes

| Mode | Rules |
|---|---|
| SURVIVAL | Endless waves; clear each wave to continue |
| TIME CHALLENGE | Score as much as possible in 2 minutes |
| FREE EXPLORATION | Walk the maps without opponents |
| OBSTACLE COURSE | Reach the checkpoints in order, timed, with a finish |
| EXPLORATION CHALLENGE | Find every marked location |
| COLLECTION CHALLENGE | Gather all marked pickups before 90 seconds run out |

TRAINING offers the course, exploration, collection and free exploration; the other maps offer all
six. Difficulty (Easy / Normal / Hard) applies to the combat modes.

## Graphics presets

| Preset | Render scale | Shadows | Detail |
|---|---|---|---|
| POTATO | 50% | off | non-solid decoration hidden |
| LOW (default) | 75% | off | full decoration |
| MEDIUM | 85% | on | full decoration |
| HIGH | 100% | on | full decoration |

Solid props are always drawn, whatever the preset: a low preset can hide decoration, never
collision geometry. Automatic quality can lower the render scale at runtime; it is not saved as a
preference.

## Benchmark

Main menu › BENCHMARK. Choose a duration (10 / 30 / 60 / 120 s), a map and a type:

- **Fixed quality** keeps resolution and quality constant for the whole run.
- **Adaptive quality** lets automatic quality change the render scale, and records every change.

A run is isolated: map, mode, difficulty, FPS limit, preset, render scale, adaptive state and
audio are restored afterwards, nothing is saved, and the player profile is not touched.
Results include average FPS, median/P95/P99 frame time, 1% low, maximum frame time, frames over
33 ms and 50 ms, the slowest frames with their timestamps, draw calls, triangles and the browser
string. Copy them as JSON or convert to CSV with COPY CSV.

For automated measurement, append `#bench=10&type=fixed&map=DUST&preset=low&scale=75` to the page
URL: the game runs that benchmark on load and shows the result on screen (used to produce the
hardware matrix in `PERFORMANCE.md`).

## Performance

See `PERFORMANCE.md` for the measured matrix on the Intel HD Graphics 6000 at 1366×768.
**60 FPS is a target, not a guarantee.** On the measured hardware STRIKE sustains roughly 56–60 FPS
at LOW 75% on all seven maps; a lower preset gives steadier frame pacing if needed.

Recommended on a Dell Inspiron 5558: **LOW at 75%** (default), or **POTATO** if the FPS counter
dips below 40. Keep automatic quality on. FPS counter on while tuning.

## GPU notes

The game runs on whatever WebGL renderer the browser picks. On this laptop that is normally Mesa
Intel HD Graphics 6000. The NVIDIA 920M (nouveau) was not tested and is not assumed faster.
If the frame rate is very low, make sure the browser uses hardware acceleration, lower the preset
or set the render scale to 50%.

## Sharing and archives

- **Game Vibes edition**: `strike-share.zip` contains `index.html`, `icon.svg`, `previews/`, the
  documents and the three.js license notice. `three.min.js` is the shared Game Vibes dependency and
  is not included.
- **Standalone edition**: `strike-standalone.zip` contains everything needed to play without
  Game Vibes, including `three.min.js` (three.js 0.180, MIT). See `STANDALONE.md`.

The screenshots directory is not packed into the archives to keep them small.

## Files

- `index.html` - the whole game
- `icon.svg` - the Game Vibes icon
- `previews/` - actual map screenshots used by the menu (procedural fallback if missing)
- `README.md`, `CHANGELOG.md`, `PERFORMANCE.md`, `TESTING.md`, `STANDALONE.md`, `LICENSE-THREEJS.txt` - docs
- `screenshots/` - current menu, panels and every map; `screenshots/before/` keeps the 2.3 versions for comparison

## Credits

- three.js 0.180 for 3D rendering.
- Web Audio for every sound (no audio files).
- The Omarchy Game Vibes template frame (screens, pause, restart, theming, back to the game list).
- All art is procedural and original; no Valve assets, logos, models or sounds are used.
