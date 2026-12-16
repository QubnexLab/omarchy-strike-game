# Known issues

STRIKE 2.6.0-rc.1, honestly reported. None of these is a crash or data loss.

## Performance

- 60 FPS is not locked. On the Intel HD Graphics 6000 the average sits at the 60 Hz vsync ceiling,
  but 1% lows are around 20-37 FPS: occasional short hitches remain. The 30 FPS fallback is
  comfortably met.
- No profiler-attributed root cause for the hitches has been proven yet. Allocation-heavy hot
  paths and first-use shader/texture uploads were addressed on code evidence.

## Testing gaps

- Pointer lock requires a genuine user gesture and was not automated; needs manual verification.
- Audio was not verified by ear: the test machine has no audio output available to the agent.
  Volume buses are code-verified only.
- Gamepad support was verified with synthetic input, not physical hardware.
- Firefox was not tested (not installed). Windows and macOS are not supported claims.
- The NVIDIA GeForce 920M (nouveau) was not tested.
- Exit-to-Game-Vibes needs manual interaction with the real window.

## Visual

- Map previews are separate image files; if `previews/` is missing the menu falls back to
  procedural previews.
- The left-handed viewmodel was verified by measuring the mirrored gun position, not by a human
  visual review.

## Environment

- Browser frame cadence varies between sessions (30 Hz and 60 Hz were both observed at a 60 Hz
  display mode, on battery and on AC). It is an environment/browser scheduling effect, not the
  game's FPS limiter; the benchmark now reports the measured cadence instead of guessing.
- The 2.5 comparison was originally made on battery at a 30 Hz browser cadence; the 60 Hz
  comparison on AC supersedes it (both are documented in `PERFORMANCE.md`).
