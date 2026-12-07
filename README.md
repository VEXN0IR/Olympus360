<p align="center"><img src="art/banner_420x96.png" alt="Olympus 360 Save Tool" width="630"></p>

# Olympus 360 Save Tool

**The save manager for your Xbox 360** — created by **V£XNØIR**.

Inspired by Apollo Save Tool on the PS4/PS3: back up, copy, resign and fix your saves, edit achievements, apply cheats, and get saves, cheats, mods and game patches straight from the [Online Database](https://github.com/VEXN0IR/Olympus360-Database) on GitHub.
For Xbox 360 consoles running **RGH / JTAG** or **Peer Pressure**. Built only with open-source tools — no Xbox 360 SDK.

**[⬇ Download the latest version (Releases)](https://github.com/VEXN0IR/Olympus360/releases/latest)** · [Changelog](CHANGELOG.md) · [Online Database](https://github.com/VEXN0IR/Olympus360-Database)

<p align="center"><img src="art/boxart_900x600.png" alt="Olympus 360 cover" width="720"></p>

## What it does

| | |
|---|---|
| **HDD Saves** | Pick a profile, then **A** Mods & Patches, **X** Cheats or **Y** All saves. Every save: apply cheats, copy to another profile, export to USB, back up, restore, extract and import files, verify hashes & signature, rehash & resign, details, export for the database. |
| **USB Saves** | Copy saves from a USB stick into an HDD profile, signed for this console — plus cheats, extract/import, verify, resign, back up and export. |
| **Trophies** | Achievement editor: lock and unlock achievements, with the achievement pictures taken from the game's own files. |
| **Online Database** | Saves, cheats (`.savepatch`), mod files and game patches shared by other players, downloaded over HTTPS straight from GitHub. Works from a USB copy without the internet. |
| **Game patches** | Patches with settings that change a game and come out again cleanly — e.g. **360 GTA SA+** and **Weazel Audio Injector 360** for the original Xbox *GTA San Andreas*, **360 GTA VC+** and **360 GTA VC+ Checkpoints** for *GTA Vice City*. Since 1.1 a patch can also change a file in a game's subfolder (like `data\main.scm`). |
| **Tools** | Console info & self-test, back up / export / resign all saves of a profile, network test, check for updates. |

<p align="center">
<img src="art/screenshot_1.png" width="420"> <img src="art/screenshot_2.png" width="420"><br>
<img src="art/screenshot_3.png" width="420"> <img src="art/screenshot_5.png" width="420">
</p>

## Install

1. Download `Olympus360_v1.1.0.zip` from **[Releases](https://github.com/VEXN0IR/Olympus360/releases/latest)** and unzip it.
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

## Online Database

Olympus reads the [Olympus 360 Online Database](https://github.com/VEXN0IR/Olympus360-Database) directly. Every download is checked against the database's list (size and SHA-1) before it's used.

- **No internet on the console?** On a PC: *Code > Download ZIP* on the database page, unzip, copy its `saves` and `mods` folders to `USB:\Olympus360\Database\`.
- **Share your own:** on a save, choose *Export for the database* (your console ID, profile ID, device ID and signature are removed), then upload the zip on the database page: *Issues > New issue > Upload*.
- **Your own database:** put its address (the folder that holds `saves` and `mods`) on the first line of `Olympus360\database_url.txt`, then *Settings > Online Database > CUSTOM ADDRESS*.

## Safety

- Every change to a save or profile is checked, backed up, rehashed, signed by **your** console, checked again, written and read back. If anything fails, the original stays.
- Backups go to `Hdd1:\Olympus360\Backups\` and are never overwritten; *Restore a backup* puts one back.
- Game patches keep the untouched game file and rebuild from it every time; *Remove* gives back the original exactly. Mods back up every file they replace.
- A profile's encrypted Account file is never opened or copied.
- Achievements changed with Olympus are sent to Xbox Live the next time the profile signs in, and Microsoft has reset gamerscores and flagged accounts for edited achievements. Use an offline profile if that matters to you.

## Credits

- **Olympus 360 Save Tool — created by V£XNØIR.**
- Inspired by [Apollo Save Tool](https://github.com/bucanero/apollo-ps4) by bucanero; its `.savepatch` cheat format is used here.
- Built from scratch and with open-source tools only: clang / LLVM, Python, Pillow. XEX and console details from the open-source [Xenia](https://github.com/xenia-project/xenia) project. HTTPS is Olympus' own TLS 1.2, written from the RFCs; trusted roots from the Mozilla CA store. Font: TeX Gyre Pagella (GUST Font License).

Olympus 360 is free homebrew. It is not made, endorsed or supported by Microsoft. Xbox and Xbox 360 are trademarks of Microsoft.
