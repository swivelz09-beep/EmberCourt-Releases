# Ember Court

Ember Court's public Windows downloads, update feed, and release notes.
Development source is maintained privately.

## Download and play

[**Download Ember Court Launcher 1.0.0 for Windows x64**](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/EmberCourt-Launcher-1.0.0-win-x64.zip)

[Latest release and full update notes](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/latest) · [All releases](https://github.com/swivelz09-beep/EmberCourt-Releases/releases) · [Changelog](CHANGELOG.md)

1. Extract the complete launcher ZIP into its own folder and open
   `EmberCourtLauncher.exe`. Keep its runtime files and folders together.
2. If you already have the game, select **Browse** and choose `EmberCourt.exe`
   in its complete extracted game folder. The launcher remembers that location.
3. If the game is missing, **No Game files found** offers **Reinstall** and
   **Browse**. Reinstall asks which drive to use and creates a root-level folder,
   such as `D:\EmberCourt` or `C:\EmberCourt`.
4. Close the game before updating. Select **Check for updates**, then apply the
   offered release. **Verify & repair** restores missing or changed game files.

Installation, updates, and repair request Windows administrator permission
through the updater helper. The normal launcher and game run at your ordinary
privilege level. Game progress stays in `%APPDATA%\EmberCourt`.

Keep the launcher and game in separate folders. If you move the game, use
**Browse** once to save its new location. You do not need Node, Python, a GitHub
account, or the developer Publisher to use the player launcher.

## Beyond the Veil — 2.5.0-alpha.13

**Published December 8, 2026.** Beyond the Veil is available through the existing
launcher feed. Close the game, select **Check for updates**, and apply the
release. Existing players can keep Launcher 1.0.0.

[Read the release notes and actual before/after captures](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/tag/v2.5.0-alpha.13).

### Explore the court

- **Find landmarks by exploring.** The full map opened with **M** starts beneath
  pixel fog, with your starting area already revealed. Walking uncovers the map
  and its icons. Discovered places stay visible after leaving and after
  saving/resuming. The minimap's radius is halved, and shrine route guidance and
  the right-hand journey panel are removed.
- **Find 15 chests on each new floor.** Recognizable 3D chests have rounded,
  hinged lids and generated textures. Each opens for a random item.
- **See the new landmarks.** Veil, Tide and Cinder have distinct 3D sculptures;
  skull props have front/back relief textures and bone sides. Map icons depict
  their landmarks, and the map surround matches the reddish-purple interface.

### Three distinct shrine fights

| Shrine | Boss encounter | Guardians |
| --- | --- | --- |
| **Veil — Darkness** | A towering reaper with a sweeping scythe splits into **two**, then **four** smaller descendants. It attacks and takes damage only while fully visible between its fading and hidden phases. | Floating skulls, skeletons and ghosts |
| **Tide — Water, Poison or Darkness** | Blue, green and pink leviathans move **80% faster** than a normal pursuer. **Ten health layers** shrink the body piece by piece. A slowly following orbit centre and warning rings lead into inward passes committed to the position marked at windup. | Pirates, mermen and sharkfolk |
| **Cinder — Fire** | A huge fire-breathing dragon has **half the original reaper's HP** and **five times its damage** at equivalent scaling. It takes off, flies to reposition and lands; attacks and incoming damage work only while grounded. | Smaller red, green and blue dragons |

Bosses use a dedicated display with a large ornate health bar, name and animated
elemental background. Serpent pieces overlap by approximately half their visible
diameter and stay joined as the camera tilts.
Every new boss and guardian family has **six authored directions at 12 FPS** for
idle, movement, attacks, hurt and death. Dragons also have separate takeoff,
flight and landing animations. Reaper descendants reuse the same artwork at
their smaller sizes.

### Combat and interface fixes

- Upgrade cards show the contribution already earned from upgrades, such as
  **(Current: +35%)**, starting at zero. Fixed health, stamina and Skill Point
  bonuses retain their actual units. New choices wait **1.5 seconds** before
  accepting input.
- Dash speed grows with movement speed while keeping the same travel distance
  and wind animation.
- Forgotten Vaults open during attacks, spell casts and dashes.
- Airborne effects draw over enemy sprites at up to **80% opacity**.
- Hits on different serpent pieces share one health/status pool. Attached skills
  no longer treat an evading, living boss as dead.
- Serpent spacing follows terrain height changes, keeping its overlapping body
  pieces together on uneven ground.

**Start a fresh run for the new 15-chest, three-shrine layout.** Existing runs
keep their original landmark positions, chest counts and layout version.
Progress stays in `%APPDATA%\EmberCourt`.

### Verification and update size

| Check | Completed result |
| --- | --- |
| Game simulation | **122/122 tests passed** |
| Launcher/toolkit tests | **63/63 tests passed** |
| Native Windows game scenes | **29 checks**, **23 actual captures**, zero script or resource errors |
| Published Windows update | **7/7 checks passed**, zero errors; full file hashes and zero-download recheck verified |
| Generated artwork | **63 PNGs**, **95 clips/atlases**, **546 directional sequences**, **2,532 frame/prop crops** checked |
| Signed installed inventory | **2,924 files**, **1,136,820,168 bytes** |
| Changed files | **103 total: 78 added, 25 modified** |
| New compressed game packs | **8 packs**, **119,504,457 bytes** |
| Retained public packs | **51 immutable packs** reused by reference |

All packaged file, pack and record hashes were checked, and the uploaded assets
match the prepared release. The Windows public-update test downloaded exactly
these eight new packs from an intact alpha.12 installation. A fresh installation
or repair can need additional existing packs. Pack totals exclude the signed
manifest and HTTP overhead.

Windows launcher checks passed **10 checks** with **4 captures** and zero console
errors. The final game CI run also passed the existing Stats/death UI regression
checks: **15 checks**, **5 captures** and zero errors.

The new scene check loaded the actual prior and current games on Windows /
Electron 45.6.1 and captured them at **1024 × 720**. It covered map discovery and
saved fog, upgrade values and delay, shrine geometry and summons, the Reaper's
phases and splits, the serpent's health layers and continuous overlapping chain
across terrain, and the Dragon's breath, takeoff, flight and landing.

These are labelled, scripted sample scenes using isolated saves and software
WebGL rendering. Frozen captures were scheduled at 1 FPS; the game's authored
animations still use 12 FPS. The checks are not a complete player run or a
hardware GPU benchmark, and no frame-rate or loading-time improvement is claimed.

### Verified public update

**All seven live-release checks passed on Windows.** The production updater
installed alpha.12 from its **51 public packs**, then applied alpha.13 using
exactly **8 new packs / 119,504,457 bytes** for **103 changed files**. It selected
no baseline pack for the update. All **2,924 installed files** matched their
signed sizes and SHA-256 hashes. A fresh latest-feed check and apply then
changed **zero files** and downloaded **zero packs or bytes**.
[Read the live verification report](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/live-release-verification.json).

The tested updater and feed configuration are byte-identical to those in the
existing **Launcher 1.0.0** package. This check used a disposable Windows folder
without UAC and removed it afterward. Native file selection, UAC consent and a
complete manual player run remain outside that check; the separate scene job
covers the rendered scenarios described above.

Read the [full changelog](CHANGELOG.md) for boss health/split rules,
save compatibility and the verification scope. Earlier published updates follow.

## Forging Your Build — 2.5.0-alpha.12

[Read the full update notes and actual before/after screenshots](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/tag/v2.5.0-alpha.12).

- **Build your base stats.** The Almanac's Stats page uses the same Skill Points
  as skill webs. Queue increases with the green arrows, review the cost, then
  Apply. The balance and Apply controls stay visible as the stat list scrolls.
- **Read your damage growth.** Lethal hit numbers now show the full resolved
  damage rather than stopping at the target's remaining HP. The damage audit
  also fixes inconsistent periodic vulnerability, reaction armor and high-damage
  save/resume behavior.
- **Review the finished character.** Death first opens a read-only build screen
  with stats, skills and inventory. Continue opens the usual run results.
- **Keep control through menus.** Upgrade choices require a fresh input after a
  200 ms delay, and held movement resumes correctly when menus close.
- **Retire Lasting Feathers.** Its bonuses and mutations are removed while
  ordinary relics, run history and other saved progress remain intact.

The update has **62 passing deterministic game tests** and **15 passing native
Windows game UI checks**, with **5 actual comparison captures** and no reported
UI errors. An intact alpha.11 installation needs one approximately **149 KiB**
new game pack plus an approximately **1 MB** signed manifest. Missing or modified
files may require additional repair downloads.

**The published update has also passed a complete Windows download test.** The
production updater installed alpha.11 from its 50 public packs, updated to
alpha.12 using exactly one **152,834-byte pack** for **21 changed files**, and
verified all **2,846 installed files** against their signed hashes. A fresh
check then needed no file changes or pack downloads. All **7 live-release
checks** passed. [Read the verification report](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.12/live-release-verification.json).

## How updates reach the launcher

The launcher already uses this repository's signed public update feed. It checks
the release signature and file hashes, downloads the required packs, and applies
the game update. Unchanged files retain their existing pack references. This
allows small updates while still supporting a complete new installation.

Existing release packs stay available because later versions can reference
them. Managed game files mirror the published build; obsolete managed art,
code and locale files are removed. Saves remain in the separate game-save
folder.

The first launcher release packages the supplied **2.5.0-alpha.11** game
unchanged. Its complete public download and reconstruction have been verified
on Windows. The detailed [changelog](CHANGELOG.md) records what changed in each
version, along with the relevant verification and actual screenshots.

## About this repository

This repository contains player distribution files and release documentation.
The game and launcher development source, developer Publisher, private toolkits
and release-signing material are kept private. Ordinary game updates are
installed through the launcher; a new launcher version is a separate download.
