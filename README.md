<p align="center"><img src="art/banner_420x96.png" alt="Olympus 360 Save Tool" width="630"></p>

# Olympus 360 Save Tool

**The save manager for your Xbox 360** — created by **V£XNØIR**.

Inspired by Apollo Save Tool on the PS4/PS3: back up, copy, resign and fix your saves, edit achievements, apply cheats, and get saves, cheats, mods, game patches and ported mods straight from the [Online Database](https://github.com/VEXN0IR/Olympus360-Database) on GitHub.
For Xbox 360 consoles running **RGH / JTAG**, **Peer Pressure** or **BadUpdate**. Built only with open-source tools — no Xbox 360 SDK.

**[⬇ Download the latest version (Releases)](https://github.com/VEXN0IR/Olympus360/releases/latest)** · [Changelog](CHANGELOG.md) · [Online Database](https://github.com/VEXN0IR/Olympus360-Database)

<p align="center"><img src="art/boxart_900x600.png" alt="Olympus 360 cover" width="720"></p>

## What it does

| | |
|---|---|
| **HDD Saves** | Pick a profile, then **A** Mods & Patches, **X** Cheats or **Y** All saves. Every save: apply cheats, copy to another profile, export to USB, back up, restore, extract and import files, verify hashes & signature, rehash & resign, details, export for the database. |
| **USB Saves** | Copy saves from a USB stick into an HDD profile, signed for this console — plus cheats, extract/import, verify, resign, back up and export. |
| **Trophies** | Achievement editor: lock and unlock achievements, with the achievement pictures taken from the game's own files. New in 1.5: **avatar awards** (**Y** on a game) — unlock the clothes and props a game gives your avatar, from the profile or from the game's own files. |
| **Online Database** | Saves, cheats (`.savepatch`), mod files and game patches shared by other players, downloaded over HTTPS straight from GitHub. Works from a USB copy without the internet. New in 1.5: **original Xbox saves**, copied to where the 360's backward compatibility keeps them. New in 1.5.1: **PaP Loader** for *Black Ops II*, installed in one step for Peer Pressure or as a Dash Launch plugin (RGH/JTAG, BadUpdate) - only the copy signed by V£XNØIR. |
| **Ported mods** | New in 1.2: PC/PS2 mods converted for a 360 game (e.g. with BullyPort360), even ones that change multi-gigabyte files like Bully's `Stream\World.img`. Olympus shows the mod's source, port tool, credits, warnings and the space it needs; downloads its data from GitHub Releases straight to the drive (resumable, SHA-256 checked); applies small deltas against your own untouched files; moves every original into a backup folder; and puts them all back with **Remove** — even after a power cut. Mods can come with **presets** you switch any time, and Black Ops II GSC mods install into **PaP Loader**'s folder, with a file check and the loader's signed **run logs** (view, copy to USB). |
| **Game patches** | Patches with settings that change a game and come out again cleanly — e.g. **360 GTA SA+** and **Weazel Audio Injector 360** for the original Xbox *GTA San Andreas*, **360 GTA VC+** and **360 GTA VC+ Checkpoints** for *GTA Vice City*. Since 1.1 a patch can also change a file in a game's subfolder (like `data\main.scm`). |
| **Tools** | Console info & self-test, back up / export / resign all saves of a profile, network test, check for updates. |

<p align="center">
<img src="art/screenshot_1.png" width="420"> <img src="art/screenshot_2.png" width="420"><br>
<img src="art/screenshot_3.png" width="420"> <img src="art/screenshot_5.png" width="420">
</p>

## Install

1. Download `Olympus360_v1.5.1.zip` from **[Releases](https://github.com/VEXN0IR/Olympus360/releases/latest)** and unzip it.
2. Copy the `Olympus360` folder to your console, e.g. `Hdd1:\Apps\Olympus360\` (anywhere on the hard drive or a USB stick works).
3. Launch `default.xex` from Aurora or any file manager.

Olympus keeps its settings, log and backups in `Hdd1:\Olympus360\`, made the first time it runs.

**Controls:** D-pad + A to choose, B back, X / Y / START where the bottom line says so, BACK on the main menu exits.

### Show it in Aurora like a game

Olympus 360 carries its own name and icon (title ID `FFFF0360`), so Aurora lists it as **Olympus 360** with its icon.

1. In Aurora's settings, under Content, add the folder that holds `Olympus360` (e.g. `Hdd1:\Apps\`) as a scan path and let it scan.
2. Art — either:
   - copy the four files from **Aurora art\Asset files** in the zip (`GCFFFF0360.asset`, `GLFFFF0360.asset`, `BKFFFF0360.asset`, `SSFFFF0360.asset`) into `<Aurora>\Data\GameData\FFFF0360_xxxxxxxx\` (the folder starting with `FFFF0360_`, made by the scan), then restart Aurora; or
   - load the PNGs from **Aurora art\Pictures** with Aurora Asset Editor on a PC (cover, icon, banner, background, screenshots).

## Quick start

Five things to try first. **A** chooses, **B** goes back, and the bottom line of every screen shows the other buttons.

1. **Put a save from a USB stick on your console.** *USB Saves* > pick the save > *Copy to an HDD profile* > pick the profile. Olympus signs it for your console and profile, so the game accepts it.
2. **Download something from the Online Database.** *Online Database* > *Game saves* or *Mods and Patches* > the game > the item > **A**.
   - A **save** asks where to go: *Install into an HDD profile* (signed for you) or *Copy to USB*.
   - A **game patch** asks "Choose its settings and install now?": change the settings with **A**, then *Install with these settings*. *Remove* takes it out again.
   - **Cheats** and **mod files** wait in the game's list (step 3).
3. **Use cheats, mods and patches.** *HDD Saves* > pick a profile, then:
   - **X (Cheats)** > the game > tick cheats with **A** > **X** applies them > pick the save. Olympus backs the save up first.
   - **A (Mods & Patches)** > the game > the item > install, change its settings, or remove it.
4. **Unlock or lock achievements.** *Trophies* > the profile > the game > **A** ticks or unticks, **X** ticks all, **START** saves. Olympus backs up the whole profile first. **Y** opens the game's **avatar awards** (same keys).
5. **Back everything up.** *Tools* > *Back up all saves of a profile*. Any backup can be put back with *Restore a backup* on the save.

## Online Database

Olympus reads the [Olympus 360 Online Database](https://github.com/VEXN0IR/Olympus360-Database) directly. Every download is checked against the database's list (size and SHA-1) before it's used.

- **No internet on the console?** On a PC: *Code > Download ZIP* on the database page, unzip, copy its `saves` and `mods` folders to `USB:\Olympus360\Database\`.
- **Share your own:** saves, cheats, mods and game patches can be uploaded by anyone with a GitHub account. For a save: *HDD Saves* > profile > **Y** (*All saves*) > the save > *Export for the database* (your console ID, profile ID, device ID and signature are removed; the zip goes to `USB:\Olympus360\Uploads\`). Then **[upload it here](https://github.com/VEXN0IR/Olympus360-Database/issues/new?template=upload.yml)** and fill in the form. A checker replies within minutes; once it's approved it's in Olympus for everyone. Step by step: [the database's README](https://github.com/VEXN0IR/Olympus360-Database#uploading).
- **Your own database:** put its address (the folder that holds `saves` and `mods`) on the first line of `Olympus360\database_url.txt`, then *Settings > Online Database > CUSTOM ADDRESS*.

## Questions and problems

**Which consoles?** Any Xbox 360 that runs homebrew: RGH / JTAG, Peer Pressure, or BadUpdate.

**"GitHub not reached" in the Online Database.** *Tools* > *Network test (for the Online Database)* shows which step fails. Anything that blocks `raw.githubusercontent.com` on your console or network stops the download. Use the database without the internet instead: see *Online Database* below.

**My game isn't under Mods & Patches.** Original Xbox games need to be a folder with `default.xbe` in it, on the hard drive or a USB stick (for example `Hdd1:\Games\Grand Theft Auto - Vice City xbox\`). Mod files for Xbox 360 games need the game installed as a folder too, not as Games on Demand. Press **X** (*Find games again*) in the games list after adding a game.

**Where do cheats come from?** The Online Database, or write your own `.savepatch` (format: [FORMAT.md](https://github.com/VEXN0IR/Olympus360-Database/blob/main/FORMAT.md#savepatch)) and put it in `Hdd1:\Olympus360\Patches\<TITLEID>.savepatch`. The format is Apollo's, but Apollo's own cheat lists are for PS3 / PS4 games, so they don't fit Xbox 360 saves.

**Where's a game's title ID?** On any of its saves: *Details* shows "Title ID: 5454081A".

**"The profile can't be read."** That profile is signed in. Sign it out (in Aurora), start Olympus again and retry.

**360 GTA VC+ Checkpoints won't install.** It changes a file in a subfolder (`data\main.scm`), which needs Olympus 1.1 or newer.

**Something went wrong.** Your backups are in `Hdd1:\Olympus360\Backups\` (*Restore a backup* on the save). Please report it on **[Issues](https://github.com/VEXN0IR/Olympus360/issues)** with the log file `Hdd1:\Olympus360\olympus360.log` attached.

## Safety

- Every change to a save or profile is checked, backed up, rehashed, signed by **your** console, checked again, written and read back. If anything fails, the original stays.
- Backups go to `Hdd1:\Olympus360\Backups\` and are never overwritten; *Restore a backup* puts one back.
- Game patches keep the untouched game file and rebuild from it every time; *Remove* gives back the original exactly. Mods back up every file they replace.
- A profile's encrypted Account file is never opened or copied.
- Achievements and avatar awards changed with Olympus are sent to Xbox Live the next time the profile signs in, and Microsoft has reset gamerscores and flagged accounts for edited achievements. Use an offline profile if that matters to you.
- Avatar awards unlock in the profile; the item itself (clothes or prop) is downloaded by the dashboard from Xbox Live, if Microsoft still serves it.

## Credits

- **Olympus 360 Save Tool — created by V£XNØIR.**
- Inspired by [Apollo Save Tool](https://github.com/bucanero/apollo-ps4) by bucanero; its `.savepatch` cheat format is used here.
- Built from scratch and with open-source tools only: clang / LLVM, Python, Pillow. XEX and console details from the open-source [Xenia](https://github.com/xenia-project/xenia) project; the PEC and avatar award formats as in the open-source [Velocity](https://github.com/hetelek/Velocity) tool, and the layout of a game's avatar award list from [ROM Properties](https://github.com/GerbilSoft/rom-properties). HTTPS is Olympus' own TLS 1.2, written from the RFCs; trusted roots from the Mozilla CA store. Font: TeX Gyre Pagella (GUST Font License).

Olympus 360 is free homebrew. It is not made, endorsed or supported by Microsoft. Xbox and Xbox 360 are trademarks of Microsoft.
