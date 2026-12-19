# alien-vs-predator-snes-2p
Two-player cooperative gameplay modification for Alien vs Predator (1993) on SNES

# Alien vs. Predator (SNES) – Two Player Hack

![Title screen: COOP EDITION](media/title.gif)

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
- **Status:** v4.0 released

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
2. Download `AvP-Coop-v4.0.zip` from [Releases](../../releases) (it's also in the [`patch`](patch) folder) and unzip `AvP-Coop-v4.0.ips`.
3. Apply it with [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) or Floating IPS.
4. The patched ROM is 2 MB (CRC32 `62D2C710`). Load it in your emulator and set up a second controller.

> **bsnes keyboard tip:** if Player 1 uses the arrow keys, don't map Player 2 to the numeric keypad (8/4/6/2). bsnes can read both as the same keys, so one player stops walking when both move. Use other keys (for example I/J/K/L) or a gamepad.

## Controls

- Player 1 starts the game from **START GAME** and picks **CHAPTER 1** (Chapter 2 is coming soon).
- In **CONFIG MODE**, **BUTTON NAMES** shows the buttons with SNES, PlayStation or Xbox names.
- Once in a level, Player 2 presses **Start** to join.
- Player 2 presses **Select** to leave. The Predator beeps on its wrist computer, raises its arm or kneels, cloaks and vanishes.
- If Player 1 runs out of lives while Player 2 is still playing, Player 1 can rejoin with **Start**.
- A joining player drops from the sky, lands while the ground shakes and lets out a roar before entering the fight.

![Player 2 drops from the sky and roars](media/v3-entry.gif)

![Player 2 leaves: both exit animations](media/v3.2-exit.gif)

- With the game paused, press **Select** to go back to the title screen.

![Both Predators fire the shoulder cannon at the same time](media/v4.0-double-laser.gif)

## How It Works

![Level 4: Player 1 fires the shoulder cannon while Player 2 grabs an alien and throws it](media/v3.1-gameplay.gif)

- Player 2 is a light-blue Predator with the same moves as Player 1.
- Player 2 has its own health bar, marked "2", with its lives shown at the right end.
- Each player has their own lives. A player who runs out leaves the game, and the game ends only when both are out. Rejoining with **Start** gives full lives.
- Both players start every level with full health.
- The cloak power-up only affects the player who picks it up.
- Enemies split their attention between both players, and bosses switch targets every few seconds.
- Both players can fire the shoulder cannon at the same time.
- On the snowy cliffs of level 3, an alien thrown over the edge falls into the void.
- The camera waits if one player falls behind. If Player 2 ends up off screen, it reappears next to Player 1.
- The HUD shows each player's uses left of discs (`D`), spears (`S`) and cloak seconds (`C`) on its bottom row: Player 1 on the left, Player 2 on the right.
- Start a new game: savestates from the original ROM don't work with the patched one.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

**v4.0:** chapter select, PlayStation/Xbox button names in CONFIG MODE, thrown aliens fall off the level 3 cliffs, emergency lights in level 6, a tougher level 8 boss while it holds a Predator, the item counter moved to the bottom of the HUD, and fixes for the shoulder cannon (both players can fire at once) and the Alien Queen fog.

**v3.2:** exit animation for the leaving player, new charge attack for the level 8 boss, quit to the title screen from the pause menu, new pages in the ending credits, and fixes for the level 8 boss grab and the Alien Queen fog.

**v3.1:** fixes for every bug found in the v3.0 playtest: corrupted Player 2 sprites, the cloak glitch when joining, the sewer level freezes, the grab bug and the cloak colors in levels 4 and 9.

**v3.0:** "COOP EDITION" subtitle, entry animation for the joining player, item use counter on the HUD.

**v2.0:** health refill for both players between levels, individual lives, cloak fixed for Player 2, Player 2 controls fixed in the level 4 chest-burster waves, Player 2 now rides the level 5 elevator.

Found a bug? Open an issue with the level and what you were doing, ideally with a savestate.

Special thanks to my grandma, who helped playtest Player 2 for v2.0. ¡Un saludo y un abrazo, abuela! ❤️

## Development

This repository will document the research, development process, technical findings and progress of the project.

## Screenshots

| | |
|:-:|:-:|
| ![Both Predators against the Alien Queen](screenshots/alien-queen.png) | ![A giant alien drops from the spotlight in the sewers](screenshots/sewers-spotlight-alien.png) |
| Fighting the Alien Queen | Sewers: a giant alien drops from the spotlight |
| ![Alien warriors swarm both Predators in level 9](screenshots/level9-alien-swarm.png) | ![A giant alien attacks in level 8](screenshots/level8-giant-alien.png) |
| Level 9: alien warriors close in | Level 8: a giant alien attacks |
| ![Both Predators celebrate a stage clear](screenshots/level8-stage-clear.png) | |
| Stage clear | |

## Disclaimer

This is an unofficial fan-made modification project. It is not affiliated with or endorsed by the original game's rights holders.

The original game and its assets remain the property of their respective copyright holders.

No original game ROM files will be distributed through this repository.
