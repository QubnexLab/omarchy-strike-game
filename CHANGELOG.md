# CHANGELOG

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
