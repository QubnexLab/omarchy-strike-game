# TESTING

Build: STRIKE 2.4.0
Date: 2026-12-16
Hardware: Dell Inspiron 5558 (Intel i5-5250U, Intel HD Graphics 6000, 8 GB RAM, 1366x768 @ 60 Hz).
System: Omarchy / Arch Linux, Hyprland.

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
| Course completion | PASS | 9/9 checkpoints, "COURSE COMPLETE", record stored, +50 XP |
| Collection completion | PASS | 6/6 pickups, "ALL PICKUPS COLLECTED", match summary |
| Platform physics | PASS | walked onto a 0.3 m platform, jumped onto a 0.6 m platform |
| Lazy map loading | PASS | one map built at startup; two-map cache after switching |
| Resource disposal | PASS | 35 switches: shared resources, textures and geometries stop growing after the first cycle |
| Collision consistency | PASS | 7 maps x POTATO/HIGH: 0 colliders without a visible solid mesh, identical counts |
| Benchmark isolation | PASS | settings and map identical before/after; profile seconds and matches unchanged |
| Benchmark interruption | PASS | Escape during a run restores settings and returns to the menu |
| Benchmark types | PASS | fixed (no resolution changes) and adaptive (3 changes recorded, final scale 0.85) |
| Benchmark statistics | PASS | synthetic: 60 Hz -> 59.9 FPS; 90x10 ms + 10x100 ms -> 52.6 FPS avg, 10 FPS 1% low |
| Settings overflow | PASS | scrolls at 1024x576; fits at 1280x720 and 1366x768; no page overflow |
| Menu panels and tabs | PASS | 8 panels and 6 settings tabs opened |
| Keyboard menu navigation | PASS | arrow keys move focus through the visible menu (setting on) |
| Focus-loss pause | PASS | window blur during play pauses the round |
| Restart from pause | PASS | restart returns to a fresh round (score 0) |
| Battery saver | PASS | pixel ratio 0.95 -> 0.60 while enabled, back after |
| Radar size / opacity | PASS | 160 px and 0.5 applied to the radar canvas |
| UI scale / high contrast | PASS | 1.2 scale and the contrast class applied |
| Settings export / import | PASS | exported JSON, changed FOV, imported: FOV 81 restored |
| Antialiasing state | PASS | saved on -> GL context antialias true after restart; saved off -> false |
| Fullscreen | PASS | F enters fullscreen, F again leaves it |
| Light desktop theme | PASS | menu renders with the light palette (bright background) |
| Profile migration | PASS | pre-2.4 profile kept its data, schema 3 fields filled |
| Hardware benchmark matrix | PASS | 19 runs, see PERFORMANCE.md |
| 15-minute stability run | PASS | NIGHT, explore, 15 min: heap flat at 9.5 MB, textures 14, geometries 13, shared 32, no errors |
| 60 FPS target | NOT PROVEN | averages near the 60 Hz vsync ceiling; 1% lows 20-37 FPS |
| Exploration completion | NOT TESTED | mode started, completion not driven |
| Pointer lock | NOT TESTED | headless Chromium does not grant it; unchanged from earlier versions |
| Audio by ear | NOT TESTED | headless machines have no audio output; buses are code-verified only |
| FPS limiter on hardware | NOT TESTED | benchmark runs deliberately use unlimited FPS |
| Game Vibes exit behavior | NOT TESTED | needs the real Game Vibes window |
| NVIDIA 920M comparison | BLOCKED | would need to change the running session's GPU configuration |
