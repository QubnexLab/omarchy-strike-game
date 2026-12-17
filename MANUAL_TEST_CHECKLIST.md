# Manual test checklist

Things an automated agent cannot honestly verify. Run these on the laptop.

Verified on 2026-12-17: owner (pointer lock, audio, exit to Game Vibes), agent
(pause/resume, standalone). Marked below.

## Input

- [x] Launch STRIKE from Game Vibes, click the canvas: the pointer locks and the mouse looks around. (owner)
- [x] Press Esc: the pointer unlocks and the game pauses. (owner)
- [x] Click RESUME: the pointer locks again and the round continues. (owner)
- [ ] Click another window, then come back: the game is paused and resumes cleanly.
- [ ] Press F: fullscreen enters; press F again: it leaves.
- [ ] With a physical gamepad: connect it, open Settings > Controls, confirm the status shows it, move with the left stick, look with the right stick, jump with A, pause with Start, then disconnect it.

## Audio (listen)

- [x] Master, effects, ambience, interface and music sliders each change what they claim to. (owner)
- [x] Mute silences everything; unmute restores it. (owner)
- [x] Music is quiet and can be set to zero. (owner)
- [ ] Ambience changes character between maps and does not overlap.
- [ ] Pause makes ambience fade; resume brings it back.
- [ ] Checkpoint, completion and achievement cues are audible and not too loud.

## Modes

- [x] Play an Exploration Challenge to completion (agent, debug-assisted teleport).
- [x] Play an Obstacle Course to completion and confirm the medal and best time (agent, debug-assisted).
- [x] Play a Collection Challenge to completion (agent, debug-assisted).
- [ ] Survive a few waves, die, restart, return to the main menu.

## Game Vibes

- [x] Pause and press Q (or the EXIT entry): back to the Game Vibes list. (owner)
- [x] Relaunch STRIKE: the profile and settings are still there. (owner)
- [x] Try a light and a dark Omarchy theme. (agent: light theme rendered)

## Standalone

- [x] Unzip `strike-standalone.zip` into a folder whose path contains a space, open index.html, play a round, and exit. (agent)

## Optional

- [ ] Firefox: open the standalone index.html and play a round.
