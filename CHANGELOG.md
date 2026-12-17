# CHANGELOG

## 3.0.0

First stable release. No gameplay, rendering or simulation changes since 2.6.0-rc.2; this entry marks the release and records the verification.

### Verified
- Owner-verified on the actual desktop: pointer lock and mouse camera, Esc pause and resume, all audio including music and mute, exit to Game Vibes and relaunch with profile and settings intact.
- Agent-verified: pause/resume round trip, standalone offline execution, both packages extract and run (including a path with spaces), 7 map previews, settings persistence.
- Automated regression results from 2.6.0-rc.2 still apply (unchanged code): all 7 maps and 6 modes, resource stress, collision audit, benchmark isolation.

### Not verified (optional, documented)
- Physical gamepad, Firefox, NVIDIA GeForce 920M.

### Known limitations
- 60 FPS is not permanently locked; see `KNOWN_ISSUES.md`.

## 2.6.0-rc.2

### Added
- Benchmark power information (optional Battery Status API) and a measured cadence field. When frames arrive below about 40 Hz the result says so and states that this is not the game's FPS limiter; no cause is assumed.

### Changed
- Version 2.6.0-rc.2. No gameplay or render-path changes.

### Verified
- Paired DUST runs of RC.1 and RC.2 under identical conditions: identical within run-to-run noise.
- All seven maps and all six modes start; resource stress and interface checks repeated.
- The 30 Hz browser cadence was observed both on battery and on AC, so it is not attributed to power state.

## 2.6.0-rc.1

### Added
- Optional Gamepad API support: standard mapping, adjustable dead zone and sensitivity, connection status, menu navigation. Keyboard and mouse remain fully supported.
- Six interface themes: classic (desktop theme), desert amber, industrial blue, monochrome, retro green and high contrast.
- Profile export/import (versioned JSON, validated, confirmation before replacing) and a separate profile reset.
- Adaptive quality information: requested and effective render scale, FPS target, preset, battery limit and recent adjustments.
- Crosshair reset, objective medals (gold for a new record, silver within 10% of the best, bronze otherwise), a 3-2-1 countdown on the obstacle course and the best time in the HUD.
- Release documentation: `RELEASE_NOTES.md`, `KNOWN_ISSUES.md`, `CREDITS.md`, `MANUAL_TEST_CHECKLIST.md`.

### Changed
- Version 2.6.0-rc.1.

### Verified
- 70 consecutive map switches, 25 restarts and 5 benchmark cancellations: shared resources, textures and geometries stay bounded and the JS heap stays flat.
- Interface themes apply exactly; profile import succeeds, corrupted JSON and newer profile versions are refused with a message.
- Synthetic gamepad input moves, turns, navigates menus and confirms.
- Course countdown, medal and record.
- 60 Hz benchmark comparison of 2.4, 2.5 and 2.6 on AC power; see `PERFORMANCE.md`.

### Not tested
- Physical gamepad, audio by ear, pointer lock, Firefox and the NVIDIA 920M.

## 2.5.0

### Added
- Distance-based LOD for nonessential decoration: far instances are dropped at 2 Hz with 6 m hysteresis. Essential geometry is never affected.
- Actual STRIKE map previews in `previews/` (480x270 JPEG), loaded lazily with the procedural preview as a fallback.
- Crosshair thickness, opacity and dot style; left-handed viewmodel.
- Full keyboard remapping for movement, actions, weapon slots, pause, help, mute and exit, with conflict detection, warnings and RESTORE DEFAULTS.
- Benchmark diagnostics: 120 s runs, maximum frame time, frames over 33 ms and 50 ms, the five slowest frames with timestamps, browser string, FPS cap and CSV export.
- Standalone offline edition (`strike-standalone.zip`) with three.js included, `STANDALONE.md` and `LICENSE-THREEJS.txt`.
- Static POTATO menu background: the 3D menu scene is not re-rendered while it idles.

