# Changelog

## v4.0 (2026-12-19)

### Added

- **Chapter select.** **START GAME** now opens the chapter menu: **CHAPTER 1** is the campaign, **CHAPTER 2: SOON** is locked for now. Use Up/Down (or Select) to switch, **Start** to play and **B** to go back. After the ending credits the game returns straight to this menu.
- **Button names for other controllers.** The **CONFIG MODE** screen has a new **BUTTON NAMES** line (SNES / PS / XBOX) that shows the SPECIAL, JUMP and LASER buttons with the names of the button in the same position on a PlayStation or Xbox pad (for example, SNES **B** = PS **CROSS** = Xbox **A**). Only the names change: the controls stay the same.
- **Thrown aliens fall off the cliffs (level 3).** On the snowy cliffs, an alien thrown over the edge of the platform (grab it, then attack in the other direction) screams, falls into the void and dies. Aliens knocked back by a normal combo don't fall.

  ![An alien thrown over the cliff edge falls into the void](media/v4.0-cliff-throw.gif)

- **Emergency lights (level 6).** The level now pulses with a slow red alarm light.

  ![Level 6 with the red emergency lights](media/v4.0-emergency-lights.gif)

- **Tougher level 8 boss while it holds a Predator.** Punches and kicks still connect (with their hit sound and spark), but they don't hurt or stun it while it has a Predator in its jaws. Free your partner with the shoulder cannon (**X**).

  ![Punches don't stop the level 8 boss while it holds a Predator](media/v4.0-boss-armor.gif)

### Changed

- **Item use counter moved** to the bottom row of the HUD: Player 1 in the left corner, Player 2 in the right corner. In levels 6-8, where that row is hidden, Player 1's counter stays next to the Lives display.

### Fixed

- **Shoulder cannon for both players.** Both Predators can now fire the shoulder cannon at the same time; before, only one shot appeared.

  ![Both Predators fire the shoulder cannon at the same time](media/v4.0-double-laser.gif)

- **Alien Queen fog.** The fog no longer turns solid while a player is leaving.

### Patch

- `AvP-Coop-v4.0.ips` (inside `AvP-Coop-v4.0.zip`), applied to the original USA ROM (CRC32 `1803CF20`).
- Patched ROM: 2 MB, CRC32 `62D2C710`.
- Tested on emulators (snes9x and bsnes).

## v3.2 (2026-12-18)

### Added

- **Exit animation when a player leaves.** When the secondary player presses **Select**, the Predator raises its wrist computer and beeps three times, then either raises its arm (like in the entry animation) or kneels down as if picking up an item, chosen at random. It then cloaks, flickers and vanishes. The leaving player can't be hit during the animation, the camera doesn't wait for it and the other player keeps playing. Joining again with **Start** plays the usual entry animation.

  ![Both exit animations](media/v3.2-exit.gif)

- **New attack pattern for the level 8 boss.** When it drops below half health, the giant alien leaves the screen and comes back charging horizontally at high speed, knocking down any Predator in its way. When it drops below a quarter, the charge grabs and squeezes the first Predator it catches. Each charge happens right when the boss crosses that health mark and then once every three dashes; its other attacks stay the same.

  ![The level 8 boss charges back onto the screen and knocks down both Predators](media/v3.2-boss-charge.gif)

- **Back to the title screen from the pause menu.** With the game paused, press **Select** to quit to the title screen.
- **New pages in the ending credits** for the Coop Edition staff and thanks.

### Fixed

- **Level 8 boss grab.** The grab no longer freezes both players. Only the grabbed Predator is held, and the other one can free it by hitting the boss with the shoulder cannon (**X**). This works whichever player is grabbed.

  ![One Predator frees the other from the level 8 boss with the shoulder cannon](media/v3.2-boss-rescue.gif)
- **Level 8 boss leaving the screen.** The boss sometimes missed its dash, kept going off screen and never came back, so the level couldn't be finished. It now stops at the edge of the screen.
- **Alien Queen fog.** The fog in the Alien Queen level no longer turns solid black when a player leaves.

### Patch

- `AvP-Coop-v3.2.ips` (inside `AvP-Coop-v3.2.zip`), applied to the original USA ROM (CRC32 `1803CF20`).
- Patched ROM: 2 MB, CRC32 `7469C2F2`.
- Tested on emulators (snes9x and bsnes).

## v3.1 (2026-12-17)

Fixes for all the bugs found in the v3.0 pre-release playtest, tested in every level.

### Fixed

- **Corrupted sprites when Player 2 appears.** Player 2 no longer shows up as garbled sprites in its colors, neither near Player 1 when joining nor for a moment at the start of each level.
- **Joining while Player 1 is cloaked.** The joining player no longer appears reddish and semi-transparent, and no longer disappears when Player 1's cloak runs out.
- **Sewer level freezes.** The camera no longer locks up when Player 2 joins while Player 1 is walking, and the spotlight cutscene now plays even if the other player stays on the left side of the screen.
- **Grab.** If the other player hits an alien you are holding, the alien now stays in your grab instead of slipping out and leaving you grabbing the air.
- **Cloak used by Player 2.** In level 4 the alien warriors no longer turn purple with black spots, and in level 9 the background no longer glitches. The cloak shimmer now uses its own colors, so it doesn't touch the enemies' or the stage's.

### Patch

- `AvP-Coop-v3.1.ips` (inside `AvP-Coop-v3.1.zip`), applied to the original USA ROM (CRC32 `1803CF20`).
- Patched ROM: 2 MB, CRC32 `41A1EF14`.
- Tested on emulators (snes9x and bsnes).

## v3.0 – pre-release (2026-12-17)

> ⚠️ **Pre-release.** This version adds new features but has known bugs that can affect gameplay (see below). If you want the most stable experience, keep playing **v2.0**.

### Added

- **"COOP EDITION" subtitle** on the title screen.
- **Entry animation when a player joins the fight.** When Player 2 presses **Start** (or Player 1 rejoins after running out of lives), the new Predator drops from the sky, lands crouching while the ground shakes, stands up, raises its arm and lets out a roar. Controls are enabled once the animation ends. It doesn't cost health, lives or items, and the player can't be hit while it plays.

  ![Player 2 drops from the sky and roars](media/v3-entry.gif)

- **Item use counter on the HUD.** Shows how many uses are left of each pickup:
  - `D` = discs, `S` = spears, `C` = cloak seconds left (counts down while the cloak is active).
  - Player 1's counter is next to the Lives display; Player 2's is under its health bar (hidden in levels 6-8, like the bar itself).

### Known bugs

1. When entering a level, for a few frames corrupted sprites in Player 2's colors appear near Player 1 when Player 2 shows up.
2. Also on entering any level, Player 2 first appears as corrupted sprites for a moment and then fixes itself.
3. If Player 1 picks up the cloak and then the other player joins, the new player appears reddish and semi-transparent. When the power-up ends that player is still playable but disappears from the screen. The only fix is pressing **Select** and then **Start** again. This is the same glitch that was fixed in v2.0, now triggered by joining.
4. **Sewer level:** if Player 2 joins while Player 1 is walking and the camera is scrolling, the camera freezes and the game can't continue.
5. **Sewer level:** if Player 2 stays on the left side of the screen while Player 1 moves forward, the cutscene where the player walks into the spotlight doesn't load and the game freezes (no input works).
6. **Grab:** sometimes after grabbing an alien it gets released, and the Predator keeps grabbing the air until the normal grab time runs out.

### Patch

- `AvP-Coop-v3.ips` (inside `AvP-Coop-v3.0.zip`), applied to the original USA ROM (CRC32 `1803CF20`).
- Patched ROM: 2 MB, CRC32 `E757000A`.
- Tested on emulators (snes9x and bsnes), not on real hardware yet.

## v2.0 (2026-12-16)

Fixes for everything reported in the v1.0 playtest.

### Changed

- **Health refills for both players between levels.** Both Predators now start every level at 100% health. In v1.0 only Player 2 was refilled.
- **Lives are now individual, like a classic beat 'em up.**
  - Each player has their own lives. Player 2's lives are shown at the right end of their health bar (`= 3`).
  - When Player 2 runs out of lives, they leave the game and Player 1 keeps playing.
  - When Player 1 runs out of lives, Player 2 keeps playing and takes over the main health bar. Player 1 can rejoin by pressing **Start** (it doesn't pause the game).
  - The game is over only when both players are out.
  - Rejoining with **Start** gives full lives, like inserting a credit in an arcade.

### Fixed

- **Cloak used by Player 2:** Player 1 no longer turns purple with black spots, and Player 2 no longer stays invisible after the power-up ends. Each player's cloak now only affects that player, and both can be cloaked at the same time.
- **Chest-burster waves (level 4):** Player 2's controller stopped working during this scripted fight (both Predators followed Player 1's input and **Select** did nothing). Player 2 now uses their own controller there, and **Start**/**Select** work.
- **Elevator (level 5):** Player 2 now rides the platform together with Player 1 instead of being left behind.
- A rare one-frame mix-up where each Predator could briefly receive the other player's input.

### Patch

- `AvP-Coop-v2.ips` (inside `AvP-Coop-v2.0.zip`), applied to the original USA ROM (CRC32 `1803CF20`).
- Patched ROM: 2 MB, CRC32 `EC859D79`.

### Thanks

A big hello and a hug to my grandma, who helped playtest Player 2 for this version. ¡Un saludo y un abrazo para mi abuela! ❤️

<img width="1100" height="831" alt="image" src="https://github.com/user-attachments/assets/8e69108b-48fb-4bb8-9d4f-1655448a9f07" />

## v1.0 (2026-12-15)

- First release: a second Predator (light blue) with the same moves as Player 1, its own health bar, shared lives.
