# Hein-Sukuna Raid Macro

Automated Hein Sukuna raid macro for Jujutsu Unleashed. Features Diamond-style UI with docking, 24/7 image scanning, and comprehensive settings.

## Features

- **Diamond-style layout**: Log on the left, docked Roblox in the center, settings on the right
- **24/7 image scanning**: 0.03s intervals for instant boss bar detection
- **Portal alternation**: Automatically switches between Portal 1 and Portal 2 if boss bar doesn't appear within 10 seconds
- **Auto-unequip on raid start**: Presses slot key (1/2) when boss bar is detected
- **Win/loss tracking**: Counts wins when boss bar disappears (0.059s+), losses on timeout
- **Auto-respawn**: ESC + R + Enter when boss bar vanishes for 5+ seconds
- **Client-relative coordinates**: Coordinates scale with Roblox window size for consistency
- **Smooth cursor movement**: Human-like gliding and wiggle clicks
- **Move back option**: Optional S/W movements after teleport for positioning
- **Single-file EXE**: All settings/logs/EXE built into one file for easy access

## Setup

1. Double-click `Hein-Sukuna-Macro-2.1.25-Standalone.bat` to run
2. First run auto-installs Python 3.12 and all dependencies
3. Configure settings in the right panel:
   - Select Cursed Technique (max 1)
   - Select Weapon (max 1)
   - Choose attack keys (z x c v f r t y)
   - Set loop count (0 = infinite)
   - **Grab 6 coordinate points** inside the Roblox window:
     - TP click X/Y
     - RAID click X/Y
     - Teleport X/Y
     - Difficulty X/Y
     - Create X/Y
     - Portal spawn 1 X/Y
   - Set stop key (default F6)
   - Set scan interval (default 0.03s)
   - Enable "Move back" if you want S/W movements after teleport

## Images Required

Use the Snip tool in the Images tab to capture these from your game:

- **`boss_bar`** - Boss health bar (REQUIRED - only image you need to snip)

Note: Portal images are no longer required. The macro uses coordinate clicks for portal navigation instead of image detection.

## Usage

1. Click "Dock Roblox" to embed the game window in the center panel
2. Click "Start Raid" to begin
3. Macro follows the plan:

   **First loop (initial start):**
   - Wait 3 seconds
   - Camera align (center cursor, RMB down, drag 1200px in 20 steps)
   - Open map (M)
   - Zoom out (50 wheel notches)
   - Click TP
   - Click RAID
   - Click Teleport
   - Wait 7 seconds (or 6s + S for 0.34s if Move back enabled)
   - Press F
   - Click Difficulty
   - Click Create
   - Portal 1: Hold A 0.724s → click Portal Spawn 1 → hold W 1.454s
   - Wait for boss bar (10s timeout)
   - Attack with selected keys while boss bar visible
   - Boss bar gone for 0.059s+ = WIN (counted)
   - Boss bar gone for 5s+ = reset (respawn next loop)

   **Subsequent loops (after boss bar reset):**
   - ESC + R + Enter (respawn)
   - Wait 3 seconds
   - Camera align, map, zoom, clicks...
   - **Portal alternation**: If previous loop timed out (no boss bar in 10s), use Portal 2:
     - Portal 2: Hold D 1.746s → hold S 0.516s → (optional W if Move back)
   - Continue as above

4. Press stop key (F6) or click "Stop" to halt

## Portal Logic

The macro automatically alternates between two portal strategies:

- **Portal 1** (default): Hold A 0.724s → click Portal Spawn 1 coordinate → hold W 1.454s
- **Portal 2** (fallback): Hold D 1.746s → hold S 0.516s → (optional W if Move back)

If the boss bar doesn't appear within 10 seconds after Create, the macro switches to Portal 2 for the next attempt. When a raid completes successfully (boss bar appears), it switches back to Portal 1.

## Win/Loss Detection

- **Win**: Boss bar disappears for 0.059+ seconds (raid completed)
- **Loss**: Boss bar never appears within 10 seconds (timeout → portal switch)
- **Reset**: Boss bar gone for 5+ seconds (respawn for next loop)

## Building EXE

Double-click `Build_EXE.bat` to create a standalone executable.

## Settings Saved

Configuration and stats are saved to `%APPDATA%\HeinSukuna\hein_sukuna.cfg`.

Logs are saved to `%APPDATA%\HeinSukuna\hein_sukuna.log`.

## Coordinate System

Coordinates are **client-relative** - they scale with the Roblox window size. This means if you resize the Roblox window, the macro will still click the correct relative positions.

When you grab coordinates, they are saved as `{x, y, w, h}` where `w` and `h` are the reference window dimensions. The macro scales these to the current window size before clicking.

## Troubleshooting

- **"Missing required image templates"**: Open Images tab and snip `boss_bar` with that exact name
- **"Missing or out-of-range click coordinates"**: Grab all 6 coordinate points inside the Roblox window
- **Boss bar not found**: Increase the scan interval or adjust the boss_bar image threshold
- **Wrong click positions**: Re-grab coordinates after resizing the Roblox window