### Changed
- POTATO keeps landmark decoration (signs, lights, plants, large furniture) instead of hiding all detail.
- Map textures are uploaded and shader programs compiled while a map loads, not during play.
- Hot paths (line of sight, bot fire, player shots, sphere tests, radar colours) no longer allocate per call.
- Noise buffers are cached instead of rebuilt for every sound.

### Verified
- 2.4 vs 2.5 frame consistency (same machine and session, 30 s runs): identical averages at the environment's 30 Hz cap, P99 within 1 ms, 1% lows within noise. No regression; no measurable gain in this capped session.
- Collision audit unchanged after LOD: 7 maps x POTATO/HIGH, 0 invisible colliders.
- All 7 maps and all 6 modes start; the Exploration Challenge completed 7/7 with a record and XP.
- All 7 map previews load; a conflicting rebind is refused with a warning.
- Missing preview images fall back to the procedural previews without breaking the menu.
- A 30-minute CITY exploration run kept the JS heap (9.5 -> 10.1 MB, then flat), textures (19), geometries (13) and shared resources (41) constant.
- The standalone package was extracted and played with no console errors.
- A missing `three.min.js` shows a readable error screen with guidance and a single exception.

### Not implemented
- Gamepad support: no controller was available to test it.

## 2.4.0

### Added
- Four new maps: WAREHOUSE, CITY, TRAINING and NIGHT (seven total).
- Three objective modes: OBSTACLE COURSE (ordered checkpoints, timed), EXPLORATION CHALLENGE (find every marked location) and COLLECTION CHALLENGE (gather pickups in 90 s), with per-map personal records.
- Platform physics: raised geometry can be stepped onto, jumped onto and fallen from (the TRAINING course).
- Lazy map loading with a two-map cache, shared resource reference counting and safe disposal.
- Procedural material library: 15 cached canvas textures plus instanced scenery.
- Redesigned main menu (left navigation, featured map preview, map cards, mode cards, statistics, customization).
- Settings tabs (Graphics, Controls, Audio, Interface, Accessibility, Advanced) with scrolling.
- Pause menu (resume, restart, settings, controls, main menu, exit).
- Match summary (map, mode, score, session time, best-score status, XP earned, achievements, average FPS).
- Audio buses (master/effects/ambience/interface/music), per-map ambience, optional original music pad, cached noise buffers, achievement and completion cues.
- Rebindable keys for jump, fire, reload, sprint, crouch and weapon slots.
- Profile schema 3 with map statistics, per-map/mode records and safe migration from older profiles.
- Developer auto-benchmark launch mode (`#bench=<seconds>&type=fixed|adaptive&map=DUST&preset=low&scale=75`), used for hardware measurement.
- Loading indicator for menu-driven map changes.

### Fixed
- Benchmark runs are now isolated: map, mode, difficulty, FPS limit, preset, render scale, adaptive state and audio are snapshotted and restored; nothing is saved and the profile is untouched, including on stop or interruption.
- Benchmark has fixed and adaptive types; adaptive runs record every resolution change; results describe the configuration used during the run.
- Solid decorations are part of the always-visible world group, so no preset can hide geometry that still collides.
- Resource ownership: nested texture acquires belong to their parent material, so evicting one map can never dispose a texture still used by another.
- Settings panels scroll; every control is reachable at 1366x768, 1280x720 and 1024x576.
- Mute key updates the audio buses.
- README controls corrected (Space jumps, Enter fires, mouse aim).
- Chip highlighting now works (chips carry their value).

