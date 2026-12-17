# Changelog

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
