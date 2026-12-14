# Olympus 360 Save Tool — changelog

Created by **V£XNØIR**. Newest first.

## 1.5.1 — 2026-12-13 — PaP Loader in one step, on every modded 360
- **PaP Loader from the Online Database.** *Online Database* > *Mods and Patches* > *Call of Duty: Black Ops II* > **PaP Loader** > Install. Or just install a BO2-SR mod: when PaP Loader is missing, Olympus offers it first, then carries on. Olympus sets it up the way your console loads plugins:
  - **Peer Pressure:** `PaPLoader.xex` and `415608c3.ini` go in `Hdd1:\PeerPressure\SideLoading` (a different `415608c3.ini` already there is backed up first).
  - **RGH / JTAG and BadUpdate with XeUnshackle (Dash Launch):** the plugin goes in `Hdd1:\PaPLoader`, and one line (`pluginN = Hdd:\PaPLoader\PaPLoader_DL.xex`) goes in each `launch.ini` found on the hard drive and USB drives, in the first free plugin slot. Each `launch.ini` is backed up to `Olympus360\Backups\launch.ini` first, and nothing else in it changes. Restart the console afterwards. (FreeMyXe can't load plugins.)
  - **Remove** takes it all out again and puts a backed-up `415608c3.ini` back. Your scripts, run logs and personal bests stay.
- **Only V£XNØIR's PaP Loader.** The database only takes a PaP Loader signed with his private key, and Olympus checks that signature and every file's SHA-256 again before installing anything. Nobody else can push a program through the database.
- **PaP Loader 1.4.0** works on Peer Pressure, RGH / JTAG and BadUpdate, and it stays off while any profile is signed in to Xbox Live: mods only work offline and in System Link.
- The mod screen of a PaP Loader mod says whether PaP Loader is installed, and how.

## 1.5.0 — 2026-12-13 — avatar awards, original Xbox saves, a content update
- **Avatar awards.** *Trophies* > the profile > the game > **Y** lists the game's avatar awards (the clothes and props a game gives your avatar): the ones already on the profile, plus the game's own list read from its files when it's installed on your drives. **A** unlocks or locks one, **X** all, **START** saves. Olympus writes the profile's avatar award file (`PEC`, made when the profile has none yet), signs it with this console, and keeps the award counts on the dashboard right; the whole profile is backed up first.
  The award then shows in the avatar editor. The item itself is downloaded by the dashboard from Xbox Live; whether Microsoft still serves it can't be tested from here.
  A game whose award list has a layout Olympus doesn't recognise is left alone (and logged).
- **Original Xbox saves** in the Online Database (new kind `xbox1save`): Olympus copies the save folder to `Hdd1:\Compatibility\Xbox1\UDATA\<titleid>\`, where the game finds it in its own load menu. A save already there is backed up to `Olympus360\Backups\Xbox1\` first, and the game's own title files are kept. They aren't re-signed (they're signed with the game's own key), so they only work with the same release of the game. The exception is Vice City and San Andreas: with **360 GTA VC+ 3.1** or **360 GTA SA+ 1.1** (setting *Saves from other releases*) those games load saves from other releases too, and saving once in the game signs the save for your copy. Olympus 1.2 and older skip these items.
- **New in the Online Database:** BO2 Solo-EE Offline 1.3 (Richtofen's lamp step back to vanilla), BO2-SR Speedrun 2.0 and the Element 115 test menu 1.9 for PaP Loader 1.3.2; the **Bully Master Mod** by tupakka1, ported from the PS2 with BullyPort360; **GTA IV money cheats** (checked on a real save with Olympus' own cheat engine, checksum fixed automatically); GTA V and Red Dead Redemption saves; **360 GTA VC+ 3.1** and **360 GTA SA+ 1.1** (load saves from other releases); a 100% *Bully* save and a *GTA IV* story-complete save by V£XNØIR.
- Database side: one-zip **batch uploads** for maintainers (`incoming/` folder + the *Add batch* Action: checks every item first, publishes ported mods' data on GitHub Releases and checks it, then adds everything at once).

## 1.2.0 — 2026-12-11 — ported mods
- **Ported mods** in the Online Database: PC/PS2 mods converted for a 360 game (e.g. the PS2 *Bully Master Mod* with BullyPort360). Their data lives on GitHub Releases, so they can be as big as a mod needs — Bully's 2 GB `Stream\World.img` included.
- **Before anything changes** Olympus shows the mod, what it was made for, the port tool, the original author and the porter, which saves work with it, the warnings, every file it changes, and the space it needs next to the free space on that drive. A file another mod already changed, a mod that conflicts with one you have, or a game file that isn't the untouched one the mod was made from are refused with the reason.
- **Downloads go straight to the drive** in 256 KB pieces with SHA-256 on the way — never whole in memory — and carry on where they stopped after a dropped connection. Only GitHub's own servers are allowed.
- **Small downloads:** big game archives come as VCDIFF deltas (RFC 3284, decoded on the console) against your own untouched file, so only what the mod changed is downloaded.
- **Safe install and Remove:** every new file is built next to the old one and checked before the game folder is touched; then each original is *moved* (not copied) into `<drive>\Olympus360\Ports\<TITLEID>\<mod>\backup\` and the new file takes its place, under a journal. **Remove** puts every original back and deletes what the mod added. If the console goes off in the middle, Olympus finishes the job (putting your originals back) the next time it starts.
- Older mod files and game patches won't overwrite a file a ported mod changed, and the other way round.
- Database side: a new upload kind **Ported mod (manifest.json)**, checked by the robot (it downloads the release and checks every file); `tools/olyport.py make` builds the deltas, a stored zip and the manifest from an untouched game folder and the ported files.
- **Presets:** a mod can carry 2-8 whole-file variants (e.g. a speedrun mod's "Standard" and "Timer only"). You pick one before installing, and switch any time after from the mod's menu without the internet; the switch runs under the same journal, so a power cut leaves one whole preset in.
- **PaP Loader mods:** mods with `"root": "paploader"` (Black Ops II GSC scripts) go into PaP Loader's folder (HDD first, then USB 1-3, the loader's own order) instead of the game's. Olympus says whether Peer Pressure sideloads PaP Loader into the game and whether the title update the mod needs (`"requires": {"title_update": 18}`) is installed.
- **Check installed files:** re-hashes every file a ported mod installed (SHA-256) against the install record.
- **Run logs:** for PaP Loader mods, view PaP Loader's run log (`PaPLoader\logs\sr_attempt_logs.txt`), copy it to `USB:\BO2-SR\logs\` to send with a run, or clear it. The BO2-SR board checks its signatures with their own tool: Olympus holds no signing key.
- First users: **BO2 Solo-EE Offline** and **BO2-SR Speedrun & Anti-Cheat** for Black Ops II Zombies (two separate entries that install alone or together).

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