### Verified
- Real hardware matrix on Intel HD Graphics 6000, 1366x768, 15 runs (3 maps x 5 presets) plus the 4 new maps at LOW 75%: averages 55.9-59.9 FPS (vsync ceiling 60), 1% lows 20.5-37.2. See PERFORMANCE.md.
- Collision audit: for all 7 maps at POTATO and HIGH, every collider has a visible solid mesh above it and collider counts are identical across presets.
- 35 consecutive map switches: shared resources, textures and geometries stop growing after the first cycle.
- All 7 maps and all 6 modes start through the UI; course completion (9/9 checkpoints) and collection completion work and store records.
- Profile migration from a pre-2.4 profile keeps its data and fills the new fields.

### Not implemented (execution budget)
- Distance-based LOD, POTATO-specific simplified character models, extra cosmetic schemes, and the full embedded map screenshots (map previews are drawn procedurally from each map's palette).
- A locked 60 FPS without dips is not proven; see PERFORMANCE.md.

## 2.3.0

### Fixed
- Benchmark statistics now come from one retained window of monotonic `performance.now()` timestamps: average FPS is frames / measured seconds (the 13.2 FPS reading for 100 frames in 10 s was wrong because warmed-up frames were dropped without recomputing the window), and 1% low uses the slowest 1% of frames. `benchStats` is exposed for synthetic tests.

### Changed
- The 3D world now uses a natural WORLD palette (sandstone, plaster, wood, metal, rust, hazard yellow, sky) independent of the Omarchy desktop theme; the UI and HUD keep the theme palette.
- Each map has its own sky and fog colour (daylight desert, indoor office, industrial grey), so the arena no longer sits on a themed background.
- Floor, crate, wall, barrel and decoration materials are now natural colours.
- Added a second decoration pass for all three maps: desert gate, windows, second market stall, wooden door and sign; office chairs, cabinets, plants, posters, wall clock and partitions; industrial pipes, supports, container, machinery panels, cable conduits and crates.

### Verified
- Syntax check, full load with no console errors, DUST and NUKE screenshots inspected on the GPU-backed renderer, OFFICE inspected from four viewpoints in the headless browser (44 draw calls, 582 triangles at LOW, no console errors).
- Synthetic benchmark timings: steady 60 Hz -> 59.9 FPS; 90 fast + 10 slow frames -> 52.6 avg / 10 FPS 1% low; hitching sample consistent.

### Not implemented (execution budget)
- Lazy map loading, new maps (WAREHOUSE, CITY, TRAINING, NIGHT), menu redesign, additional modes, audio volume categories, real-hardware re-benchmark at 1366x768.


## 2.2.0

### Fixed
- Frame scheduling: simulation and render scheduling now use independent clocks. Elapsed time is counted once (the old carry-over fed skipped time into the simulation delta a second time).
- Render limiting now skips only draw/render. Input and the fixed-step simulation always run, so menus stay responsive and timers stay accurate.
- 1% low FPS in the benchmark used the fastest frames instead of the slowest.
- Adaptive resolution is a separate runtime multiplier: it is never saved as a preference and respects battery saver.
- Automatic quality targets the selected FPS cap, so a 30 FPS cap is not mistaken for slow hardware.
- Antialiasing is OFF on fresh installs and ON only when explicitly saved; it applies at startup (restart required).
- FPS limit values are validated (0, 30, 45, 60 only).
- Space (jump) and Enter (keyboard fire) are separate; Space no longer fires.
- HUD score is written to the DOM only when it changes.

### Added
- Built-in benchmark panel (main menu > BENCHMARK): duration and map choice, renderer and drawing buffer info, START/STOP, JSON export with average FPS, median/p95/p99 frame time and 1% low.
- `__strike.stats()` read-only snapshot for automated tests.
- 2.2 branding.

### Verified
- Simulation timing: the 2-minute Time Challenge clock lost exactly 10.0 s over 10.1 s of real time.
- Benchmark smoke test: 10 s on DUST (explore), 100 rendered frames, JSON exported.
- Full load with no console errors.

### Not implemented (execution budget)
- Lazy map loading, additional maps, DUST/OFFICE/NUKE visual overhaul, menu/HUD redesign, new game modes, audio overhaul, full settings category split, 1366x768 benchmark matrix, extended stability run.


## 2.1.0

### Added
- Frame-level fixes (now permitted by the project owner):
  - FPS limit: 30 / 45 / 60 / unlimited, with carry-over so the average matches the cap.
  - Menu rendering throttled to 30 Hz.
  - Battery saver (caps at 30 FPS and 0.6 render scale).
  - Antialiasing read from the saved settings at startup (restart to apply).
  - 60 Hz fixed simulation instead of 120 Hz.
- Jump with gravity (Space; Space also fires while the pointer is not locked).
- 2D radar minimap (canvas, 10 Hz): map outline, bots, player arrow, toggle in settings.
- Reduced motion setting, viewmodel colour choice, glove/hand meshes on the viewmodels.
- Match history (last 10 matches) in the profile panel.
- Automatic pause when the window loses focus or becomes hidden.
- Real-hardware benchmark attempt on the Intel HD 6000 (see PERFORMANCE.md).

### Changed
- Space is now both the keyboard fire key and the jump key.
- `PERFORMANCE.md` now separates real-GPU numbers from software-rendered comparisons.

### Not implemented (documented honestly)
- Additional maps (WAREHOUSE, CITY, TRAINING, NIGHT) and lazy map loading.
- Obstacle-course mode, exploration challenges, large map preview images in the menu.
- Separate music/UI/ambience volume categories (only effects and ambience exist).
- GPU switching test between Intel and NVIDIA.


## 2.0.0

### Added
- Main menu (PLAY, SELECT MAP, SETTINGS, PROFILE, CONTROLS, EXIT) with panels instead of the old title screen.
- Graphics presets POTATO / LOW / MEDIUM / HIGH (resolution scale, shadows, draw distance, decoration detail).
- Automatic quality scaling from measured frame time, with hysteresis and cooldown, can be disabled.
- Settings persistence with versioning, validation of corrupted values, export/import as JSON and reset.
- Player profile: name, level, XP, kills, matches, playtime, maps played, achievements (six), all local.
- Game modes: SURVIVAL, TIME CHALLENGE (120 s) and FREE EXPLORATION, plus EASY / NORMAL / HARD difficulty.
- HUD: map name, wave or timer, weapon name and ammo, optional FPS/frame-time/draw-call counter, configurable crosshair colour and size, HUD scaling 75-150%.
- Movement: sprint (Shift), crouch (C) with smooth eye-height change, smaller spread and lower chance to be hit while crouched.
- Fullscreen toggle (F).
- Settings for field of view, mouse sensitivity and inverted Y axis.
- Decoration layer per map (DUST arches, awning and market, OFFICE reception, desks and lights, NUKE pipes, machinery and hazard marks), with colliders for solid pieces.
- Per-sound volume control for in-game effects, low wind ambience loop.
- `window.__strike` read-only test hook for automated checks.
- `PERFORMANCE.md` and this changelog, `screenshots/` folder.

### Changed
- Every in-game sound goes through volume-aware wrappers.
- HUD updates are batched: DOM is written only when a value changes.
- Wave display moved to the draw loop so it can show a timer or exploration mode.
- Bots score points (marksman 2, heavy 3) and give XP.
- New STRIKE icon (dark tile, accent crosshair, red centre).
- Default graphics preset is LOW for this laptop.

### Fixed
- Map name element could be missing after the menu rewrite (guarded).
- Buttons no longer keep focus, so Space does not re-press them while starting a round.
- Typing in a settings field no longer reaches the game keys.

### Not implemented (documented honestly)
- FPS cap (30/45/60/unlimited): would require editing the template's frame loop, which is kept intact.
- Antialiasing toggle: fixed at renderer creation by the template frame.
- Radar/minimap, jumping, extra maps (WAREHOUSE/CITY/TRAINING/NIGHT), team mode, match history, daily challenges, background music, first-person hands.
