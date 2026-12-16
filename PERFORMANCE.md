# PERFORMANCE

Measured on the Dell Inspiron 5558 (Intel i5-5250U, 8 GB RAM, 1366×768, Omarchy, Hyprland).

## Important limitation

The automated test browser available to the agent (headless Chromium driven by playwright) reports:

    renderer = ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero)), SwiftShader driver)

That is **software rendering**, not the Intel HD Graphics 6000. So the numbers below are useful for **before/after comparison only** and are not what the game will do on the real GPU. The real GPU was verified separately with glmark2 (score 1133, Mesa Intel HD Graphics 6000, OpenGL 4.6).

## Benchmark procedure

- Same browser, same window size, `#seed=1`, 10-second `requestAnimationFrame` samples.
- Old build = git commit `a0fe4b2` (STRIKE 1.x), run from a copy beside `three.min.js`.
- New build = STRIKE 2.0, automatic quality disabled, preset set explicitly.
- Metrics: average FPS, worst frame time, draw calls and triangles from `renderer.info`.

## Results (software renderer)

| Scene | Avg FPS | Worst frame | Draw calls | Triangles |
|---|---|---|---|---|
| OLD build, title screen | 3.6 | 350 ms | 30 | ~1,000 |
| NEW build, title, LOW (0.75) | 9.0 | - | - | - |
| NEW build, title, POTATO (0.50) | 17.9 | - | - | - |
| NEW build, in game, LOW (0.75) | 8.5 | - | 50 | 2,318 |
| NEW build, in game, POTATO (0.50) | 15.9 | 83 ms | 50 | 2,318 |

- LOW is about **2.4× the old frame rate**, POTATO about **4.7×**, in the same software environment.
- Draw calls rose from 30 to 50 because the bot models are more detailed (helmet, arms, legs, backpacks, health bars) and the gun viewmodels now have three separate models.
- Triangles stay around 2,300, far below the 80,000 budget.
- Texture memory: 3 textures uploaded at start (procedural canvas textures), far below the 64 MB budget.
- The full game is one 60 KB HTML file (plus the shared three.min.js), far below the 20 MB target.

## What was optimized

- **Resolution scale** (renderer pixel ratio 0.5-1.0) - the largest win on a fill-rate limited GPU.
- **Shadows off by default** on LOW/POTATO (dynamic shadow map pass removed).
- **Draw distance and fog** tied to the preset.
- **Decoration layer** (arches, furniture, machinery) hidden on POTATO.
- **HUD batching**: DOM text and classes only written when a value changes, instead of every frame.
- **Fixed 120 Hz simulation with delta clamping** (already in the template) plus a capped catch-up.
- **Shared geometry and materials** for map, bots, guns, tracers, lasers and sparks; pools instead of allocations per shot.
- **Automatic quality** with hysteresis (4 s cooldown down, 8 s up) so resolution does not oscillate.

## Unavailable metrics

- GPU usage and real-hardware FPS: not measurable from the headless software renderer without changing system configuration.
- 1% low FPS: not computed; only the worst frame time is reported.
- JavaScript heap vs process RAM: only the browser default was observed, no leak was measured over a 10-second run.

## Budgets

| Budget | Target | Measured |
|---|---|---|
| Frame rate (real GPU) | 60 preferred, 30 minimum | cannot be measured here |
| Draw calls (LOW) | < 100-150 | 50 |
| Triangles | < 80,000 | 2,318 |
| Texture memory | < 64 MB | ~3 small procedural textures |
| Distribution size | < 20 MB | index.html ~60 KB + three.min.js |
