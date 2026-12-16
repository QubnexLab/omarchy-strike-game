# TESTING

Build: STRIKE 2.5.0
Date: 2026-12-16
Hardware: Dell Inspiron 5558 (Intel i5-5250U, Intel HD Graphics 6000, 8 GB RAM, 1366x768 @ 60 Hz).
System: Omarchy / Arch Linux, Hyprland, running on battery during this session.

Two renderers were used and never mixed:

- **Hardware**: the GPU-backed `omarchy agent look` browser, which reported
  `ANGLE (Intel, Mesa Intel(R) HD Graphics 6000 (BDW GT3), OpenGL ES 3.2)`. Used for every
  performance number.
- **Software**: headless Playwright Chromium with SwiftShader. Used only for functional checks
  (menus, modes, physics, resource accounting), never for performance claims.

Legend: **PASS**, **FAIL**, **BLOCKED**, **NOT TESTED**.

## Results

| Area | Result | Evidence |
|---|---|---|
| Game startup from `file://` | PASS | title screen loads, no console errors |
| All 7 maps start | PASS | each map selected through the map cards and played |
| All 6 modes start | PASS | survival, time, explore, course, discover, collect |
| Exploration Challenge completion | PASS | 7/7 locations, "ALL LOCATIONS FOUND", record stored, +40 XP (debug-assisted teleport through the points; discovery uses the same proximity code exercised by normal movement) |
| Obstacle course completion | PASS | 9/9 checkpoints, "COURSE COMPLETE", record stored, +50 XP |
| Collection Challenge completion | PASS | 6/6 pickups, "ALL PICKUPS COLLECTED" (2.4 build; unchanged) |
| Platform physics | PASS | walked onto a 0.3 m platform, jumped onto a 0.6 m platform (2.4 build; unchanged) |
| Lazy map loading | PASS | one map built at startup; two-map cache after switching |
| Resource disposal | PASS | 35 switches: shared resources, textures and geometries stable after the first cycle |
| Collision consistency after LOD | PASS | 7 maps x POTATO/HIGH: 0 colliders without a visible solid mesh, identical counts |
| Distance LOD | PASS | instances past the distance are dropped from the instance matrices with hysteresis; essential geometry untouched |
| POTATO landmarks | PASS | at POTATO, landmark detail stays visible and only small trim is hidden |
| Actual map previews | PASS | all 7 `previews/*.jpg` load; procedural fallback used until loaded |
| Preview fallback when files are missing | PASS | with `previews/` absent, all 7 images fail gracefully and the cards keep their procedural previews (expected file-not-found console entries) |
| Crosshair options | PASS | thickness 4 px, opacity 0.4 and dot style applied |
| Left-handed viewmodel | NOT TESTED | setting applied in code, not visually inspected |
| Key rebinding | PASS | 18 actions listed; rebinding to a used key refused with a warning |
| Benchmark isolation | PASS | settings and map restored after a run and after Escape; profile untouched (verified on 2.4 and again on 2.5) |
| Benchmark diagnostics | PASS | 120 s option, max frame, >33/>50 ms counts, slowest frames, browser, cap, CSV export (JSON/CSV conversion code exercised) |
| Standalone edition | PASS | extracted to a clean folder and played: previews, round start, no console errors |
| Missing three.min.js | PASS | readable error screen with guidance, one failed request and one exception |
| Light theme | PASS | menu renders with the light palette |
| Keyboard menu navigation | PASS | arrow keys move focus when enabled (2.4 build; unchanged) |
| Focus-loss pause / restart / battery saver / fullscreen / antialias | PASS | verified in 2.4; code paths unchanged in 2.5 |
| Pointer lock | NOT TESTED | headless Chromium refuses it; unchanged from earlier releases |
| Audio by ear | NOT TESTED | headless machines have no audio output; buses are code-verified only |
| FPS limiter on hardware | NOT TESTED | benchmark runs deliberately use unlimited FPS |
| Exit to Game Vibes | NOT TESTED | needs manual interaction with the real window |
| Firefox | NOT TESTED | not installed; no browsers were installed |
| NVIDIA 920M comparison | BLOCKED | would need to change the running session's GPU configuration |
| 60 FPS target | NOT PROVEN | 60 Hz matrix averages near the vsync ceiling; 1% lows 20-37 FPS |
| 30-minute stability run | PASS | CITY, explore, 30 min, turning with the real ArrowRight key: JS heap 9.5 MB with one step to 10.1 MB then flat; textures 19, geometries 13, shared resources 41, all constant; no console errors. This measures the JavaScript heap and renderer counts, not total process RAM. |

## Frame consistency

2.4 vs 2.5, same session, 30 s runs: averages identical at the environment's 30 Hz cap
(battery power), P99 within 1 ms, 1% lows within noise. No regression and no measurable gain
in that capped session. See `PERFORMANCE.md`.
