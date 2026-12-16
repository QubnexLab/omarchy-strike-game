# STRIKE

A first-person arena shooter for [Game Vibes](https://github.com/omacom-io/omarchy): clear waves of enemy bots across three maps, with three weapons and four bot types.

## Play

Open `index.html` in a browser (it needs `three.min.js` in the folder above, which Game Vibes provides), or install it into Game Vibes:

```bash
omarchy games vibes install <this-repo-url>
```

Then start it from **Game Vibes** in the app launcher (Super + Space).

## Controls

| Key | Action |
|---|---|
| W A S D | Move and strafe |
| Arrow keys | Turn and walk, without a mouse |
| Mouse | Aim (click to lock the pointer) |
| Click / Space | Fire |
| Right mouse | Scope, with the sniper |
| 1 / 2 / 3 | Pistol, rifle, sniper |
| R | Reload |
| Esc / P | Pause, resume |
| M | Sound on or off |
| ? | Help |
| Q | Back to Game Vibes (when paused) |

On the title screen, ← → change the map: **DUST**, **OFFICE**, **NUKE**.

## Bots

- **Rifler** (red) - the standard bot
- **Rusher** (orange) - fast and weak, attacks up close
- **Marksman** (magenta) - keeps distance, shows a laser sight before shooting
- **Heavy** (yellow) - big, slow, 200 HP, hits hard

Points: rifler and rusher 1, marksman 2, heavy 3. Your best score is saved.

## Files

- `index.html` - the whole game, one file
- `icon.svg` - the Game Vibes icon
