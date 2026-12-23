![The Legacy of Hercule](images/banner.png)

# The Legacy of Hercule

A free fan ROM hack of *Dragon Ball Z: The Legacy of Goku II* (Game Boy Advance, USA). It adds a second player,
makes Hercule playable, and adds new chapters, bosses and side modes.

**You need the USA version of the ROM.** The patch only works on *Dragon Ball Z: The Legacy of Goku II* (USA). European and other versions will not work. Bring your own copy; no ROM is included or linked.

**[Download v1.0.6](../../releases/latest)** · [Install](#install-about-2-minutes) · [1 player](#1-player) · [2 players on Windows](#2-players-on-one-windows-pc) · [2 players on a Mac](#2-players-on-one-mac) · [Online](#2-players-online) · [Controls](#controls)

**Download**: get `legacy-of-hercule-v1.0.6.zip` from the latest release. The zip holds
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

## Install (about 2 minutes)

You need your own ROM of *Dragon Ball Z: The Legacy of Goku II*, **USA version**. We can't share it or say where to get it.

1. Download `legacy-of-hercule-v1.0.6.zip` and unzip it.
2. Open [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser.
3. **ROM file:** your original ROM. **Patch file:** `legacy-of-hercule-v1.0.6.bps` from the zip.
4. Press **Apply patch** and save the new file as `legacy-of-hercule.gba`. Your browser may put it in Downloads as `... (patched).gba`; if so, rename it.
5. Open that file in your emulator and start a **new game**. Saves from the original game don't work with the mod.

If the patcher says the ROM doesn't match, it's a different version. The right one has SHA-1 `18e0715dec419f3501c301511530d2edcd590f8b` (CRC32 `204142e1`).

## 1 player

Open the patched game in any GBA emulator: mGBA, RetroArch, a phone emulator. When the game asks **"How many players?"**, press **A** for 1 Player. That's all.

## 2 players on one Windows PC

You need [mGBA](https://mgba.io) 0.10 or newer and [Python 3](https://www.python.org/downloads/). Tick **"Add python.exe to PATH"** when you install Python.

1. Open the patched game in mGBA.
2. In mGBA, open **Tools > Scripting...**, then **File > Load script**, and pick `p2_input.lua` from the zip's `two-player` folder.
3. Double-click `Player2-Windows.bat` in the same folder. Leave its window open while you play.
4. Player 2 presses any button on an Xbox-style controller, or uses the keyboard keys below.
5. In the game, answer **"How many players?"** with **B** for 2 Players. It asks every time you start or load a game.

Player 1 plays with mGBA's own keys, or the controller picked in mGBA under **Tools > Settings > Controllers**.

## 2 players on one Mac

Player 1 uses the keyboard and player 2 uses a controller (Xbox, PlayStation or Switch Pro, by USB or Bluetooth).

1. Install [mGBA](https://mgba.io) 0.10 or newer. If macOS blocks it, allow it under **System Settings > Privacy & Security**.
2. Open **Terminal** and run `python3 --version`. If your Mac offers to install the developer tools, say yes and wait for it to finish.
3. Open the patched game in mGBA. In **mGBA > Preferences... > Controllers** (the menu bar at the top of the screen), make sure no gamepad is chosen, or the controller will move player 1 too.
4. In mGBA, open **Tools > Scripting...**. Click the Scripting window, choose **File > Load script...** in the menu bar at the top of the screen, and pick `p2_input.lua` from the zip's `two-player` folder.
5. In Terminal, type `bash` and a space, drag `Player2-Mac.command` from the `two-player` folder onto the Terminal window, and press **Return**. Don't double-click the file; macOS blocks it. The first time, it installs pygame, which reads the controller. Leave the window open while you play.
6. Press a button on player 2's controller. Terminal should say `player 2's controller:` and its name.
7. In the game, answer **"How many players?"** with **B** for 2 Players.

If pygame won't install, or you use Homebrew's Python, use the Mac's own Python. Type `cd` and a space, drag the `two-player` folder onto Terminal and press Return, then run these one at a time:

- `/usr/bin/python3 -m pip install --user pygame`
- `/usr/bin/python3 p2_pad.py`

2 players on a Mac is new. It's been run on an M2 Mac with a simulated controller, but nobody has played through it with a real one yet. If something doesn't work, please tell us.

## 2 players online

The game runs on one computer, and your friend joins through [Parsec](https://parsec.app) (free).

1. The host sets up 2 players as above. This was tested with a Windows host.
2. The friend connects to the host in Parsec, and the host allows their gamepad.
3. The friend presses a button on their controller and becomes player 2.

## Controls

| GBA button | What it does | Player 1 (mGBA's default keys) | Player 2 keyboard | Player 2 controller (Xbox) |
|---|---|---|---|---|
| D-pad | move; tap a direction twice to dash | arrow keys | I J K L | d-pad or left stick |
| A | punch, talk, confirm | X | O | B or Y |
| B | use the selected ability | Z | U | A or X |
| L | choose the next ability | A | [ | LB |
| R | same as the original game | S | ] | RB |
| Start | status, items, journal | Enter | M | Start |
| Select | player 2: switch character | Backspace | N | Back / View |

Player 1's keys are mGBA's defaults. Change them in mGBA under **Tools > Settings > Keyboard** (on a Mac, **mGBA > Preferences... > Keyboard**).

## Tips

- **Where to go next:** press Start and open the Journal. A star on the world map marks the place.
- **Partner down?** Stand next to them and hold **A** for 3 seconds. You have 60 seconds.
- **World Tournament:** fly to Papaya Island, south-west of West City. It's open as soon as you can fly.
- **Super Saiyan Hercule:** he learns it after the Cell Games. Press **L** until it's selected, then **B**.
- **Difficulty** is chosen once, at the start of a new game.
- **Save often.** The Cell Games are fight after fight with no save pad in between.

## Player 2 isn't working?

- The mGBA scripting window should say `p2_input: listening on 7777`. If not, click the Scripting window, choose **File > Reset**, and load the script again.
- The helper window should say `connected to 127.0.0.1:7777` (Windows) or `connected to mGBA` (Mac).
- On Windows, if the helper closes or says Python isn't found, reinstall Python with "Add python.exe to PATH" ticked.
- Did you press **B** at "How many players?"? Load your save again to get the question back.
- RetroArch and phone emulators can only run 1 player.

## The full manual

[MANUAL.md](MANUAL.md) (also in the zip as `README.md`) has other ways to patch, the co-op rules, the
difficulty table and where to find every side mode.

Tested with two players on Windows with mGBA 0.10.5. Real GBA hardware and the link cable are untested.

## Problems

Open an [issue](../../issues). Say what you did, where you were, and whether you played alone or with two players.

## Credits and disclaimer

Made by Eldrin Studios with Claude (Anthropic). Art imported from *Dragon Ball Z: Buu's Fury* (Webfoot Technologies
/ Atari). The full credits are in the manual.

This is a free, non-commercial fan project. It is not affiliated with, endorsed by or sponsored by Bandai Namco, Toei
Animation, Funimation, Webfoot Technologies, Atari or Nintendo. Dragon Ball, Dragon Ball Z and all related names,
characters and art belong to their owners (Bird Studio / Shueisha, Toei Animation and their licensees). This
repository and its releases contain no game ROM. Do not sell the patch or bundle it with a ROM.
