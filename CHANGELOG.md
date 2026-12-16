# CHANGELOG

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
