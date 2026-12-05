<div align="center">

<img src="images/banner.jpg" width="100%" alt="Power Drill Fixer">

### Launcher and speedrun options for Power Drill Massacre 0.04 and 0.05

Quick restart · In-game timer · Keyboard inventory · Auto run · Custom keys · Video settings · Start with the flashlight

[**Download the latest version**](../../releases)

Unofficial tool made by **Kromer** · 2026 · Windows · Free to use · Closed source ([license](LICENSE.txt))

</div>

---

In version 0.05 the *New Game* option of the pause menu does nothing, so every new attempt means closing the game, opening it again and going through the logos and the main menu. In version 0.04 it works, but not during a dialogue, a cutscene or the death screen. Power Drill Fixer solves that with **one key** that works at any moment of the run, and adds a few other things that speedrunners asked for.

You open the game with the launcher, check the options you want and press **PLAY**. `Power Drill Massacre.exe` still opens the **original game**, without any of these options. No game file is replaced.

<div align="center">
<img src="images/launcher_0.04.png" width="49%" alt="Main window of the launcher for 0.04, with a checkbox for each option"> <img src="images/launcher.png" width="49%" alt="Main window of the launcher for 0.05, with a checkbox for each option">
<br><sub>The launcher for 0.04 and the launcher for 0.05</sub>
</div>

## Contents

