# Ember Court changelog

Versioned player release notes, with actual before-and-after captures for major visual changes and additions. Development source is private.

# Ember Court 2.5.0-alpha.12 — Forging Your Build

This update adds direct control over your character's base stats, makes damage growth easier to read, and gives a defeated character a final build screen before the run results. It also fixes input carried across menus and retires Cinderbeak's Lasting Feathers feature.

## Features

- **The live Your Character page becomes Stats in Cinderbeak's Almanac.** Spend the same Skill Points used by skill webs on Haste, Endurance, Skill Damage, Force Damage, Fire, Water, Storm, Life, Darkness, Holy, and Vitality. The panel uses the existing school colors and a two-column arrangement.
- **Queue, review and apply stat increases.** Green arrows queue one point at a time. The panel shows the existing base value, queued increase, total queued cost and remaining Skill Points. **Apply** commits the whole valid allocation; **Reset queue**, **Cancel**, or closing the draft discards only uncommitted changes. Already applied points remain part of the run's saved build. The Skill Point balance and **Apply** controls stay visible while the stat list scrolls, including at smaller window sizes.
- **A final character screen after death.** Review effective Force and Skill Damage, maximum health/stamina, base stat values, learned skills, equipped slots, relic counts, Golden Eggs and unspent points. **Continue to results** then opens the run statistics and the existing new-run/title options.
- **Public downloads with private development.** Public releases use [EmberCourt-Releases](https://github.com/swivelz09-beep/EmberCourt-Releases). Editable development source is kept in the private **EmberCourt** repository. The player launcher uses the dedicated public manifest feed; developer tools, signing keys and source archives remain private.

## Gameplay changes

- **One point raises the actual saved base value by one.** A displayed base of 59 becomes 60. Existing bonuses are calculated afterward. Force, Skill Damage, movement and the six school ratings use 100 as normal strength; Endurance and Vitality are actual base maximum stamina and health. Existing alpha.11 saves start the new base ledger at 100 while keeping their earned bonuses and unspent Skill Points.
- **Stats and skill webs share one balance.** Spending points in a skill web reduces what can be applied to stats. If the balance changes while a stat draft is open, Apply checks the current balance and either commits every queued point or leaves the build unchanged. Finished runs cannot spend more points.
- **Matching school ratings now scale typed player damage.** Their effect is included in direct spells, projectiles, areas, damage over time, spell summons, reactions and Brimstone Bombs. Each applicable school factor is applied once. Light and Heavy remain physical Force strikes.
- **Lasting Feathers is removed.** It no longer appears as a progression feature, grants bonuses or triggers its old mutations. Old earned feather IDs are kept only as inert history data. Run history, totals, ordinary relics, active-run map identity and unrelated progress are preserved.
- **The Magic Rules tab is removed from the Almanac.** Elemental matchups, reactions, statuses and the underlying combat rules remain active; removing the reference tab does not remove their mechanics.

## Fixes

### Damage growth and consistent bonuses

- **Lethal damage numbers show the complete resolved hit.** Previously, the displayed number was limited to the enemy's remaining HP. A 731-damage hit against a 60-HP target could therefore appear as 60. It now displays 731 while removing only 60 HP. Damage transfers and rewards still use actual HP removed, so overkill does not create extra transferable damage.
- **Repeated percentages stay additive within their category.** Forty separate +40% Skill Damage upgrades produce +1,600 percentage points: a 17× multiplier on base skill damage before other modifiers. The actual 25-damage Fireball orb resolves to 425 under that bonus alone. Forty Ember Lens relics, each granting +10%, instead produce +400 points and a 5× multiplier. Inventory totals are combined bonuses, not a new per-copy amount.
- **Force and Skill Damage have explicit scopes.** Force affects Light and Heavy strikes; Skill Damage affects damaging spells, including their periodic effects and summons. Relic descriptions now state that scope and explain that copies add together.
- **Exposed and Marked affect scheduled damage over time consistently.** Burn and poison now use the same vulnerability rules as direct spell hits and field damage. The strongest Exposed/Marked bonus applies; they do not compound with each other, and they do not increase Light or Heavy strikes.
- **Existing broken armor affects reaction bursts too.** Thermal Shock and Absolution receive the existing Armor Break multiplier consistently with their triggering hit. Armor newly broken by a reaction applies to subsequent hits.
- **Reaction splashes use each recipient's own defenses.** They do not inherit the first target's vulnerability or receive the player's school/Mushroom multiplier twice. Soul Tether, Sun Prism and Mirror Pool retain their distinct transfer, conversion and reflection rules.
- **Damage rounds after the complete calculation.** Small fractional amounts are no longer rounded away before later offensive or defensive modifiers.
- **High damage survives save/resume.** Finite status DPS and released spell power no longer drop to the old arbitrary 10,000-DPS or 100,000-power restore limits. Authored skill capacities and safe numeric validation remain.
- **Root Snare children keep their parent cast's Skill Damage snapshot.** A later stat purchase cannot accidentally give a child a different global damage multiplier from the already released root sequence.
- **Brimstone Bomb estimates include the current Fire rating.** The preview still reflects center-to-edge falloff; target defenses, criticals and the player's state at impact can change the final damage.

### Menus and run flow

- **Upgrade choices have a full 200 ms activation delay.** A melee click that began before the popup, a press made during that delay, or a held Enter/Space input cannot accidentally choose an upgrade. Each successive queued upgrade gets its own delay and requires a valid new input.
- **Held movement resumes when a menu closes.** Opening a menu suspends movement while remembering which movement keys remain physically held. Releasing a key while paused, typing into a field or losing focus does not leave movement stuck. One-shot actions are not replayed on return to the game.
- **Menu transitions release pointer capture.** Canvas, parent and touch capture no longer keep an old pointer interaction active across a modal transition.
- **Duplicate death events cannot skip the final character screen or reopen it after continuing.** The death flow proceeds from final build to results once. Victory and abandoned runs keep their direct results flow.

## Art and UI

- The Almanac's live **Your Character** tab is now **Stats**, with base-stat allocation instead of the previous readout. Its **Magic Rules** tab is removed.
- The new Stats panel uses the game's existing visual language, school colors, green increment arrows and clear queued/current values.
- The final build screen presents the defeated character's stats and inventory before the run summary, with explicit **Continue to results** navigation.
- Skill details explain that listed component damage is the specialized base damage before global Skill Damage, school ratings and enemy defenses.
- Exposed/Marked glossary and skill descriptions now name their damage scope and strongest-bonus stacking rule.

### Your Character becomes Stats

These are actual native Windows captures of the original and updated game UI. Each image labels its deterministic sample run so the before/after views can be compared using the same build data.

**Before — the alpha.11 Your Character page:**

![Original alpha.11 Your Character page, using the labelled comparison run](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.12/character-before-alpha11.png)

**After — queueing one Force and one Fire increase:** the green arrows raise the draft by two points; the shared balance is spent only when Apply is selected. The balance and Apply controls stay visible below the scrolling stat list.

![Alpha.12 Stats page with two queued points and visible Apply controls](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.12/stats-after-alpha12.png)

**After Apply — the committed sample build:** Force and Fire are now 101, the queue is clear, and 10 Skill Points remain.

![Alpha.12 Stats page after applying Force and Fire increases to 101, with 10 Skill Points left](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.12/stats-after-apply-alpha12.png)

### Review your character before the run results

**Before — alpha.11 went straight to results on death:**

![Original alpha.11 death flow opens the results screen immediately](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.12/death-before-alpha11.png)

**After — alpha.12 first shows the final character build:** review the stats, skills and inventory, then select **Continue to results**. The header and Continue control remain visible while the character columns scroll. This is a new screen; the before image shows the previous death flow, rather than an older version of the new summary.

![Alpha.12 final character build with Continue to results](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.12/death-after-alpha12.png)

## Performance

- An intact alpha.11 installation needs **one new compressed pack of 152,834 bytes**, about **149 KiB**, for this update's **21 changed files**: 15 modified and 6 new. The launcher also reads the signed manifest, approximately **1 MB**. Missing or modified existing files can require additional repair downloads.
- The other files retain their existing pack references. A fresh installation can still retrieve the full game, including the unchanged assets from the original release.
- This release does not make a measured frame-rate or loading-time improvement claim; its performance figure describes the incremental download.

## Known issues

- The exact reported 43→60 experience cannot be reconstructed without that particular save, attack, target and item list. The HP-capped display defect was reproduced and fixed, and the repeated-bonus paths were tested separately.

## Verification

- **Live public Windows installation and update passed.** The production updater installed alpha.11 from the public feed, then upgraded it to alpha.12 using exactly **one 152,834-byte pack** for **21 changed files**, without downloading any original full-game pack again. Every one of the **2,846 installed files** matched its signed size and SHA-256 hash. A fresh latest-feed check and apply then changed **zero files** and downloaded **zero bytes**. The [machine-readable verification report](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.12/live-release-verification.json) records the completed Windows run and its scope.
- **62 deterministic game tests passed:** **36 damage**, **15 input/run-flow** and **11 stat-allocation** cases. They import the actual game modules, including real upgrade purchases, released casts, projectile collisions, scheduled statuses, summons, transfers and save/resume paths.
- Damage cases cover forty +40% purchases, real relic quantities, additive upgrades/relics/eggs, Force versus Skill Damage, all six school projectile paths, base-before-percentage calculation, criticals, Mushroom, damage over time, all three elemental reactions, bombs, reflection/conversion and actual HP removed versus overkill.
- Stat cases cover alpha.11 migration, exact current-value increments such as 59→60, draft/Reset queue/Apply behavior, shared currency, stale drafts and atomic rejection of invalid or unaffordable allocations.
- Flow cases cover the upgrade delay, inherited clicks/keys, held movement, pointer capture release, ordered death/results screens, old-save retirement of Lasting Feathers and accurate final build snapshots.
- **15 native Windows game UI checks passed** on **Electron 45.6.1**, with **5 actual captures** and **zero reported errors**. They cover the Stats layout, pinned balance/Apply controls, exact labels, queued spending, atomic Apply, discarded drafts, scrolling at **1024 × 720** and **900 × 640**, and the final character-to-results sequence.
- The Windows capture run first reconstructed the complete signed alpha.11 game from the real public release feed, verifying the downloaded packs and files.
- An end-to-end local updater test installed the original **2,840-file** baseline and then applied an alpha.12 candidate's **21-file** update. All **2,846 resulting files** matched their expected hashes, no unexpected managed files remained, and the next update required **zero download bytes**.
- The final candidate was independently checked against all **2,846** development-build file hashes. Its **21** packed files, compressed pack checksum, signature, and all **50** inherited pack references were verified.
- The original supplied alpha.11 game remains intact as the baseline. Changes were made in a separate alpha.12 development copy.

## Updating

Close the game and select **Check for updates** in the player launcher, then apply the offered update. New players can download **EmberCourt-Launcher-1.0.0-win-x64.zip**, extract it completely, and open **EmberCourtLauncher.exe**. Use **Browse** to select an existing **EmberCourt.exe**, or **Reinstall** to choose a drive and install the game.

Existing game saves remain in **%APPDATA%\EmberCourt**. Public downloads are available from [EmberCourt-Releases](https://github.com/swivelz09-beep/EmberCourt-Releases/releases). Development source and the Publisher remain private.


---

# Ember Court 2.5.0-alpha.11 — The Ember Court Launcher

This release introduces Ember Court Launcher 1.0.0 and the developer publishing workflow. It packages the existing `2.5.0-alpha.11` game for installation and incremental updates. **The supplied game's content and gameplay are unchanged.**

## Features

- **A separate Windows player launcher.** Open the launcher, select the existing game once, and return to the same installation without searching for its EXE each time. The selected path is saved across launcher sessions.
- **Install or locate the game.** When the remembered game cannot be found, the launcher displays **No Game files found** with **Reinstall** and **Browse**. Browse uses the native Windows file picker to select `EmberCourt.exe`.
- **Choose an installation drive.** A fresh installation goes into the drive's root-level EmberCourt folder, such as `D:\EmberCourt` or `C:\EmberCourt`. The successful installation becomes the remembered location.
- **Check for updates and repair.** The launcher reads the signed release feed, compares the installed file hashes, and offers the required update. Verify & repair checks the installation against the published build and restores missing or changed managed files.
- **Developer publishing.** The private Publisher application prepares signed releases and sends complete updates to the public **EmberCourt-Releases** repository. Development source is kept in the private **EmberCourt** repository. Every update has a version, a descriptive name, and detailed release notes. Players use **Check for updates** to receive a published build.
- **Verified, recoverable file replacement.** Downloads are checked against signed hashes before installation. Updates use staged files, a transaction journal, and backups during replacement. The normal launcher and game run at the user's ordinary privilege level; a separate helper requests administrator permission for installation, updates, and repair.

## Gameplay changes

There are no gameplay, balance, progression, map-generation, or combat changes in this release. This launcher work does not claim to resolve the previously discussed map issue. The game remains the supplied alpha.11 build.

## Art and UI

- The launcher uses Ember Court's existing artwork, pixel fonts, decorative frames, buttons, and themed close controls.
- The player view presents the remembered game, update availability, release notes, installation progress, and settings.
- The developer **Forge** view provides the build folder, release output, version, descriptive title, changelog, and publishing actions.
- The first launcher is a major new screen. There is no earlier launcher to photograph for a before-and-after comparison. Screenshots attached to this release are actual captures of the new launcher; no before image is fabricated. Routine future animation updates do not require screenshots.

## Performance

- Updates operate at the file/pack level. Unchanged files stay installed, and new downloads are limited to the packs containing required changed files. This is not a byte-level binary patch inside a changed executable.
- The complete baseline contains **2,840 managed files** with **1,016,803,174 uncompressed bytes**, distributed in **50 compressed packs** totaling **785,901,271 bytes** for a clean installation.
- In the completed local-server test, an immediate second update changed **zero files** and downloaded **zero bytes**.
- Obsolete managed files are removed when synchronizing the installation, including stale files under `resources` and `locales`, so replaced artwork does not accumulate. The external game-save directory is preserved.

## Known issues

- Interactive UAC approval/cancellation, native file-picker selection, launching the complete game, game GPU performance and live production downloads or publishing were not covered by the completed Windows smoke run.
- These portable launcher packages have no purchased Windows code-signing certificate.
- The launcher manages one Windows x64 installation on the alpha channel. Launcher self-updates are delivered separately from ordinary game updates.
- A partial pack transfer restarts that pack. Already completed verified packs can be reused, but HTTP range resume for incomplete downloads is not included.
- Previous release assets remain necessary when a newer manifest references unchanged packs stored in those releases.

## Verification

- **Native Windows launcher checks passed.** CI run **48131114447** used **Electron 45.6.1** and passed **10 checks**, with **4 actual captures** and no console errors. It verified packaged startup, the sandboxed bridge, remembered location handling, drive enumeration, settings persistence, layout, and rejection of publishing from the player application.
- Three Windows captures are explicitly labelled read-only design previews; one captures the real packaged main process and preload in an isolated missing-installation profile. They are current screens, not evidence of a published update or a complete game installation. No earlier launcher existed for a before comparison.
- The baseline manifest's Ed25519 signature was verified by the actual player updater. Comparing it with the supplied game found **zero changed files**.
- A clean installation through a temporary local HTTP server downloaded the 50 packs and reconstructed all **2,840 files**. A subsequent full file-hash comparison found **zero mismatches**.
- A second update of that complete installation required **zero downloads** and **zero replacements**.
- Automated tests cover publisher/player manifest compatibility, changed-file reuse, deleted-file handling, corrupt packs and signatures, unsafe paths, reserved Windows names, excluded saves/private files, and the required descriptive release title.
- Simulated GitHub API tests confirm that packs and the signed manifest are uploaded to a draft before publication, and that upload failure does not advance the public feed. These tests are distinct from a live-host check.
- Package verification checks the exact original runtime bytes, ZIP integrity, configured public key, baseline inclusion, selected runtime locales, and exclusion of private keys and publisher implementation from the player ZIP.
- GitHub's uploaded SHA-256 digests match all **50 game packs** and the player launcher ZIP.

## Installation

Download **EmberCourt-Launcher-1.0.0-win-x64.zip**, extract it completely, and open `EmberCourtLauncher.exe`. Use **Browse** for the existing full game, or use **Reinstall** to choose a drive and download the published build. Game progress remains in `%APPDATA%\EmberCourt`.

Public downloads are hosted in [EmberCourt-Releases](https://github.com/swivelz09-beep/EmberCourt-Releases). The configured manifest address is `https://github.com/swivelz09-beep/EmberCourt-Releases/releases/latest/download/manifest.json`.

Development source is private in the **EmberCourt** repository. The private Publisher, PRIVATE Developer Toolkit and any source ZIP are development materials and are not public release assets.

## Screenshots — the first launcher

These are actual Windows Electron captures. The first launcher is a new addition, so there is no earlier launcher screen for a before comparison. The player and Developer Forge views use visibly labelled, read-only sample states; the missing-files image is the real packaged player application using an isolated test profile.

### Player launcher

![Ember Court player launcher — labelled current design preview](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.11/launcher-player-current.png)

### No Game files found

![Actual Windows player launcher with Reinstall and Browse](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.11/native-launcher-smoke-current.png)

### Developer Forge

![Ember Court developer Forge — labelled current design preview](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.11/launcher-developer-current.png)
