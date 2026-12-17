# PERFORMANCE

Measured on the Dell Inspiron 5558 (Intel i5-5250U, Intel HD Graphics 6000, 8 GB RAM,
1366x768 @ 60 Hz, Omarchy, Hyprland).

**STRIKE 3.0.0 reuses these results.** No rendering or simulation code changed after 2.6.0-rc.2,
so no new benchmark run was made for 3.0.0; the RC.2 verification and the 60 Hz comparison below
are the current performance data.

## STRIKE 2.6 - 60 Hz comparison of 2.4, 2.5 and 2.6

Conditions: **AC power** (`AC/online = 1`, battery charging), display mode 1366x768 at
60.016 Hz, the GPU-backed browser, 30 s benchmark runs, LOW 75%, fixed quality (no adaptive
scaling), explore mode, unlimited FPS. Each build ran from an isolated git worktree at its own
commit (2.4 = `8e612d3`, 2.5 = `814001d`, 2.6 = the current tree). Renderer for every run:
`ANGLE (Intel, Mesa Intel(R) HD Graphics 6000 (BDW GT3), OpenGL ES 3.2)`, drawing buffer 1024x576.

| Run | Avg FPS | Median | P95 | P99 | 1% low | Calls | Tris |
|---|---|---|---|---|---|---|---|
| 2.4 DUST | 60.0 | 16.7 | 19.1 | 21.0 | 41.5 | 21 | 884 |
| 2.5 DUST | 56.4 | 16.8 | 25.2 | 46.0 | 18.1 | 21 | 884 |
| 2.6 DUST | 59.8 | 16.7 | 19.7 | 22.1 | 35.1 | 21 | 884 |
| 2.4 OFFICE | 59.8 | 16.7 | 20.1 | 22.5 | 35.9 | 22 | 760 |
| 2.5 OFFICE | 59.7 | 16.7 | 19.4 | 21.9 | 32.3 | 22 | 760 |
| 2.6 OFFICE | 59.8 | 16.7 | 19.2 | 21.4 | 36.7 | 22 | 760 |
| 2.4 NUKE | 59.8 | 16.7 | 19.9 | 23.0 | 34.5 | 20 | 776 |
| 2.5 NUKE | 59.7 | 16.7 | 20.5 | 23.1 | 32.8 | 20 | 776 |
| 2.6 NUKE | 59.8 | 16.7 | 19.2 | 22.3 | 35.8 | 20 | 764 |
| 2.4 DUST (repeat) | 59.4 | 16.6 | 20.1 | 25.3 | 28.8 | 21 | 884 |
| 2.5 DUST (repeat) | 57.4 | 16.7 | 23.1 | 39.6 | 14.0 | 21 | 884 |
| 2.6 DUST (repeat) | 59.9 | 16.7 | 19.3 | 22.2 | 37.5 | 21 | 884 |

Medians across the four runs per build:

| Build | Avg FPS (median) | 1% low (median) |
|---|---|---|
| 2.4 | 59.8 | 35.2 |
| 2.5 | 58.6 | 25.2 |
| 2.6 | 59.8 | 36.3 |

Reading, honestly:

- Averages are 56-60 for every build; the display's 60 Hz vsync ceiling is the limiting factor.
- The 1% low varies a lot between runs of the same build (2.4: 28.8-41.5; 2.5: 14.0-32.8;
  2.6: 35.1-37.5). With single 30 s samples this spread is larger than any difference between
  builds, so these numbers do **not** prove that 2.6 is faster. The two 2.5 DUST runs were the
  outliers; they could be background system load as much as the build.
- 2.6 shows no regression against 2.4, and its repeated DUST samples are the most consistent of
  the three (35.1 and 37.5).
- **60 FPS is not locked** on this GPU: hitches still occur.

## STRIKE 2.6.0-rc.2 verification (current release candidate)

Paired DUST runs, RC.1 (worktree at `c0ade73`) and RC.2 back to back, 30 s each, LOW 75%,
1366x768, AC power, drawing buffer 1024x576, renderer Intel HD Graphics 6000:

| Run | Avg FPS | Median | P95 | P99 | 1% low |
|---|---|---|---|---|---|
| RC.1 DUST 1 | 59.8 | 16.7 | 19.4 | 22.8 | 35.5 |
| RC.2 DUST 1 | 60.0 | 16.7 | 18.8 | 20.6 | 46.5 |
| RC.1 DUST 2 | 60.0 | 16.7 | 17.7 | 18.6 | 52.1 |
| RC.2 DUST 2 | 60.0 | 16.7 | 19.0 | 20.4 | 47.0 |

