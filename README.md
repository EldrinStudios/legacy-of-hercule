![The Legacy of Hercule](images/banner.png)

# The Legacy of Hercule

A free fan ROM hack of *Dragon Ball Z: The Legacy of Goku II* (Game Boy Advance, USA). It adds a second player,
makes Hercule playable, and adds new chapters, bosses and side modes.

**[Download v1.0](../../releases/latest)**: get `legacy-of-hercule-v1.0.zip` from the latest release. The zip holds
the patch, the manual and player 2's helper files. It does not include the game: you need your own copy of the
original game.

| | |
|---|---|
| ![Two players](images/01-two-players.png) | ![Broly with two players](images/02-broly-two-players.png) |
| ![Super Saiyan Hercule](images/04-super-saiyan-hercule.png) | ![The World Tournament's fighters](images/05-tournament-fighters.png) |

## What's in it

- **Two-player co-op** on one screen, each player with their own character, health bar and EXP. With two players,
  enemies come with a twin, bosses come in pairs, and a downed partner can be revived.
- **Hercule is playable**, with his own moves and a Super Saiyan form after the Cell Games. Krillin and, for a while,
  Android 16 are playable too.
- **The story through the Cell saga and after it:** a future prologue with old Hercule, Vegeta's duel with his clone,
  the ten days before the Cell Games, the Games played fight by fight, the Dragon Ball wishes, a climb through the
  Arctic to Super Android 13, and an ending.
- **The World Tournament on Papaya Island:** 1 v 1, 2 v 2 and a Royal Rumble, five tiers, fighters to unlock, and
  team combos for two players.
- **The Hyperbolic Time Chamber:** six rooms with a boss in each, and Mr. Popo behind the gate.
- **The Broly chapter, Gero's computer, the trophy hall and Krillin's cave.**
- **Easy, Normal and Hard**, chosen at a new game.

The full list is in [CHANGELOG.md](CHANGELOG.md).

## How to play

1. **Patch.** Apply `legacy-of-hercule-v1.0.bps` to your ROM. The easiest way is
   [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser. Flips works too, and so does
   mGBA's or RetroArch's soft-patching. The patch only works on this file:

   | | |
   |---|---|
   | game | Dragon Ball Z - The Legacy of Goku II (USA) |
   | size | 8,388,608 bytes |
   | CRC32 | `204142e1` |
   | SHA-1 | `18e0715dec419f3501c301511530d2edcd590f8b` |

2. **One player:** open the patched game in any GBA emulator. Start a new game; old Legacy of Goku II saves do not
   work with the mod.
3. **Two players:** use [mGBA](https://mgba.io) 0.10 or newer on a computer. Player 2's controller reaches the game
   through a small mGBA script and a helper program, both in the zip. To play with a friend somewhere else, one of
   you hosts and the other joins through [Parsec](https://parsec.app).

Step-by-step setup, the controls and the co-op rules are in the manual, [MANUAL.md](MANUAL.md), which is also in the
zip as `README.md`.

Two players on Windows is how the game was played and tested. The Mac helper is new and has not been played through
yet. RetroArch and phone emulators run one player only.

## Problems

Open an [issue](../../issues). Say what you did, where you were, and whether you played alone or with two players.

## Credits and disclaimer

Made by Eldrin Studios with Claude (Anthropic). Art imported from *Dragon Ball Z: Buu's Fury* (Webfoot Technologies
/ Atari). The full credits are in the manual.

This is a free, non-commercial fan project. It is not affiliated with, endorsed by or sponsored by Bandai Namco, Toei
Animation, Funimation, Webfoot Technologies, Atari or Nintendo. Dragon Ball, Dragon Ball Z and all related names,
characters and art belong to their owners (Bird Studio / Shueisha, Toei Animation and their licensees). This
repository and its releases contain no game ROM. Do not sell the patch or bundle it with a ROM.
