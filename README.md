# STRIKE

A first-person arena shooter made for **Game Vibes** (Omarchy). You stand in a walled arena while enemy bots spawn in waves, walk toward you and shoot back. Clear a wave and the next one comes, bigger and stronger.

It is one HTML file: three.js draws the 3D world, the sound is synthesized with Web Audio, and the whole game plays offline from a file.

## Features

- First-person view with mouse aim (or keyboard-only with the arrow keys)
- 3 weapons, each with its own magazine and reserve ammo
- 4 bot types with different speed, size, health, range and damage
- 3 maps with different layouts and colours
- Endless waves that get harder
- Saved best score, kill feed, wave banner, hit markers
- Follows the desktop theme (dark and light), plays with sound on or off

## Weapons (press 1 / 2 / 3)

| Slot | Weapon | Magazine | Reserve | Rate | Notes |
|---|---|---|---|---|---|
| 1 | Pistol | 12 | 48 | semi-auto | fast, light recoil |
| 2 | Rifle | 30 | 90 | automatic | starting weapon |
| 3 | Sniper | 5 | 25 | slow | one-shot kill; right mouse scopes in |

- `R` reloads (each weapon reloads at a different speed).
- You can switch weapons mid-reload; the reload is cancelled.
- Reserve ammo for every weapon grows at the start of each new wave.

## Bots

| Bot | Colour | Health | Speed | Behaviour | Points |
|---|---|---|---|---|---|
| Rifler | red | 100 | normal | walks to mid range and shoots | 1 |
| Rusher | orange | 60 | very fast | small, closes in for close shots | 1 |
| Marksman | magenta | 80 | slow | keeps its distance, shows a laser sight before firing | 2 |
| Heavy | yellow | 200 | slow | big body, heavy hits, takes many shots | 3 |

- Body shots do 40 damage with the rifle; headshots do 100 (one shot).
- Each wave adds more bots, and their health grows a little.
- A bot shows a small health bar above its head after it is hit.

## Maps (press left / right on the title screen)

| Map | Look |
|---|---|
| DUST | sandy courtyard, wooden crates, barrels |
| OFFICE | blue floor, desk-like cover, tight corners |
| NUKE | green floor, a big central reactor block |

Crates and barrels block both you and bullets, so use them as cover.

## Waves and scoring

- Wave 1 starts with a few bots; every wave spawns more and tougher ones.
- At the start of a new wave you get +20 health and extra ammo.
- Score is points: rifler/rusher 1, marksman 2, heavy 3.
- Your best score is saved and shown in the top right.
- The game ends when your health reaches zero. The end screen shows the wave, points and kills.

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
| Esc / P | Pause, resume |
| M | Sound on or off |
| ? | Help |
| Q | Back to Game Vibes (when paused) |

## Install

Game Vibes installs games from a git repository that has `index.html` and `icon.svg` at the root, named `omarchy-<name>-game` so it installs as `<name>`.

```bash
omarchy games vibes install <repo-url>
```

Then open **Game Vibes** from the app launcher (Super + Space) and pick **STRIKE**.

Without Game Vibes, unzip the files into a folder inside a `vibes` directory that has `three.min.js` one level up, then open `index.html` in a browser.

## Share it

```bash
git clone <repo-url>
omarchy games vibes install <repo-url>
```

Or send the zip: unzip it into `~/Games/vibes/strike/`.

## Files

- `index.html` - the whole game, one file
- `icon.svg` - the Game Vibes icon
- `README.md` - this file

## Made with

- three.js 0.180 for the 3D drawing
- Web Audio for every sound (no audio files)
- The Omarchy Game Vibes template frame (screens, pause, restart, theming, back to the game list)