RC.2 changed only benchmark reporting, so identical results were expected: averages are equal and
the 1% lows (RC.2 46.5/47.0 vs RC.1 35.5/52.1) overlap the spread of repeat runs of a single build.
No regression.

An earlier RC.2 batch in the same AC-powered session ran at a 30 Hz browser cadence (median
33.3 ms) for all 11 runs, including RC.1 and RC.2 DUST pairs (RC.1 29.4/29.8 average, RC.2
29.3/29.7). The cadence dropped back to 60 Hz later in the same session without any game change.
That is why the benchmark result now records `cadenceHz` and the power state instead of assuming a
cause: a 30 Hz cadence was observed both on battery and on AC. The 60 Hz runs above are the valid
performance data.



## STRIKE 2.5 - 30 Hz battery session (historical, superseded)

Method: both builds ran the same benchmark (30 s, fixed quality, explore, LOW 75%) through the
GPU-backed browser at 1366x768, back to back in the same session. The 2.4 build came from a clean
git worktree of commit `8e612d3`. This session ran **on battery power**, and the browser delivered
`requestAnimationFrame` at 30 Hz (median frame time exactly 33.3 ms) for *both* builds. The figures
compare frame-time distributions at a 30 Hz cap, not peak throughput, and are superseded by the
60 Hz comparison above. The 30 Hz cadence was not caused by the game: the display mode was
60.02 Hz, the benchmark forces an unlimited FPS cap, battery saver was off, and the same build
renders at 60 Hz when on AC (verified later). A 30 Hz cadence was later also observed on AC, so
the throttling is a browser/compositor scheduling behaviour and is not proven to be caused by
the power state.

| Map | Build | Avg FPS | Median | P95 | P99 | 1% low |
|---|---|---|---|---|---|---|
| DUST | 2.4 | 30.0 | 33.3 | 34.1 | 34.6 | 28.7 |
| DUST | 2.5 | 30.0 | 33.3 | 34.9 | 35.9 | 27.7 |
| OFFICE | 2.4 | 30.0 | 33.3 | 33.8 | 34.3 | 28.7 |
| OFFICE | 2.5 | 30.0 | 33.3 | 33.9 | 34.6 | 26.6 |
| NUKE | 2.4 | 30.0 | 33.3 | 33.7 | 34.2 | 28.8 |
| NUKE | 2.5 | 30.0 | 33.3 | 33.9 | 35.2 | 25.7 |

## STRIKE 2.4 hardware benchmark matrix (60 Hz session, historical)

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

## What was optimized in 2.5 and 2.6

- Lazy map construction (one map built at startup, two kept in a bounded cache).
- InstancedMesh for every repeated box: walls, strips, crates and each decoration material.
- Shared geometry, materials and procedural textures with reference-counted ownership.
- MeshLambertMaterial for world surfaces, MeshBasicMaterial for emissive signs and lights.
- Small canvas textures (128 px) generated once and reused; textures never regenerate per frame.
- Zero-allocation hot paths (line of sight, bot fire, player shots, sphere tests, radar colours).
- Map textures uploaded and shader programs compiled while a map loads.
- Distance LOD for nonessential decoration at 2 Hz with hysteresis.
- Static POTATO menu background; POTATO keeps landmark detail.
- Pools for tracers, lasers and sparks; cached noise buffers for audio.
- HUD text written only when a value changes; radar redrawn at 10 Hz.

## Historical measurements (NOT comparable)

### STRIKE 2.1 (historical, 1280x720 viewport)

| Settings | Avg FPS | Frame time |
|---|---|---|
| LOW preset (0.75 scale, shadows off), 60 cap | 38 | 26.2 ms |
| LOW preset, 30 cap | ~25-30 (OCR noisy, not reliable) | ~40 ms |

Different scene, cap and OCR reading method: not comparable with later releases.

### STRIKE 2.2 (historical, software renderer)

Headless SwiftShader, 640x360, 10 s: 100 frames, 13.2 FPS. Later found to be computed
incorrectly, so it is not a valid measurement.

### STRIKE 2.3 (historical, correction only)

Statistics corrected to monotonic timestamps over one retained window. Synthetic checks:
steady 60 Hz -> 59.9 FPS; 90 x 10 ms + 10 x 100 ms -> 52.6 FPS average and 10 FPS 1% low.

## Unavailable metrics

- NVIDIA GeForce 920M (nouveau) was not tested.
- GPU utilization and clock speeds were not recorded.
- No profiler-attributed root cause for the remaining hitches.
