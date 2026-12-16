# PERFORMANCE

Measured on the Dell Inspiron 5558 (Intel i5-5250U, Intel HD Graphics 6000, 8 GB RAM, 1366x768 @ 60 Hz, Omarchy, Hyprland).

## Real hardware (Intel HD 6000, Mesa, OpenGL 4.6)

The Game Vibes desktop session was verified with a real screenshot (grim) showing STRIKE running.
In-game FPS was read from the game's own FPS counter (temporarily forced on, then reverted) through the
GPU-backed `omarchy agent look` browser at 1280x720:

| Settings | Avg FPS | Frame time |
|---|---|---|
| LOW preset (0.75 scale, shadows off), 60 cap | 38 | 26.2 ms |
| LOW preset, 30 cap | ~25-30 (OCR of the counter was noisy) | ~40 ms |

- GPU baseline: glmark2 full suite score 1133 on the same laptop.
- 38 FPS at LOW is below the preferred 60; use POTATO (0.5 scale) or lower the draw distance when you want 60.
- The 0.5-scale / 60-cap run was made but its FPS text could not be read back reliably, so it is NOT reported.
- NVIDIA 920M (nouveau) was not tested: switching GPUs requires changing the running session configuration.

## Software renderer (headless Chromium / SwiftShader) - relative comparison only

| Scene | Avg FPS |
|---|---|
| STRIKE 1.x, title | 3.6 |
| STRIKE 2.0, title, LOW | 9.0 |
| STRIKE 2.0, title, POTATO | 17.9 |
| STRIKE 2.0, in game, LOW | 8.5 |
| STRIKE 2.0, in game, POTATO | 15.9 |

Draw calls stayed at 50 and about 2,300 triangles during play; texture memory is a few small procedural
canvas textures. The full game is under 100 KB of HTML plus the shared three.min.js.

## What was optimized

- Resolution scale through the renderer pixel ratio (largest win on this fill-rate limited GPU).
- Shadows off by default on LOW/POTATO; draw distance and fog per preset; decoration hidden on POTATO.
- Batched HUD updates (DOM written only when values change), radar redrawn at 10 Hz.
- Frame limiter with carry-over so the average lands on the cap, menu rendering at 30 Hz, battery saver cap.
- 60 Hz fixed simulation (was 120 Hz), clamped delta, at most 12 catch-up steps.
- Shared geometry and materials, pools for tracers, lasers and sparks, no per-shot allocation.

## Unavailable metrics

- GPU utilization and 1% low FPS are not measurable without extra system tools.
- The NVIDIA GPU comparison is blocked (would need a session configuration change).
