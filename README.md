# alien-vs-predator-snes-2p
Two-player cooperative gameplay modification for Alien vs Predator (1993) on SNES

# Alien vs. Predator (SNES) – Two Player Hack

An unofficial ROM hack project for the 1993 Super Nintendo game Alien vs. Predator.

## About the Project

The goal of this project is to modify the original game to support two-player cooperative gameplay, allowing two Predators to fight together.

The project aims to preserve the original gameplay, visual style and overall experience while introducing local cooperative functionality and maybe some QoL features I think the game lacks.

## Project Information

- **Original Game:** Alien vs. Predator
- **Platform:** Super Nintendo Entertainment System (SNES)
- **Version:** USA
- **Developer:** Fcrvjl
- **Project Type:** ROM Hack
- **Status:** v2.0 released, v3.0 pre-release (in development)

## Planned Features

- [x] Enable a second playable character.
- [x] Allow two players to play simultaneously.
- [x] Add a second Predator with a different color palette.
- [ ] Test player interactions and collision detection.
- [x] Test enemy behavior with two active players.
- [x] Create a distributable IPS/BPS patch.

## How to Play

1. Get your own copy of *Alien vs Predator (USA)* for SNES. The patch expects this exact ROM:
   - Size: 1,048,576 bytes (1 MB), no copier header
   - CRC32: `1803CF20`
   - SHA-1: `309f5d60f15c2af06ed30ef95112a8a287132ad5`
2. Download `AvP-Coop-v2.0.zip` from [Releases](../../releases) (it's also in the [`patch`](patch) folder) and unzip `AvP-Coop-v2.ips`.
3. Apply it with [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) or Floating IPS.
4. The patched ROM is 2 MB (CRC32 `EC859D79`). Load it in your emulator and set up a second controller.

Want to try the new features? `AvP-Coop-v3.0.zip` (pre-release) works the same way and produces a 2 MB ROM with CRC32 `E757000A`. It has known bugs, listed in the [changelog](CHANGELOG.md).

## Controls

- Player 1 starts the game as usual.
- Once in a level, Player 2 presses **Start** to join.
- Player 2 presses **Select** to leave.
- If Player 1 runs out of lives while Player 2 is still playing, Player 1 can rejoin with **Start**.

## How It Works

- Player 2 is a light-blue Predator with the same moves as Player 1.
- Player 2 has its own health bar, marked "2", with its lives shown at the right end.
- Each player has their own lives. A player who runs out leaves the game, and the game ends only when both are out. Rejoining with **Start** gives full lives.
- Both players start every level with full health.
- The cloak power-up only affects the player who picks it up.
- Enemies split their attention between both players, and bosses switch targets every few seconds.
- The camera waits if one player falls behind. If Player 2 ends up off screen, it reappears next to Player 1.
- **v3.0 pre-release:** a joining player drops from the sky with an entry animation, and the HUD shows the uses left of discs (`D`), spears (`S`) and cloak seconds (`C`).
- Start a new game: savestates from the original ROM don't work with the patched one.

## Known Issues

- Tested only on emulators (snes9x, and bsnes for v3.0), not on real hardware.
- v3.0 pre-release has its own list of known bugs (corrupted sprites when Player 2 appears, cloak glitch when joining, freezes in the sewer level, grab bug). See the [changelog](CHANGELOG.md).
- Levels 3, 4, 6, 7, 8, 10, the final boss and the ending haven't been fully played through yet.
- Player 2's health bar is hidden by the background in some levels (6-8).
- Player 2's charge meter isn't shown (the special attack still works).

Found a bug? Open an issue with the level and what you were doing, ideally with a savestate.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

**v3.0 (pre-release):** "COOP EDITION" subtitle, entry animation for the joining player, item use counter on the HUD.

![Player 2 drops from the sky and roars](media/v3-entry.gif)

**v2.0:** health refill for both players between levels, individual lives, cloak fixed for Player 2, Player 2 controls fixed in the level 4 chest-burster waves, Player 2 now rides the level 5 elevator.

Special thanks to my grandma, who helped playtest Player 2 for v2.0. ¡Un saludo y un abrazo, abuela! ❤️

## Development

This repository will document the research, development process, technical findings and progress of the project.

## Screenshots

<img width="1136" height="855" alt="image" src="https://github.com/user-attachments/assets/1e6649f3-ae6b-4563-8a81-ef1ae703eb4f" />
<img width="1155" height="857" alt="image" src="https://github.com/user-attachments/assets/c66dcc4c-7b11-48d3-9e8f-ae4e01455497" />

## Disclaimer

This is an unofficial fan-made modification project. It is not affiliated with or endorsed by the original game's rights holders.

The original game and its assets remain the property of their respective copyright holders.

No original game ROM files will be distributed through this repository.
