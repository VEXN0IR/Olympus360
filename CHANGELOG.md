# Olympus 360 Save Tool — changelog

Created by **V£XNØIR**. Newest first.

## 1.1.0 — 2026-12-06 — game patches for files in subfolders
- A game patch can now change a file below the game's folder, such as `data\main.scm`, as well as `default.xbe`. The untouched copy (`.olympus_original`) and the list of installed patches sit next to that file. Nothing above the game's folder or on another drive can be named.
- First user: **360 GTA VC+ Checkpoints**, Definitive Edition-style mission checkpoints for Vice City.
- Olympus 1.0 shows such patches but refuses to install them, so update to 1.1 for them.

## 1.0.0 — 2026-12-04 — first official release
- **Name and icon of its own.** Olympus 360 now carries its own title data (title ID `FFFF0360`), so Aurora and the dashboard list it as "Olympus 360" with the gold medallion icon, the way XeXMenu shows up.
- **Aurora art.** Cover (box art with front, spine and back), icon, banner, background and six screenshots, as ready-made Aurora `.asset` files and as PNGs for Aurora Asset Editor.
- **Update check.** When the Online Database reaches GitHub, Olympus checks once per run whether a newer version is out and says so. Also in **Tools > Check for a newer Olympus 360**. **Settings > Check for updates** turns it off.
- **Database address setting.** **Settings > Online Database**: GITHUB (VEXN0IR) or CUSTOM ADDRESS, read from `Olympus360\database_url.txt` on the HDD or a USB stick — for your own fork or a mirror.
- About lists the HTTPS credits. Clean README and this changelog.

## 0.12.0 — the Online Database downloads straight from GitHub
- Olympus' own HTTPS, written from scratch: TLS 1.2 with ECDHE (X25519, P-256, P-384) and AES-GCM. GitHub's certificate is checked up to a trusted root (17 roots from the Mozilla store) and for the right host name.
- Every download is still checked against the database's list (size and SHA-1). No internet: falls back to the copy on `USB:\Olympus360\Database\`.
- Progress bar for big downloads. Network test step 5: a real HTTPS download from GitHub.

## 0.11.0 — game patches
- The San Andreas tools moved out of Olympus into two downloadable **game patches**: **360 GTA SA+** (was GroveFix360: Atmosphere, Full screen, Traffic density, Pedestrian density, Draw distance) and **Weazel Audio Injector 360** (was the radio patch, with "Copy your music from USB").
- New game patch engine (`patch.txt`): keeps the untouched game file, rebuilds the game file from it with every installed patch, so patches go on and come off in any order. Older installs are found and moved over.
- The Mods & Patches games list has every original Xbox game found on your drives.

## 0.10.0 — HDD Saves by game, cheats, mods, Online Database (first part)
- HDD Saves > profile: **A** Mods & Patches, **X** Cheats, **Y** All saves.
- Online Database: Game saves and Mods and Patches (from a copy on USB at the time).
- Export for the database (console ID, profile ID, device ID and signature removed), uploads through GitHub.
- Tools > Network test. Apollo-style list header with the position at the top right.

## 0.9.x — San Andreas
- 0.9.0 San Andreas radio (own music), 0.9.1 GroveFix360 built in, 0.9.2 music from WAI360, 0.9.3 PS2 look, PS2 radio icons, draw distance, 0.9.4 fixed the crash on the 360 (own code section), 0.9.5 Fill the screen, 0.9.6 no more double image, 0.9.7 HUD in the corners + round radar, 0.9.8 / 0.9.9 cutscene strip and flickering fixed.

## 0.8.x — achievements for every game
- Guide button no longer scrambles the screen. Games found on every drive (folders, Games on Demand, Arcade). Unlocking adds the achievement pictures from the game's own files. Real game names in the list.

## 0.7.x — achievement editor and the new main menu
- Trophies: lock and unlock achievements with a full backup first. The pedestal main menu.

## 0.6.x — gamertags
- Profiles show their gamertags.

## 0.5.x — first console builds
- Native XEX built with open-source tools only. HDD and USB saves: copy between profiles, export, back up and restore, extract and import files, verify, rehash and resign, details, Apollo-style `.savepatch` cheats with checksum fixes.
