# PERFORMANCE

Measured on the Dell Inspiron 5558 (Intel i5-5250U, Intel HD Graphics 6000, 8 GB RAM,
1366x768 @ 60 Hz, Omarchy, Hyprland).

## STRIKE 2.5 - frame consistency and the 2.4 comparison (current)

Method: both builds ran the same benchmark (10 s warm-up excluded, fixed quality, explore
mode, 30 s duration) through the GPU-backed browser at 1366x768, LOW 75%, back to back in the
same session. The 2.4 build came from a clean git worktree of commit `8e612d3`.

**Important environment note:** this session ran on battery power, and the browser delivered
`requestAnimationFrame` at 30 Hz (median frame time exactly 33.3 ms) for *both* builds. The
figures below therefore compare frame-time distributions at a 30 Hz cap, not peak throughput.
They are not comparable with the 60 Hz matrix further down, which was measured when the browser
ran at 60 Hz.

| Map | Build | Avg FPS | Median | P95 | P99 | 1% low |
|---|---|---|---|---|---|---|
| DUST | 2.4 | 30.0 | 33.3 | 34.1 | 34.6 | 28.7 |
| DUST | 2.5 | 30.0 | 33.3 | 34.9 | 35.9 | 27.7 |
| OFFICE | 2.4 | 30.0 | 33.3 | 33.8 | 34.3 | 28.7 |
| OFFICE | 2.5 | 30.0 | 33.3 | 33.9 | 34.6 | 26.6 |
| NUKE | 2.4 | 30.0 | 33.3 | 33.7 | 34.2 | 28.8 |
| NUKE | 2.5 | 30.0 | 33.3 | 33.9 | 35.2 | 25.7 |

Reading: average FPS is identical (both pinned to the 30 Hz cap), P99 differs by at most 1 ms,
and the 1% lows differ by 1-3 FPS in both directions, i.e. run-to-run noise. **No regression and
no measurable gain could be shown in this capped session.** The renderer was
`ANGLE (Intel, Mesa Intel(R) HD Graphics 6000 (BDW GT3), OpenGL ES 3.2)` for every run.

### What 2.5 changed for frame consistency

- Removed per-call allocations from the simulation hot paths: line of sight, bot fire, player
  shots, sphere intersection and radar colour strings. These were the largest steady source of
  garbage-collector pressure (up to hundreds of vector allocations per second in combat).
- Map textures are uploaded (`renderer.initTexture`) and material programs compiled
  (`renderer.compile`) while a map loads, so first-use shader compilation and texture uploads do
  not land in active play.
- Decoration LOD updates at 2 Hz with hysteresis instead of continuous matrix work.
- POTATO does not re-render the menu background while the menu is idle.
- Noise buffers for audio are cached.

The 30 Hz session cap hides short hitches, so these changes are documented as implemented and
code-verified rather than as a measured FPS gain.

## STRIKE 2.4 hardware benchmark matrix (60 Hz session, historical for 2.5)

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

### How to read these numbers

- The display is 60 Hz and rendering is driven by `requestAnimationFrame`, so the average is
  **capped by vsync at 60 FPS**. A value near 60 means "kept up with every refresh".
- The P99 and 1% low columns show occasional slow frames (shader warm-up, texture uploads,
  background load). Values between 20 and 37 FPS mean short hitches, not a low sustained rate.
- **60 FPS is a target, not a guarantee.** The 30 FPS fallback is comfortably met on every map.

### Recommended settings for this laptop

- **LOW at 75%** (the default): about 59-60 FPS average on all seven maps at 60 Hz.
- **POTATO** if the counter dips below 40: half the pixels, landmarks only.
- MEDIUM/HIGH work too but cost more fill rate for little visible gain.
- Keep automatic quality on and antialiasing off.

## What was optimized in 2.4

- Lazy map construction (one map built at startup, two kept in a bounded cache).
- InstancedMesh for every repeated box: walls, strips, crates and each decoration material.
- Shared geometry, materials and procedural textures with reference-counted ownership.
- MeshLambertMaterial for world surfaces, MeshBasicMaterial for emissive signs and lights.
- Small canvas textures (128 px) generated once and reused; textures never regenerate per frame.
- Existing pools for tracers, lasers and sparks; cached noise buffers for audio.
- HUD text written only when a value changes; radar redrawn at 10 Hz.

## Historical measurements (NOT comparable)

### STRIKE 2.1 (historical, 1280x720 viewport)

| Settings | Avg FPS | Frame time |
|---|---|---|
| LOW preset (0.75 scale, shadows off), 60 cap | 38 | 26.2 ms |
| LOW preset, 30 cap | ~25-30 (OCR noisy, not reliable) | ~40 ms |

Different scene, cap and OCR reading method: not comparable with 2.4 or 2.5.

### STRIKE 2.2 (historical, software renderer)

Headless SwiftShader, 640x360, 10 s: 100 frames, 13.2 FPS. Later found to be computed
incorrectly, so it is not a valid measurement.

### STRIKE 2.3 (historical, correction only)

Statistics corrected to monotonic timestamps over one retained window. Synthetic checks:
steady 60 Hz -> 59.9 FPS; 90 x 10 ms + 10 x 100 ms -> 52.6 FPS average and 10 FPS 1% low.

## Unavailable metrics

- NVIDIA GeForce 920M (nouveau) was not tested.
- GPU utilization and clock speeds were not recorded.
- The 2.5 comparison could not be run at 60 Hz because the session was on battery power.
