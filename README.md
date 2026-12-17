![STRIKE](assets/banner.png)

# STRIKE

**Classic Graphics. Smooth Performance. Built for Low-End PCs.**

`v3.0.0` · offline · Omarchy Game Vibes · Intel HD 6000 friendly · keyboard + mouse · optional gamepad

A lightweight, offline, first-person arcade shooter for **Omarchy Game Vibes**, made for old
laptops such as the Dell Inspiron 5558 (Intel i5-5250U, Intel HD Graphics 6000, 1366×768, 8 GB RAM).
One HTML file, three.js, Web Audio, no network, no accounts. Everything is fictional and stylized:
arcade hit markers, no real-world weapons or tactics.

**[Download](https://github.com/QubnexLab/omarchy-strike-game/releases/latest)** · [Website](https://qubnexlab.github.io/omarchy-strike-game/) · [Changelog](CHANGELOG.md) · [Known issues](KNOWN_ISSUES.md)

## Downloads

| Edition | File | Notes |
|---|---|---|
| Game Vibes | `strike-3.0.0-game-vibes.zip` | For Omarchy; uses the shared `three.min.js` that Game Vibes keeps beside the games |
| Standalone | `strike-3.0.0-standalone.zip` | Runs anywhere; includes three.js (MIT) |

Checksums: [`SHA256SUMS`](SHA256SUMS).

## Screenshots

| Main menu | Map selection |
|---|---|
| ![Main menu](screenshots/menu.png) | ![Map selection](screenshots/maps.png) |

| DUST | CITY |
|---|---|
| ![DUST](screenshots/map-dust.png) | ![CITY](screenshots/map-city.png) |

More in [`screenshots/`](screenshots/) and on the [website](https://qubnexlab.github.io/omarchy-strike-game/).

## Features

- **7 original maps**: DUST, OFFICE, NUKE, WAREHOUSE, CITY, TRAINING, NIGHT.
- **6 game modes**: Survival, Time Challenge, Free Exploration, Obstacle Course, Exploration Challenge, Collection Challenge.
- **Low-end first**: instanced scenery, Lambert world materials, 128 px cached procedural textures, distance LOD, four presets and automatic quality. About 56-60 FPS average at LOW 75% on Intel HD 6000 at 1366×768 (60 Hz vsync ceiling; not a locked 60).
- **Offline, always**: no server, npm, CDN or account. Settings and profile stay in the browser.
- **Accessible**: reduced motion, high-contrast interface, HUD/UI scaling, crosshair options, full key remapping, keyboard menu navigation, optional gamepad.
- **Honest benchmark**: fixed or adaptive quality, frame-time percentiles, 1% lows, JSON/CSV export, isolated from your settings and profile.
- **Six interface themes** and cosmetic options, all original and procedural.

## Maps

| Map | Look |
|---|---|
| DUST | Desert town: sandstone, plaster, arches, market courtyard, warm daylight |
| OFFICE | Commercial office: desks, partitions, plants, windows, indoor light |
| NUKE | Industrial facility: reactor block, machinery, pipes, hazard markings |
| WAREHOUSE | Industrial storage: shelving rows, containers, overhead lights |
| CITY | Compact downtown: shopfronts, sidewalks, lamps, benches, daylight |
| TRAINING | Obstacle course: platforms, gaps, a stepped ramp, checkpoints |
| NIGHT | Dark district: deep blue sky, lit windows, neon signs, restrained light |

Maps are built on demand and kept in a two-map cache.

## Game modes

| Mode | Rules |
|---|---|
| SURVIVAL | Endless waves; clear each wave to continue |
| TIME CHALLENGE | Score as much as possible in 2 minutes |
| FREE EXPLORATION | Walk the maps without opponents |
| OBSTACLE COURSE | Reach the checkpoints in order, timed, with medals |
| EXPLORATION CHALLENGE | Find every marked location |
| COLLECTION CHALLENGE | Gather all marked pickups before 90 seconds run out |

Difficulty (Easy / Normal / Hard) applies to the combat modes. Records are stored per map and mode.

## Controls

| Key | Action |
|---|---|
| W A S D | Move and strafe |
| Arrow keys | Turn and walk without a mouse; change map on the title screen |
| Mouse | Aim (left click grabs the pointer) |
| Left click / Enter | Fire |
| Space | Jump |
| Right mouse | Scope with the sniper |
| 1 / 2 / 3 | Pistol, rifle, sniper |
| R | Reload |
| Shift / C | Sprint / crouch |
| F | Fullscreen |
| Esc / P | Pause, resume |
| M | Sound on or off |
| ? | Help overlay |
| Q | Back to Game Vibes (when paused) |

All of these can be rebound in **Settings › Controls** (18 actions, conflict detection, restore
defaults). Crosshair colour, size, thickness, opacity and style, HUD scale, radar size/opacity, UI
scale, contrast and six interface themes live in **Settings › Interface / Accessibility**.

## Weapons and bots

- Pistol (12), Rifle (30, automatic, starting weapon), Sniper (5, right mouse scopes).
- Bots: Rifler (red), Rusher (orange, fast and close), Marksman (magenta, keeps distance, laser
  sight), Heavy (yellow, big and tough).

## Graphics presets

| Preset | Render scale | Shadows | Detail |
|---|---|---|---|
| POTATO | 50% | off | landmarks only |
| LOW (default) | 75% | off | full |
| MEDIUM | 85% | on | full |
| HIGH | 100% | on | full |

Solid props are always drawn whatever the preset: a low preset can hide decoration, never
collision geometry.

## Benchmark

Main menu › BENCHMARK: choose 10/30/60/120 s, a map and fixed or adaptive quality. Results include
average FPS, median/P95/P99 frame time, 1% low, max frame time, frames over 33 ms and 50 ms, the
slowest frames, draw calls, triangles, browser and power state. Copy as JSON or CSV. A run never
touches your settings or profile.

## Performance

Measured on the Inspiron 5558 with Intel HD Graphics 6000 at 1366×768 (see
[`PERFORMANCE.md`](PERFORMANCE.md) for every run):

- LOW 75%: 58.4-59.7 FPS average on all seven maps (60 Hz session).
- POTATO/LOW/MEDIUM/HIGH on DUST, OFFICE, NUKE: 55.9-59.9 FPS average.
- 1% lows: roughly 20-40 FPS; occasional hitches remain.

**60 FPS is a target, not a guarantee.** The 30 FPS fallback is comfortably met. Recommended on
this laptop: LOW at 75%, automatic quality on, antialiasing off, 60 FPS cap; POTATO if the counter
dips below 40.

## System requirements

- A WebGL-capable browser (Chromium tested; Firefox untested) and about 1 MB of disk.
- Omarchy with Game Vibes for the launcher integration; the standalone edition needs no Omarchy.
- Target hardware: 1366×768, Intel HD Graphics 6000 class GPU, 4 threads, 8 GB RAM.
- NVIDIA 920M, Windows and macOS are **not verified**.

## Installation

Game Vibes edition:

```bash
omarchy games vibes install https://github.com/QubnexLab/omarchy-strike-game
# then: Super + Space -> Game Vibes -> STRIKE
```

Standalone edition:

```bash
unzip strike-3.0.0-standalone.zip -d strike
# open strike/index.html in your browser
```

From this working copy: `omarchy-games-vibes-launch strike`.

## Files

| Path | What |
|---|---|
| `index.html` | the whole game |
| `icon.svg` | Game Vibes icon |
| `previews/` | map previews used by the menu (procedural fallback if missing) |
| `docs/` | GitHub Pages website |
| `assets/` | logo and banner |
| `screenshots/` | current screenshots; `screenshots/before/` keeps older ones |
| `README.md`, `CHANGELOG.md`, `PERFORMANCE.md`, `TESTING.md`, `KNOWN_ISSUES.md`, `MANUAL_TEST_CHECKLIST.md`, `STANDALONE.md`, `RELEASE_NOTES.md`, `CREDITS.md` | documentation |

## Development notes

- Single file architecture: `index.html` contains the full game; runtime data lives in
  `localStorage` under the `omarchy-game:strike:*` namespace.
- Debug hook: `window.__strike` exposes read-only state for automated tests.
- Automated tests were run with Playwright; hardware numbers come from the GPU-backed Omarchy
  browser. See [`TESTING.md`](TESTING.md).
- Manual checks that need a human are listed in [`MANUAL_TEST_CHECKLIST.md`](MANUAL_TEST_CHECKLIST.md).

## Credits

- three.js (MIT) - see [`LICENSE-THREEJS.txt`](LICENSE-THREEJS.txt).
- The Omarchy Game Vibes template frame (MIT, [omacom/omarchy](https://github.com/omacom/omarchy)).
- All STRIKE art, maps, textures and sounds are original and procedural. No Valve assets are used.
- Full credits: [`CREDITS.md`](CREDITS.md).

## License

STRIKE is MIT licensed - see [`LICENSE`](LICENSE). It is a fan-style original game, not affiliated
with Valve.
