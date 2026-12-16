# STRIKE 2.3

Classic FPS. Modern Polish. Built for Low-End PCs.

A lightweight, offline, first-person arena shooter for **Game Vibes** (Omarchy), designed for old laptops such as a Dell Inspiron 5558 (Intel i5-5250U, Intel HD 6000, 1366×768, 8 GB RAM). One HTML file, three.js, Web Audio, no network.

## What is new in 2.3

- Natural environment palette separated from the desktop theme, with per-map skies.
- More architecture and props on DUST, OFFICE and NUKE (second decoration pass).
- Corrected benchmark statistics (single measured window, monotonic timestamps, consistent 1% low).

## What is new in 2.2

- Fixed frame scheduling: simulation time and render scheduling are separate clocks, so time is counted once.
- Built-in benchmark panel with JSON export (average FPS, median/p95/p99 frame time, 1% low, draw calls, triangles).
- Antialiasing off by default, adaptive resolution no longer saved as a preference, strict FPS-limit validation.
- Space jumps, Enter fires (keyboard); clear separation from menu keys.

## What is new in 2.1

- FPS limit (30 / 45 / 60 / unlimited), menu throttling, battery saver, optional antialiasing at startup.
- Jump (Space), crouch, sprint, radar minimap, reduced-motion option, viewmodel colour, match history.
- Automatic pause when the window loses focus, 60 Hz simulation.

## What is new in 2.0

- **Main menu** with PLAY, SELECT MAP, SETTINGS, PROFILE, CONTROLS and EXIT, plus the classic dark PC-game look.
- **Graphics presets** (POTATO / LOW / MEDIUM / HIGH) with resolution scale, shadows, draw distance and decoration detail, plus **automatic quality** that lowers resolution when frame time rises and restores it when there is headroom.
- **Settings persistence** (versioned and validated), export/import as JSON, reset to defaults.
- **Player profile**: name, level and XP, kills, matches, playtime, maps played and achievements, saved locally.
- **Game modes**: SURVIVAL (endless waves), TIME CHALLENGE (2 minutes), FREE EXPLORATION (no opponents), plus EASY / NORMAL / HARD difficulty.
- **HUD upgrades**: map name, wave or timer, weapon name and ammo, FPS counter option, custom crosshair colour and size, HUD scale.
- **Movement**: sprint (Shift) and crouch (C) with a smooth camera height change, crouch accuracy bonus and lower chance to be hit.
- **Map detail layers** for DUST (desert town), OFFICE (commercial office) and NUKE (industrial facility), hidden on the potato preset.
- **Batched HUD updates** (DOM only touched when a value changes), per-sound volume control, low ambience wind loop.
- Fullscreen (F), mouse sensitivity, invert Y and field of view settings.

## System requirements

- A WebGL browser (Chromium/Firefox) and a desktop with Omarchy for the launcher integration.
- Tested target: 1366×768, 60 Hz, Intel HD Graphics 6000, Intel i5-5250U, 8 GB RAM.
- No server, no npm, no internet needed to play.

## Recommended settings for a Dell Inspiron 5558

- Preset **LOW** (0.75 render scale, shadows off) or **POTATO** if the FPS counter shows less than 40.
- Keep **automatic quality** on.
- FPS counter on while tuning.

## Installation

```bash
omarchy games vibes install <repo-url>
```

Then open **Game Vibes** from the app launcher (Super + Space) and pick **STRIKE**. Without Game Vibes, unzip the files into a folder inside a `vibes` directory that has `three.min.js` one level up, then open `index.html`.

## Controls

| Key | Action |
|---|---|
| W A S D | Move and strafe |
| Arrow keys | Turn and walk, without a mouse |
| Mouse | Aim (click to lock the pointer) |
| Left click / Space | Fire |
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

On the title screen, ← → change the map.

## Weapons

| Slot | Weapon | Magazine | Notes |
|---|---|---|---|
| 1 | Pistol | 12 | semi-auto |
| 2 | Rifle | 30 | automatic, starting weapon |
| 3 | Sniper | 5 | one-shot kill, right mouse scopes |

## Bots

Rifler (red), Rusher (orange, fast and close), Marksman (magenta, keeps distance, laser sight), Heavy (yellow, big and tough). Points: 1 / 1 / 2 / 3.

## Maps

DUST, OFFICE and NUKE, each with its own colour scheme, cover and decoration layer.

## Graphics presets

| Preset | Render scale | Shadows | Notes |
|---|---|---|---|
| POTATO | 50% | off | minimum detail, decor hidden |
| LOW (default) | 75% | off | recommended for this laptop |
| MEDIUM | 85% | on | more detail |
| HIGH | 100% | on | native resolution |

## GPU troubleshooting

The game runs on whatever WebGL renderer the browser picks. On this laptop that is normally Mesa Intel HD Graphics 6000. If the FPS counter shows a very low number, check that hardware acceleration is on in the browser, lower the preset, or set the render scale to 50%. The NVIDIA 920M with nouveau is not assumed to be faster.

## Sharing

The game is shared as a git repository with `index.html` and `icon.svg` at the root, named `omarchy-<name>-game`. See `screenshots/` for pictures.

## Performance

See `PERFORMANCE.md` for measured numbers and their limits, and `CHANGELOG.md` for the change list.

## Files

- `index.html` - the whole game
- `icon.svg` - the Game Vibes icon
- `README.md`, `CHANGELOG.md`, `PERFORMANCE.md` - docs
- `screenshots/` - menu, settings, maps, profile and the three maps

## Credits

- three.js 0.180 for 3D rendering.
- Web Audio for every sound (no audio files).
- The Omarchy Game Vibes template frame (screens, pause, restart, theming, back to the game list).
- All art is procedural and original; no Valve assets are used.
