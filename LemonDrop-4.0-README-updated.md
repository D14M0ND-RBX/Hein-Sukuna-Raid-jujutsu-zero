# LemonDrop 4.0

LemonDrop is a modular Roblox macro application. The shared application and launcher are kept separate from individual game modules, so game-specific code does not need to be placed into one enormous file.

## Current development status

**The current work is focused on the shared LemonDrop application and its modular structure. Game-specific setup, testing, tuning and feature work are deferred until the main PC is available again.**

The game folders are included in this build as the existing project work, but their instructions below are for the main-PC phase. Do not treat the game workflows as fully tested or finished just because their files are present. Any behaviour that depends on Roblox gameplay, screen recognition, timing, recording or replay still needs to be tested on the main PC.

## Start the application

1. Extract the complete ZIP to a normal folder. Do not run LemonDrop from inside the ZIP.
2. Double-click `LemonDrop.bat`.
3. On first launch, the launcher installs the Python dependencies listed in `requirements.txt` if needed, then starts the application.
4. `Build_EXE.bat` can be used to build `LemonDrop.exe`. Keep the EXE alongside the `app` and `games` folders; it relies on those folders being present.

## Project structure

```text
LemonDrop/
  LemonDrop.bat          Launches the application
  Build_EXE.bat          Builds the executable
  requirements.txt       Python dependencies
  app/
    main.py              Application startup and game-module loading
    core.py              Shared application systems and macro engine
    ui.html              Shared application interface
    Glint.bat            Bundled Glint launcher
  games/
    jujutsu_zero/        Jujutsu Zero game module and its assets
    toilet_tower_defence/ Toilet Tower Defence module, assets and unit list
```

## Modular game architecture

The shared application lives in `app/`. Game-specific functionality belongs in its own folder under `games/`.

At startup, LemonDrop scans the `games/` directory and attempts to load each game folder independently. A game module supplies its own `game.py`, `settings.html` and `ui.js`; it can also contain an `images/` folder and other game-specific data files. The shared application provides the common window, settings framework, input handling and engine infrastructure.

A game module that fails to load is reported in the application log and skipped, rather than automatically preventing other valid modules from loading. Game IDs must be unique. Methods added to the shared `Engine` and `Api` classes must use game-specific prefixes to avoid name clashes.

This is the current modular structure, not a promise that every future game can be installed by simply dropping in any arbitrary folder. New modules still need to follow the interface expected by LemonDrop and be tested.

## Shared hotkeys

The current defaults are:

- **F5** — Start
- **F6** — Stop
- **F8** — Record, where the selected game module supports recording

The keys can be changed in Settings. Start, stop and record must use different keys.

---

# Main-PC phase: game-specific setup and testing

**Everything in this section is for when the main PC is available.** The notes describe the intended setup and the current project files; they are not a claim that the workflows have been fully validated on the current PC.

## Jujutsu Zero

The Jujutsu Zero module is intended for the Hein-Sukuna raid workflow.

Main-PC setup and validation checklist:

1. Dock Roblox and check that LemonDrop detects the correct game window.
2. In the Jujutsu Zero Settings, configure the technique, weapon, slot and attack keys.
3. Capture and assign the required screen points: TP, RAID, Teleport, Difficulty, Create and Portal 1. Confirm the TP route in-game: Cursed Prodigy, Hein Sukuna, then Teleport.
4. Capture the boss-bar image and use **Test scan** to check recognition against the real game window.
5. Run a complete raid and verify the portal fallback, boss detection, win counting and reset behaviour.

The module currently contains logic for trying portals 1, 2 and 3 if the boss bar does not appear within its configured wait, counting a win when the boss bar disappears, and resetting after the boss bar remains absent for the configured period. It also contains an optional recovery key sequence. Confirm all timings and outcomes in-game before relying on them.

## Toilet Tower Defence

The Toilet Tower Defence module contains a recording/replay workflow and a unit-loadout reference list.

Main-PC setup and validation checklist:

1. Dock Roblox and confirm the game window is detected correctly.
2. Use **F8** to begin recording a round and **F8** again to stop.
3. Name and save the recording.
4. Select the saved recording and test replay from beginning to end.
5. Test the win/loss banner detection and the **Win / lost restarts from step 1** option, including repeated rounds.
6. Check the unit list and loadout slots against the current in-game units.

The current module checks the configured win/loss banner images at short intervals. The loadout slots are a reference for which units to equip; they do not equip units in Roblox automatically. Additional unit names can be added to `games/toilet_tower_defence/units.txt`, then checked in the interface on the main PC.

## Adding or developing a game module

When game development resumes on the main PC, each game should remain self-contained in its own folder under `games/`.

| File or folder | Purpose |
|---|---|
| `game.py` | Module ID, display name, defaults, setup and game actions |
| `settings.html` | Game-specific cards and controls shown in Settings |
| `ui.js` | Behaviour for those controls, registered through `GameUI.<ID>` |
| `images/` | Images and recognition templates used by that game |
| Other data files | Game-specific lists or supporting data, kept with that game |

Use a unique module `ID`. Prefix methods added to the shared `Engine` and `Api` classes with the game/module name. Keep game-specific UI, settings, images and data inside that game's folder. Avoid putting every game's logic into `app/core.py` or a single giant script.

Community-created modules and user-customisable game designs are future possibilities, not features confirmed as implemented in this build. They will need a defined module format, validation and safe loading process before being advertised as supported.

## Saved data

The shared application currently stores its settings and game data under `%APPDATA%\HeinSukuna`. Keep that data folder if you replace the LemonDrop application files and want to retain the existing settings, statistics and recordings. Confirm the exact data used by each module during main-PC testing.

## Testing notes

Before calling a game module finished, test it on the main PC with Roblox running. Check window detection, screen coordinates, image recognition, input timing, stop/recovery behaviour, recording/replay and saved-data handling. Record known limitations here rather than describing untested behaviour as complete.
