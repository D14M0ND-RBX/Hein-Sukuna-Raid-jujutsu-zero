# Hein-Sukuna Raid Macro

Runs the Hein Sukuna raid in Jujutsu Unleashed on repeat. Windows 10 or 11 only.
Using macros may break Roblox or game rules, so use it at your own risk.

## 1. Install and start

1. Right-click the zip, choose **Extract All**, and keep the files together in one folder.
2. Double-click `Hein-Sukuna-Macro.bat`.
3. The first start can take a few minutes while it installs what it needs. You need an internet connection.
4. Open Roblox, join Jujutsu Unleashed, then press **Dock Roblox** in the macro.

## 2. Set your click positions (do this once)

**How Grab works:** press **Grab**, move your mouse over the spot in the game, and hold still for 3 seconds. It saves by itself. Grab does not click, so click the button yourself afterwards to open the next menu.

Do these in order, with Roblox docked:

| Step | In the game | In the macro (Settings tab) |
|---|---|---|
| 1 | Press **M** to open the map and scroll all the way out | |
| 2 | Hover over **Cursed Prodigy** | Grab **TP click**, then hover Cursed Prodigy |
| 3 | Hover over **Hein Sukuna** | Grab **RAID click**, then hover Hein Sukuna |
| 4 | Hover over **Teleport** | Grab **Teleport**, then hover Teleport |
| 5 | Wait to arrive (about 7 seconds), then press **F** | |
| 6 | Hover over the difficulty you want | Grab **Difficulty**, then hover it |
| 7 | Hover over **Create** | Grab **Create**, then hover it |
| 8 | Hold right mouse and drag down until the camera looks straight down. Hold **A** for about 1 second, then hover over the Portal 1 spot | Grab **Portal 1** |

Portal 2 needs no position. The macro only walks to it.

If a click lands in the wrong place, grab that position again.

## 3. Snip the boss bar

1. Get into a fight so the boss health bar is on screen.
2. Open the **Images** tab and type `boss_bar` exactly.
3. Press **Snip** and drag a tight box around part of the bar that does not change as the boss loses health, such as the name or frame.

## 4. Choose your settings

- **Slot (1/2):** the number key pressed to equip when the boss appears.
- **Attack Keys:** tick the moves to spam (Z X C V F R T Y).
- **Loops:** how many raids to run. `0` means forever.
- **Stop Key:** F6 unless you change it.
- Cursed Technique, Weapon, Screen Info and Scan Interval can be left alone. They do not change how the raid runs.

Press **Save Settings**.

## 5. Run it

1. Stand in the lobby with all menus closed.
2. Press **Start Raid**.
3. Do not use your mouse or keyboard while it runs.
4. Press **F6** or **Stop** to stop it.

### What it does each raid

1. Points the camera down, opens the map and zooms out.
2. Clicks Cursed Prodigy, Hein Sukuna, then Teleport.
3. Presses F, picks the difficulty and presses Create.
4. Walks into a portal:
   - **Portal 1:** holds A, clicks the Portal 1 spot, holds W.
   - **Portal 2:** holds D, then S.
5. Waits up to 10 seconds for the boss bar. If it never appears, it resets (ESC, R, Enter) and tries the other portal.
6. Equips your slot and attacks. Each time the boss bar disappears it counts a win.
7. Once the bar has been gone for 5 seconds, it resets and starts the next raid.

## Make an EXE (optional)

Keep `Build_EXE.bat`, `requirements.txt` and `Hein-Sukuna-Macro.bat` together, then double-click `Build_EXE.bat`. When it finishes, `Hein-Sukuna-Macro.exe` appears in the same folder. Keep the EXE in that folder so it finds your `images` folder.

## Problems

| Problem | Fix |
|---|---|
| Start Raid does nothing | Read the log on the left. Usually a position or `boss_bar` is missing |
| Roblox will not dock or takes no input | If Roblox runs as administrator, run the macro as administrator too |
| Boss is there but not detected | Snip `boss_bar` again, tighter |
| Setup or build fails | Install Python 3.12 from python.org, tick **Add to PATH**, and try again |

Settings and the log are saved in `%APPDATA%\HeinSukuna`.
