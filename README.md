# Ember Court

Ember Court's public Windows downloads, update feed, and release notes.
Development source is maintained privately.

## Download and play

[**Download Ember Court Launcher 1.0.0 for Windows x64**](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.12/EmberCourt-Launcher-1.0.0-win-x64.zip)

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