- [Features](#features)
- [Which file to download](#which-file-to-download)
- [Requirements](#requirements)
- [Install](#install)
- [Update](#update)
- [Uninstall](#uninstall)
- [Options in detail](#options-in-detail)
  - [Quick restart](#quick-restart)
  - [In-game timer](#in-game-timer)
  - [Keyboard inventory and prompts](#keyboard-inventory-and-prompts)
  - [Auto run](#auto-run)
  - [Start with the flashlight](#start-with-the-flashlight)
  - [Custom keys](#custom-keys)
  - [Video settings](#video-settings)
  - [Using the options without the launcher](#using-the-options-without-the-launcher)
- [For leaderboard moderators](#for-leaderboard-moderators)
- [Files](#files)
- [Safety and privacy](#safety-and-privacy)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Reporting a problem](#reporting-a-problem)
- [License and credits](#license-and-credits)

## Features

| Option | What it does | Default | 0.04 | 0.05 |
|---|---|---|:---:|:---:|
| **Quick restart** | Hold a key during a run to start over from the opening cutscene. | On, `F9`, hold 0.5 s | ✅ | ✅ |
| **In-game timer** | Run timer in the game's own font, without the door loadings. | On, top left | ✅ | ✅ |
| **Keyboard inventory and prompts** | Inventory, YES / NO, menus and death screen with WASD or the arrows. | On | — | ✅ |
| **Auto run** | Megan runs whenever she moves, without holding the Run key. | Off | ✅ | ✅ |
| **Start with the flashlight** | Megan already has the flashlight. In 0.05 you choose: in the inventory or equipped. | Off | ✅ | ✅ |
| **Custom keys** | Change the keys and mouse buttons of the game. | Off | ✅ | ✅ |
| **Video settings** | Resolution, full screen or window, quality and video effect, saved in the launcher. | Off | ✅ | ✅ |

Every option is independent. Uncheck them all and the game plays like the original.

Version 0.04 has no inventory, and its menus and YES / NO questions already work with the keyboard. That is why the keyboard option does not exist there.

## Which file to download

The two versions of the game run on different engines, so each one has its own package. The files inside have the same names: **do not mix them**.

| Your game | File |
|---|---|
| **Power Drill Massacre 0.04** | `Power_Drill_Fixer_v1.2.0_for_PDM_0.04.zip` |
| **Power Drill Massacre 0.05** | `Power_Drill_Fixer_v1.2.0_for_PDM_0.05.zip` |

Both files are in the same release. If you put the wrong one in the game folder, the launcher tells you and does not open the game.

To know which version you have, look at the game folder: only 0.05 has a folder called `MonoBleedingEdge`.

## Requirements

- Windows, with **.NET Framework 4**. It already comes with Windows 8, 10 and 11.
- Your own copy of **Power Drill Massacre version 0.04 or 0.05**. The game is **not** included.

> [!IMPORTANT]
> Other versions of the game do not work. The launcher warns you if it finds the wrong version.

## Install

1. Close the game.
2. Download the [file for your version of the game](#which-file-to-download) from the [releases page](../../releases). Do not use the "Source code" files that GitHub adds to every release: they only have this page.
3. Extract everything into the game folder, next to `Power Drill Massacre.exe`. It should look like this:

   ```text
   Power Drill Massacre\
   ├── Power Drill Massacre.exe        (original game)
   ├── Power Drill Massacre_Data\      (original game)
   ├── Power Drill Fixer.exe           <- new
   ├── version.dll                     <- new
   └── Power Drill Fixer\              <- new
   ```

4. Open **`Power Drill Fixer.exe`**, choose the options and press **PLAY**. You can make a shortcut to it.

Windows may say *"Windows protected your PC"* the first time, because the launcher has no paid digital signature. Click **More info** > **Run anyway**.

To check that it is working, look at the bottom left corner of the main menu: there is a small line with `Power Drill Fixer`, the version and the options in use.

## Update

Close the game and extract the new version over the old one, replacing the files. Your options and times are kept.

<details>
<summary>Coming from one of the test versions for 0.05 (PDM Restart or PDM Speedrun)</summary>

These are the old names of this mod.

1. Accept replacing `version.dll`.
2. To keep your options and times, move `settings.ini` and `times.txt` from the `PDM Speedrun` folder to the `Power Drill Fixer` folder.
3. Delete `PDM Speedrun Launcher.exe` and the `PDM Speedrun` and `PDM Restart` folders.

</details>

## Uninstall

Delete `Power Drill Fixer.exe`, `version.dll` and the `Power Drill Fixer` folder. Nothing else was changed in the game or in Windows.

The only thing that stays, and only in 0.05, is the video you chose in the launcher, because the game has the same options. You can change them in the **OPTIONS** of the game.

If you only want to play the original game once, you do not need to uninstall: open `Power Drill Massacre.exe` directly.

## Options in detail

The choices are saved when you press PLAY or close the launcher.

### Quick restart

Hold **F9** during a run and the game starts over from the opening cutscene. It is the same as choosing **New Game** in the main menu: nothing is kept from the previous attempt, and the keys are placed at random again.

- It works in the opening cutscene, gameplay, dialogues, pause menu, inventory, death screen and endings. It does nothing in the main menu.
- **To change the key:** click the `F9` box and press another one. Right-click to go back to F9.
- **To change how long it has to be held:** click the box next to it. The choices are 0.25 s, 0.5 s, 1 s and `PRESS`, which restarts right away.
- If the key you choose already does something in the game, the launcher tells you.

### In-game timer

<div align="center">
<img src="images/timer_0.04.jpg" width="640" alt="Version 0.04 of the game with the run timer in the top left corner">
</div>

| Event | When |
|---|---|
| **Start** | When you gain control of Megan, at the end of the opening cutscene. |
| **Pause** | Doors and *Retry*: from the start of the fade to black until the new area is fully visible. |
| **End, Bad Ending** | On the enemy's final hit. |
| **End, True Ending and 100%** | On the cut to the camera outside the factory. In 0.04 that is the white screen. |
| **End, Die%** | When Megan dies, only with the `DIE%` box checked. |

These are the same rules as the Game Time of the PDM 0.04 and 0.05 auto splitters for LiveSplit. The pause menu, the inventory, the dialogues and the cutscenes are not loadings, so they **do** count.

- **Colors:** white is running, grey is paused in a loading, yellow is the final time.
- **Position:** `TOP LEFT` or `TOP RIGHT`.
- **`DIE%`:** leave it off in the other categories, or the timer will stop if you die and choose *Retry*.
- **`times.txt`:** the game closes itself after the endings, so every final time is also saved in `Power Drill Fixer\times.txt`. The **TIMES** button opens it, and the launcher shows the last one.

> [!NOTE]
> This timer does not replace the timing method of your leaderboard. Check the rules of your category to know which time counts.

### Keyboard inventory and prompts

*Only in 0.05.*

<div align="center">
<img src="images/inventory.png" width="640" alt="Inventory of version 0.05 with the run timer in the top left corner and an item selected with the keyboard">
</div>

The inventory, the YES / NO questions, the pause menu, the main menu and the death screen without the mouse.

| Key | What it does |
|---|---|
| **W A S D** or the arrows | Choose |
| **Space** (the Action key) or **Enter** | Confirm |
| **Q** or **Backspace** | Go back from Equip / Examine, or close a document |
| **Esc** | Open and close the inventory, as always |

You can move the mouse at any time to use it normally. The next key goes back to the keyboard.

### Auto run

Just hold the key to walk and Megan runs. You do not need to hold the Run key (`Left Shift`) at the same time.

- It is the same as holding the Run key all the time: the speeds are the ones of the original game, not faster.
- It works in every direction, and in the three control modes of 0.05. In the Tank controls of 0.05, walking backwards is always slow, as in the original game.
- The Run key keeps working, so nothing happens if you hold it out of habit.
- While this option is on there is no way to walk slowly with the keyboard. Uncheck it if you need that.

### Start with the flashlight

Megan has the flashlight as soon as you gain control. The one in the woods is gone, so there are never two of them.

**In 0.05**, click the box next to the option to choose how she starts:

| Choice | How the run starts | Line in the corner |
|---|---|---|
| **IN THE INVENTORY** | Megan has it, but you still have to equip it. | `STARTS WITH FLASHLIGHT` |
| **ALREADY EQUIPPED** | It is in her hand, the same as choosing **Equip** in the inventory. | `STARTS WITH FLASHLIGHT EQUIPPED` |

**In 0.04** there is nothing to choose, because the game has no inventory: the flashlight is in her hand, the same as picking it up in the woods. The line in the corner shows `STARTS WITH FLASHLIGHT`.

The light always starts off. Press the Flashlight key (`F`) to turn it on.

> [!WARNING]
> This changes the route of the run, and in 0.05 starting with it equipped also skips opening the inventory. Check the rules of your category before using it. The line in the corner always shows this option first.

### Custom keys

**CHANGE KEYS** opens the list with every key of the game. The list is not the same in the two versions, because the controls of the game are different.

<div align="center">
<img src="images/keys_0.04.png" width="49%" alt="Window with the list of keys of version 0.04"> <img src="images/keys.png" width="49%" alt="Window with the list of keys of version 0.05">
</div>

- Click a key and press the new one. For a mouse button, click again on the same box.
- Right-click goes back to the original key.
- If one key does two things, the launcher shows it in yellow.
- The **P** key, accented letters and punctuation keys are not accepted. P is used by the game itself: it turns the black fade off in 0.05 and resets the camera in 0.04.
- The gamepad and the mouse movement do not change.
- **In 0.04**, the keys only count while the **CONTROLLER** option of the game is on **MOUSE/KEYBOARD**. `Enter` and `Space` always keep working in the dialogues and menus, so you cannot get stuck in one of them.

### Video settings

Click **CHANGE VIDEO...** to choose how the game opens. The launcher keeps the choices: they are still there the next time, and the game follows them every time you press PLAY.

<div align="center">
<img src="images/video_0.04.png" width="49%" alt="Video settings of the launcher for 0.04: resolution, display, quality and video effect"> <img src="images/video.png" width="49%" alt="Video settings of the launcher for 0.05: resolution, display, quality and video effect">
</div>

| | 0.04 | 0.05 |
|---|---|---|
| **Resolution** | The ones of your monitor, and the ones of the game | The same |
| **Display** | Full screen, borderless window, window | Full screen, window |
| **Quality** | Fastest, Fast, Simple, Good, Beautiful, Fantastic | Potato, Bad, Good |
| **Video effect** | VHS, DVD | VHS, RENTAL, OFF |

- The main window shows what is chosen, below the name of the option. If you uncheck it, the launcher does not touch the video of the game, and your choices are kept for another time.
- **RESET** goes back to how the game comes.
- **In 0.05** these are the same options as in the **OPTIONS** of the game, plus the resolutions that the game does not have. They are written in the options file of the game when it opens, so the menu of the game shows them too. You can still change them there, but only until you close the game: the next time, it opens with the ones of the launcher.
- **In 0.04** the game does not save any video option and always opens in 640 x 480. The VHS / DVD option of the game still works, and keeps the resolution you chose.
- **Frame rate:** version 0.04 stays at 60 frames per second with any choice, as in the original. In 0.05 it depends on the quality, as in the original too: GOOD follows your monitor (VSync), BAD and POTATO have no limit.
- **Light:** in 0.04, the quality changes textures, shadows and distant details, but the light is always the original one. No level makes the game brighter.

> [!NOTE]
> If you also play 0.05, the original 0.04 opens with the quality you use there, because the two games keep it in the same place in Windows. In the lower levels, the original 0.04 has no frame rate limit and the flashlight is much brighter. With this option on, that does not happen.

### Using the options without the launcher

Check **"Also use these options when the game is opened without the launcher"** if you open the game from another program. It is off by default, so that `Power Drill Massacre.exe` stays original. Only the **BORDERLESS WINDOW** of 0.04 needs the launcher: without it, the game opens in a normal window.

## For leaderboard moderators

<div align="center">
<img src="images/corner.png" width="800" alt="The line in the bottom left corner of 0.05: Power Drill Fixer 1.2.0, STARTS WITH FLASHLIGHT EQUIPPED, Hold F9 to restart, Timer, Keyboard menus, Video settings">
<br>
<img src="images/corner_0.04.png" width="800" alt="The line in the bottom left corner of 0.04: Power Drill Fixer 1.2.0, STARTS WITH FLASHLIGHT, Hold F9 to restart, Timer, Auto run, Video settings">
</div>

- **The line in the corner lists every option in use.** It appears in the main menu and in the opening cutscene, and again after every quick restart, so it is in the recording of every attempt.
- **Only "Start with the flashlight" changes the items of a run.** In 0.05, the line shows whether she starts with it equipped. The other options do not change the items, the enemy, the random generator or the speeds of the game.
- **"Auto run" saves holding a key, nothing else.** Megan moves at the same speed as when the Run key is held. The line in the corner shows `Auto run`.
- **"Video settings" only changes the image.** In 0.05 they are the options of the game itself. In 0.04 the game stays at 60 frames per second and with the original light in every quality level. The line in the corner shows `Video settings`.
- **The quick restart is a full New Game.** It goes through the opening cutscene, with everything placed at random again. The flashlight, the keys and the enemy of the previous attempt are not kept.
- **No game file is changed.** `version.dll` passes the calls of the original Windows file along and starts the mod. `PowerDrillFixer.dll` has the options. The launcher writes `settings.ini` and opens the game.
- **Checking the files:** every release comes with the SHA-256 of its files. In PowerShell, inside the game folder:

  ```powershell
  Get-FileHash "Power Drill Fixer.exe", "version.dll", "Power Drill Fixer\PowerDrillFixer.dll"
  ```

Whether the mod is allowed, and in which categories, is always the decision of the leaderboard.

## Files

| File | What it is |
|---|---|
| `Power Drill Fixer.exe` | The launcher |
| `version.dll` | Starts the mod together with the game |
| `Power Drill Fixer\PowerDrillFixer.dll` | The mod |
| `Power Drill Fixer\README.txt` | Short instructions |
| `Power Drill Fixer\LICENSE.txt` | License |
| `Power Drill Fixer\settings.ini` | Your options. Created by the launcher |
| `Power Drill Fixer\times.txt` | Your final times. Created at the end of the first run |
| `Power Drill Fixer\log.txt` | What happened the last time the game was opened |

## Safety and privacy

- It does not use the internet and does not collect any data.
- It does not ask for administrator rights and does not write to the Windows registry.
- It only writes `settings.ini`, `times.txt` and `log.txt`, inside the `Power Drill Fixer` folder. With **Video settings** on, in 0.05, it also writes the four video options in the file where the game keeps its own options.

Some antivirus programs may be suspicious of `version.dll`, because the game loads it on startup. Download it only from the [releases page](../../releases) of this repository and compare the SHA-256.

## Troubleshooting

| Problem | What to do |
|---|---|
| The launcher shows a message in yellow and PLAY is disabled | The message says what is missing. Usually the files are not next to `Power Drill Massacre.exe`, or only part of the new version was copied. |
| The options do nothing and there is no line in the corner | The game was opened without the launcher, or `version.dll` is not next to the `.exe`. Your antivirus may also have removed it. |
| The custom keys do nothing in 0.04 | In the OPTIONS of the game, put CONTROLLER on MOUSE/KEYBOARD. |
| The video I choose in the OPTIONS of 0.05 goes back when I open the game | **Video settings** is checked, so the choices of the launcher are used. Change them there, or uncheck it. |
| The game does not fit on the screen, or opens with a wrong image | Open the launcher, click **CHANGE VIDEO...** and then **RESET**. |
| F9 does nothing | Hold it for half a second. It does not work in the main menu. If a recording program uses the same key, choose another one. |
| The timer stopped when Megan died | `DIE%` is checked. |
| *"Windows protected your PC"* | **More info** > **Run anyway**. The launcher has no paid digital signature. |
| The launcher says that this is another version of the game | You downloaded the package of the other version. [Get the right one](#which-file-to-download) and replace the files. |

## Known limitations

- Only versions 0.04 and 0.05 of the game, each one with its own package.
- Gamepads: the mod has not been tested with one. Custom keys do not apply to them, and Auto run does.
- Quick restart plays the opening cutscene again, because that is how a New Game starts.
- It was made and tested on Windows 10. It should also work on Windows 8 and 11.
- The in-game timer and LiveSplit read the game at slightly different moments, so differences of a few hundredths of a second are normal.

## Reporting a problem

Open an [issue](../../issues) with:

- what you expected and what happened;
- the version of the game (0.04 or 0.05), of Power Drill Fixer and of Windows;
- the options you had on (the line in the corner shows them);
- the file `Power Drill Fixer\log.txt`, copied **before** you open the game again, because it starts over every time;
- a video, if you have one.

## License and credits

**Copyright © 2026 Kromer. All rights reserved.**

Power Drill Fixer is **closed source**. It is free to download and use for playing, practising, speedrunning, recording and streaming, including on monetized channels.

You may **not**, without written permission from the author, re-upload or redistribute it, sell it, modify it, decompile it, or remove the credits. To share it, share the link to this page. The complete terms, in English and Portuguese, are in [LICENSE.txt](LICENSE.txt).

Power Drill Fixer is an unofficial tool made by a fan. It is not affiliated with, sponsored or approved by Puppet Combo or Vague Scenario LLC. Power Drill Massacre, its name, images, sounds and fonts belong to their respective owners. The banner is fan art based on the cover of the game, and the other images show the game only to explain how the tool works.

