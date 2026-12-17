# TESTING

Build: STRIKE 3.0.0
Date: 2026-12-16
Hardware: Dell Inspiron 5558 (Intel i5-5250U, Intel HD Graphics 6000, 8 GB RAM, 1366x768 @ 60 Hz).
System: Omarchy / Arch Linux, Hyprland. The 2.6 benchmarks ran on **AC power** with the display at
60.016 Hz; the earlier 2.5 comparison ran on battery, when the browser delivered 30 Hz.

Two renderers were used and never mixed:

- **Hardware**: the GPU-backed `omarchy agent look` browser, which reported
  `ANGLE (Intel, Mesa Intel(R) HD Graphics 6000 (BDW GT3), OpenGL ES 3.2)`. Used for every
  performance number.
- **Software**: headless Playwright Chromium with SwiftShader. Used only for functional checks
  (menus, modes, physics, resource accounting), never for performance claims.

Legend: **PASS**, **FAIL**, **BLOCKED**, **NOT TESTED**. Test kinds: (A) automated,
(D) debug-assisted, (M) manual, (H) real hardware.

## STRIKE 3.0.0 owner-verified manual checks

Recorded from the owner's answers on the actual desktop (2026-12-17). No code changed
after 2.6.0-rc.2, so the RC.2 automated results below still apply.

| Check | Verified by | Result |
|---|---|---|
| Pointer lock, mouse camera, Esc pause, RESUME re-locks | owner | PASS |
| Audio: gunshots, menu clicks, ambience, music pad, mute | owner | PASS |
| Exit to Game Vibes and relaunch keeps profile and settings | owner | PASS |
| Pause/resume round trip (playing -> paused -> playing -> menu) | agent, headless | PASS |
| Standalone offline execution (paths with spaces) | agent | PASS |
| Physical gamepad | - | NOT TESTED |
| Firefox | - | NOT TESTED |
| NVIDIA 920M | - | BLOCKED |

## STRIKE 2.6.0-rc.1 results

