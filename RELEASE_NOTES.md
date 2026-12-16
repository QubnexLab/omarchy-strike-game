# STRIKE 2.6.0-rc.2 release notes

Release candidate. Feature-complete for the 2.6 line, with the performance and compatibility
evidence available on this machine. It is **not** declared stable 3.0: several checks still
require a human at the keyboard (see `KNOWN_ISSUES.md` and `MANUAL_TEST_CHECKLIST.md`).

## Changes since rc.1

- Benchmark results now include the optional Battery Status API state and a measured cadence
  field. When frames arrive below about 40 Hz the result says so and states that this is not the
  game's FPS limiter - it never assumes a cause.
- Version 2.6.0-rc.2. No gameplay or render-path changes.

## Highlights

- **Optional gamepad support**: standard mapping (left stick moves, right stick looks, A
  confirms/jumps, B cancels/pauses, RT fires, Start pauses), adjustable dead zone and sensitivity,
  connection status. Tested with synthetic input only; no physical controller was available.
- **Six interface themes**: classic (desktop theme), desert amber, industrial blue, monochrome,
  retro green and high contrast.
- **Profile export/import** with versioned JSON, validation and confirmation before replacing
  data; a separate profile reset.
- **Adaptive quality information**: requested vs effective scale, FPS target, preset, battery
  limit and recent adjustments.
- **Objective polish**: 3-2-1 countdown on the obstacle course, best time in the HUD, medals
  (gold for a new record, silver within 10% of the best, bronze otherwise).
- **Customization**: crosshair thickness, opacity and dot style with a reset, left-handed
  viewmodel, an extra viewmodel colour.
- **Benchmark diagnostics**: 120 s runs, max frame time, frames over 33 ms and 50 ms, slowest
  frames with timestamps, browser string, FPS cap and CSV export.

## Packages

- Game Vibes edition: `strike-share.zip` (see `SHA256SUMS`).
- Standalone edition: `strike-standalone.zip` (includes three.js, MIT).

## Performance

See `PERFORMANCE.md`. The 60 Hz comparison of 2.4, 2.5 and 2.6 was made on AC power at
1366x768 with the Intel HD Graphics 6000.

## Install

- Game Vibes: `omarchy games vibes install <repo-url>`, then launch STRIKE.
- Standalone: unzip and open `index.html` (see `STANDALONE.md`).
