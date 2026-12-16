# STRIKE standalone edition

This package runs STRIKE without Omarchy Game Vibes. Everything it needs is inside the archive.

## Requirements

- A WebGL-capable browser (Chromium, Firefox).
- No server, no internet connection, no npm.

## Run

1. Extract the archive anywhere.
2. Open `index.html` in the browser (double-click it, or File > Open).

The game keeps its settings and profile in the browser's local storage for this file.

## Notes

- `three.min.js` (three.js 0.180, MIT) is included here; see `LICENSE-THREEJS.txt`.
- The EXIT entry has no Game Vibes to return to: it shows a note, close the tab instead.
- Map previews are the `previews/` images; if they are missing the menu draws procedural previews.
- If a browser refuses to run local scripts, open it with a local file permission flag
  (Chromium: `--allow-file-access-from-files`). This is normally not needed.

STRIKE 2.5.0 - Classic Visuals. Consistent Performance. Complete Experience.