| Area | Kind | Result | Evidence |
|---|---|---|---|
| Startup from `file://` | A | PASS | title screen, no console errors |
| All 7 maps start | A | PASS | each map selected through the cards and played |
| All 6 modes start | A | PASS | survival, time, explore, course, discover, collect |
| Course countdown and medal | A/D | PASS | banner 3-2-1-GO, timer starts after it, 9/9 checkpoints, GOLD MEDAL, +50 XP |
| Course best time in HUD | A/D | PASS | progress line with checkpoint count and timer |
| Exploration completion | A/D | PASS | 7/7 locations, "ALL LOCATIONS FOUND", record, +40 XP |
| Collection completion | A/D | PASS | 6/6 pickups (2.4 build, code unchanged) |
| Platform physics | A | PASS | walked onto 0.3 m, jumped onto 0.6 m platforms |
| Lazy loading and cache | A | PASS | one map at startup, two cached |
| Resource stress: 70 switches | A | PASS | shared 41, textures 23, geometries 13, heap 16.3 MB, bounded |
| Resource stress: 25 restarts | A | PASS | counts unchanged |
| Resource stress: 5 benchmark cancellations | A | PASS | counts bounded (32/20/12 after the cache settled), no errors |
| Collision consistency after LOD | A | PASS | 7 maps x POTATO/HIGH: 0 colliders without a visible solid mesh |
| Distance LOD | A | PASS | far instances dropped from the matrices with hysteresis |
| POTATO landmarks | A | PASS | landmark detail visible, small trim hidden |
| Actual map previews | A | PASS | 7 images load; procedural fallback when they are missing (tested with a copy without `previews/`) |
| Interface themes | A | PASS | 5 themes + classic apply the expected classes and accents (#e0af68, #7aa2f7, #d8d8d8, #9ece6a, #ffff00) |
| Crosshair customization and reset | A | PASS | thickness 4 px, opacity 0.4, dot style; reset restores 2 px / 0.9 / 26 px |
| Left-handed viewmodel | A | PASS | active gun X mirrored (+0.32 -> -0.32) |
| Key rebinding + conflict refusal | A | PASS | 18 actions, duplicate key refused with a warning, restore defaults |
| Profile export/import | A | PASS | exported JSON, imported XP 777 (memory and storage), corrupt JSON and version 99 refused with messages |
| Adaptive quality information | A | PASS | requested/effective scale, target, preset, battery limit, recent list |
| Gamepad, synthetic input | A | PASS | mock pad: connected status, dpad focus, A confirm, left stick movement (blocked after 0.5 m by a prop), right stick turn (0.81 rad) |
| Gamepad, physical hardware | - | NOT TESTED | no controller available |
| Benchmark isolation and cancellation | A | PASS | settings and map restored; profile untouched |
| Benchmark diagnostics and CSV | A | PASS | max frame, >33/>50 ms counts, slowest frames, browser, cap, CSV conversion |
| Standalone package | A | PASS | extracted to a clean folder, played, 7 previews, no errors |
| Missing `three.min.js` | A | PASS | readable error screen with guidance, one exception |
| Light desktop theme | A | PASS | renders with the light palette |
| 60 Hz environment on AC | H | PASS | median frame time 16.7 ms; AC online, display 60.016 Hz |
| 60 FPS target | H | NOT PROVEN | averages 56-60; 1% lows 14-41 across runs |
| Pointer lock | - | NOT TESTED | headless browser refuses it; needs a manual gesture |
| Audio by ear | - | NOT TESTED | no audio output available to the agent |
| Firefox | - | NOT TESTED | not installed |
| NVIDIA 920M | - | BLOCKED | would need to change the running session's GPU configuration |
| Exit to Game Vibes | - | NOT TESTED | needs manual interaction with the real window |
| 30-minute stability run | A | PASS (2.5 build) | not repeated in 2.6; 2.6 changes are input/UI only |

### 2.6.0-rc.2 additions

| Area | Kind | Result | Evidence |
|---|---|---|---|
| Paired DUST runs, RC.1 vs RC.2 | H | PASS | 60 Hz, averages 59.8-60.0 for both, 1% lows RC.2 46.5/47.0 vs RC.1 35.5/52.1 (within repeat spread) |
| All 7 maps and 6 modes repeated | A | PASS | every map and mode starts |
| Resource stress repeated | A | PASS | 70 switches + 25 restarts + 5 benchmark cancellations: shared 31-32, textures 18-19, geometries 13, heap 9.5 MB flat |
| Corrupted settings | A | PASS | falls back to LOW 75%, game runs |
| Corrupted profile | A | PASS | falls back to the base profile, no crash |
| Newer saved profile version | A | PASS | known fields kept (name NEWER, xp 5), version normalized, no crash |
| Interface audit at 1024x576, 1280x720, 1366x768 | A | PASS | title, pause and summary fit; settings content scrolls |
| Power/cadence reporting | A | PASS | result records power state and cadence; 60.2 Hz reported on the 60 Hz run |
| Pointer lock / audio listening / physical gamepad / Firefox / Game Vibes exit | - | MANUAL VERIFICATION REQUIRED or NOT TESTED | see `MANUAL_TEST_CHECKLIST.md` |

## Environment note: the 30 Hz limitation

A 30 Hz browser cadence was observed twice: first while the laptop was on battery (2.5
comparison), later in an AC-powered session (RC.2 batch). Read-only checks ruled out the game,
the display mode (60.02 Hz) and the FPS limiter (the benchmark forces an unlimited cap); the
same builds reach 60 Hz in other sessions. It is therefore a browser/compositor scheduling
behaviour whose trigger is not proven. The benchmark now records the measured cadence and the
power state rather than assuming a cause.

## Frame consistency

See `PERFORMANCE.md`. The 60 Hz comparison of 2.4, 2.5 and 2.6 gives median averages of
59.8 / 58.6 / 59.8 FPS and median 1% lows of 35.2 / 25.2 / 36.3 FPS. Run-to-run spread is larger
than the differences between builds, so this does not prove 2.6 is faster; it shows no regression
and the most consistent repeated DUST samples.

## Manual checks

Items that need a human are listed in `MANUAL_TEST_CHECKLIST.md`.
