# PERFORMANCE

Measured on the Dell Inspiron 5558 (Intel i5-5250U, Intel HD Graphics 6000, 8 GB RAM,
1366x768 @ 60 Hz, Omarchy, Hyprland).

## STRIKE 2.4 hardware benchmark matrix (current)

Method: the game's own benchmark panel, launched through the GPU-backed
`omarchy agent look` browser at the native **1366x768** viewport, 10 s per run, fixed quality
(no adaptive scaling), explore mode (no opponents), FPS limit unlimited. Statistics use one
retained window of monotonic timestamps and drop the first 20% as warm-up (about 7-8 s measured).

Active WebGL renderer, as reported by the game:

```
ANGLE (Intel, Mesa Intel(R) HD Graphics 6000 (BDW GT3), OpenGL ES 3.2)
```

| Map | Preset · scale | Drawing buffer | Avg FPS | Median | P95 | P99 | 1% low | Calls | Tris |
|---|---|---|---|---|---|---|---|---|---|
| DUST | POTATO · 50% | 683x384 | 59.6 | 16.7 | 19.7 | 24.9 | 29.6 | 15 | 656 |
| DUST | LOW · 65% | 887x499 | 59.9 | 16.8 | 21.0 | 23.6 | 37.2 | 18 | 788 |
| DUST | LOW · 75% | 1024x576 | 59.1 | 16.7 | 20.5 | 30.6 | 25.2 | 18 | 788 |
| DUST | MEDIUM · 85% | 1161x652 | 56.7 | 17.0 | 25.2 | 34.3 | 26.5 | 18 | 788 |
| DUST | HIGH · 100% | 1366x768 | 59.1 | 16.8 | 24.0 | 30.9 | 30.2 | 18 | 788 |
| OFFICE | POTATO · 50% | 683x384 | 58.9 | 16.7 | 19.2 | 33.3 | 20.5 | 16 | 568 |
| OFFICE | LOW · 65% | 887x499 | 59.7 | 16.7 | 21.6 | 24.7 | 36.0 | 19 | 628 |
| OFFICE | LOW · 75% | 1024x576 | 59.6 | 16.7 | 22.1 | 27.6 | 33.5 | 19 | 628 |
| OFFICE | MEDIUM · 85% | 1161x652 | 58.9 | 16.7 | 22.5 | 31.6 | 29.6 | 20 | 664 |
| OFFICE | HIGH · 100% | 1366x768 | 55.9 | 17.1 | 27.8 | 36.7 | 21.6 | 20 | 664 |
| NUKE | POTATO · 50% | 683x384 | 59.4 | 16.7 | 19.9 | 25.4 | 27.1 | 15 | 560 |
| NUKE | LOW · 65% | 887x499 | 59.5 | 16.7 | 19.8 | 26.8 | 34.4 | 18 | 740 |
| NUKE | LOW · 75% | 1024x576 | 59.4 | 16.7 | 23.5 | 27.2 | 33.5 | 18 | 740 |
| NUKE | MEDIUM · 85% | 1161x652 | 58.6 | 16.7 | 24.9 | 31.8 | 25.0 | 18 | 740 |
| NUKE | HIGH · 100% | 1366x768 | 58.3 | 16.8 | 23.4 | 34.5 | 27.0 | 18 | 740 |

The four new maps at LOW · 75% (same conditions):

| Map | Drawing buffer | Avg FPS | Median | P95 | P99 | 1% low | Calls | Tris |
|---|---|---|---|---|---|---|---|---|
| WAREHOUSE | 1024x576 | 59.4 | 16.6 | 21.1 | 27.2 | 34.0 | 18 | 632 |
| CITY | 1024x576 | 59.7 | 16.6 | 22.8 | 25.9 | 36.2 | 23 | 720 |
| TRAINING | 1024x576 | 58.8 | 16.7 | 22.7 | 31.0 | 26.0 | 16 | 432 |
| NIGHT | 1024x576 | 58.4 | 16.7 | 23.2 | 30.0 | 28.7 | 16 | 668 |

Textures and geometries stay at 10-19 and 10-11 across the runs.

### How to read these numbers

- The display is 60 Hz and rendering is driven by `requestAnimationFrame`, so the average is
  **capped by vsync at 60 FPS**. A value near 60 means "kept up with every refresh"; it does not
  show how much headroom exists above 60.
- The P99 and 1% low columns show the occasional slow frames (shader warm-up, texture uploads,
  background system load). Values between 20 and 37 FPS mean short hitches, not a low sustained rate.
- **60 FPS is a target, not a guarantee.** The 30 FPS fallback is comfortably met on every map.
  A perfectly paced 60 without any dips is not proven.

### Recommended settings for this laptop

- **LOW at 75%** (the default): about 59-60 FPS average on all seven maps, 1% low around 25-36.
- **POTATO** if the counter dips below 40: half the pixels, minimum detail, no decoration.
- MEDIUM/HIGH work too (about 56-59 FPS average) but cost more fill rate for little visible gain.
- Keep automatic quality on and antialiasing off.

## What was optimized in 2.4

- Lazy map construction (one map built at startup, two kept in a bounded cache).
- InstancedMesh for every repeated box: walls, strips, crates and each decoration material.
- Shared geometry, materials and procedural textures with reference-counted ownership.
- MeshLambertMaterial for world surfaces, MeshBasicMaterial for emissive signs and lights.
- Small canvas textures (128 px) generated once and reused; textures never regenerate per frame.
- Existing pools for tracers, lasers and sparks; cached noise buffers for audio.
- HUD text written only when a value changes; radar redrawn at 10 Hz.

## Historical measurements (NOT comparable with 2.4)

These were made with different builds, conditions and statistics, and are kept only for context.

### STRIKE 2.1 (historical, 1280x720 viewport)

In-game FPS was read from the game's own FPS counter via OCR through the GPU-backed browser:

| Settings | Avg FPS | Frame time |
|---|---|---|
| LOW preset (0.75 scale, shadows off), 60 cap | 38 | 26.2 ms |
| LOW preset, 30 cap | ~25-30 (OCR noisy, not reliable) | ~40 ms |

The 2.4 matrix above reports much higher numbers on the same GPU. The 2.1 run used a different
scene, a cap and an OCR reading method; the two sets must not be compared directly.

### STRIKE 2.2 (historical, software renderer)

Headless Chromium with SwiftShader, 640x360 buffer, 10 s: 100 frames, 13.2 FPS. This number was
later found to be computed incorrectly (warm-up frames dropped without recomputing the window, and
clamped simulation deltas used as frame times), so it is not a valid measurement.

### STRIKE 2.3 (historical, correction only)

The statistics were corrected to use monotonic timestamps over one retained window. Synthetic
checks: steady 60 Hz -> 59.9 FPS; 90 x 10 ms + 10 x 100 ms -> 52.6 FPS average and 10 FPS 1% low.
No real-hardware run was made in 2.3.

### Software renderer comparisons (historical, relative only)

Headless SwiftShader numbers from 1.x/2.0 (title and in-game, LOW and POTATO) were useful only for
relative comparisons between builds, never for hardware claims.

## Unavailable metrics

- NVIDIA GeForce 920M (nouveau) was not tested: switching GPUs requires changing the running session
  configuration.
- GPU utilization and clock speeds were not recorded.
- The renderer string comes from the browser; it identified Intel HD Graphics 6000 for every run.
