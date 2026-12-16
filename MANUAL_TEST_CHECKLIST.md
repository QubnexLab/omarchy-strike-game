# Manual test checklist

Things an automated agent cannot honestly verify. Run these on the laptop.

## Input

- [ ] Launch STRIKE from Game Vibes, click the canvas: the pointer locks and the mouse looks around.
- [ ] Press Esc: the pointer unlocks and the game pauses.
- [ ] Click RESUME: the pointer locks again and the round continues.
- [ ] Click another window, then come back: the game is paused and resumes cleanly.
- [ ] Press F: fullscreen enters; press F again: it leaves.
- [ ] With a physical gamepad: connect it, open Settings > Controls, confirm the status shows it, move with the left stick, look with the right stick, jump with A, pause with Start, then disconnect it.

## Audio (listen)

- [ ] Master, effects, ambience, interface and music sliders each change what they claim to.
- [ ] Mute silences everything; unmute restores it.
- [ ] Music is quiet and can be set to zero.
- [ ] Ambience changes character between maps and does not overlap.
- [ ] Pause makes ambience fade; resume brings it back.
- [ ] Checkpoint, completion and achievement cues are audible and not too loud.

## Modes

- [ ] Play an Exploration Challenge to completion with normal movement (no debug teleport).
- [ ] Play an Obstacle Course to completion and confirm the medal and best time.
- [ ] Play a Collection Challenge to completion.
- [ ] Survive a few waves, die, restart, return to the main menu.

## Game Vibes

- [ ] Pause and press Q (or the EXIT entry): back to the Game Vibes list.
- [ ] Relaunch STRIKE: the profile and settings are still there.
- [ ] Try a light and a dark Omarchy theme.

## Standalone

- [ ] Unzip `strike-standalone.zip` into a folder whose path contains a space, open index.html, play a round, and exit.

## Optional

- [ ] Firefox: open the standalone index.html and play a round.
