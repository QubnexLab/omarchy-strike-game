# STRIKE 3.0.0

**Classic Graphics. Smooth Performance. Built for Low-End PCs.**

The first stable release: a lightweight, offline, original arcade FPS for Omarchy Game Vibes,
built for old laptops such as the Dell Inspiron 5558 with Intel HD Graphics 6000.

## Highlights

- **7 original maps** - DUST, OFFICE, NUKE, WAREHOUSE, CITY, TRAINING, NIGHT.
- **6 game modes** - Survival, Time Challenge, Free Exploration, Obstacle Course,
  Exploration Challenge, Collection Challenge - with per-map/mode records and medals.
- **Built for low-end hardware** - instanced scenery, Lambert world shading, small cached
  procedural textures, distance LOD, lazy map loading, four presets and automatic quality.
- **Fully offline** - no server, npm, CDN or account; one HTML file plus local three.js.
- **Accessible** - reduced motion, high contrast, HUD/UI scaling, crosshair options, 18 rebindable
  actions, keyboard menu navigation, optional gamepad.
- **Honest benchmark** - fixed or adaptive quality, percentiles, 1% lows, max frame time, slow
  frame counts, JSON/CSV export, isolated from your settings and profile.

## Downloads

| Edition | Asset | Use |
|---|---|---|
| Game Vibes | `strike-3.0.0-game-vibes.zip` | Omarchy with Game Vibes (shared `three.min.js`) |
| Standalone | `strike-3.0.0-standalone.zip` | Anywhere; three.js included (MIT) |

SHA-256 checksums are in `SHA256SUMS`.

## Performance

Measured on the Dell Inspiron 5558, Intel HD Graphics 6000, 1366x768 at 60 Hz (LOW 75%):

- 58.4-59.7 FPS average across all seven maps; 55.9-59.9 across DUST/OFFICE/NUKE at
  POTATO/LOW/MEDIUM/HIGH.
- 1% lows around 20-40 FPS: occasional hitches remain.

**60 FPS is a target, not a locked guarantee.** The 30 FPS fallback is comfortably met.
See `PERFORMANCE.md` for every run.

## Verification

- Owner-verified on the actual desktop: pointer lock and mouse camera, audio and mute, exit to
  Game Vibes and relaunch.
- Agent-verified: pause/resume, standalone offline execution, both packages, all maps and modes,
  resource stress, collision audit, profile migration/import, interface layouts at three sizes.
- Not verified: physical gamepad, Firefox, NVIDIA 920M.

See `TESTING.md`, `KNOWN_ISSUES.md` and `MANUAL_TEST_CHECKLIST.md`.

## Install

- Game Vibes: `omarchy games vibes install <repo-url>`, then launch STRIKE.
- Standalone: unzip and open `index.html` (see `STANDALONE.md`).

## License

STRIKE is MIT licensed (`LICENSE`). three.js is MIT (`LICENSE-THREEJS.txt`). The Omarchy Game
Vibes template frame is MIT. No Valve assets are used; the game is not affiliated with Valve.
