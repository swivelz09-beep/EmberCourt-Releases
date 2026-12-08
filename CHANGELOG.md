# Ember Court changelog

Versioned player release notes, with actual before-and-after captures for major visual changes and additions. Development source is private.

# Ember Court 2.5.0-alpha.13 — Beyond the Veil

**Published December 8, 2026.** [Beyond the Veil is available through the existing launcher feed](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/tag/v2.5.0-alpha.13). Simulation, generated-art integrity, package integrity, Windows launcher checks, native game scenes and existing game UI regression checks have passed, and the actual scene captures have been reviewed. The Windows installation and update check against the published feed also passed all seven checks.

This update makes the court something to discover: the full map starts under pixel fog, landmarks appear as you find them, and chests have a recognizable rounded silhouette. Veil, Tide and Cinder shrines receive new sculptures, themed guardians and distinct boss encounters, alongside changes to upgrades, dashing and combat interactions.

## Features

### Explore the map through fog

- **The map opened with M starts unexplored.** An opaque black base and three stepped grey cloud layers cover terrain the character has not visited. The immediate area around the starting position is revealed before play begins.
- **Walking reveals a persistent trail.** The discovery radius is **9.5 metres**, half the former minimap world radius. The bottom-right minimap uses the same smaller radius. Fast movement and dashes reveal the travelled ground; a long teleport does not draw a discovery corridor across the floor.
- **Landmarks appear after discovery.** Shrine, chest, merchant, portal, skull and other landmark icons stay hidden until their location has been explored. Discovered locations remain visible when the player walks away. Exploration survives save/resume and starts fresh on the next floor.
- **The map's route guidance and right-hand journey panel are removed.** There is no tracked line or off-map destination arrow pointing to a shrine. District labels also wait for their location to be discovered.
- **The map surround matches the existing interface.** The outer frame and surrounding panels use the generated UI's dark reddish-purple colour. The terrain image inside the map keeps its existing appearance beneath the new fog. This feature does not add fog to the world the character is standing in.

### Fifteen visible treasure chests

- **Each newly generated floor has 15 reachable chests.** Their deterministic placement keeps the run's map stable across saves.
- **Chests now have a real box body and a rounded half-cylinder lid.** The lid uses generated downward-view chest art, with wood and metal surfaces around the body and ends. Opening a chest moves the lid on its hinge.
- **Opening a chest always produces one random item from the existing run item pool.** Reopening or reloading cannot pay the same chest reward twice.

### Shrine guardians and bosses

- **Veil is Darkness.** Its 3D shrine depicts a hooded skull and scythe. It summons the Veil Reaper alongside miniboss-sized floating skulls, skeletons and ghosts.
- **Tide summons sea creatures.** Its 3D shrine uses a coiled serpent silhouette. The encounter includes a leviathan and miniboss-sized pirates, mermen and sharkfolk.
- **Cinder summons dragons.** Its 3D shrine has horns, wings and a dragon's mouth. Cindermaw arrives with smaller red, green and blue dragons at miniboss scale.
- **Boss identity is visible above the fight.** Large shrine bosses have a dedicated ornate health display and a name above it in the game's font. Animated darkness, water or fire backdrops match the encounter. The display is available before the first hit.

## Gameplay changes

### Veil Reaper

- The original reaper is approximately **five times the player's height** and swings its scythe through a wide area. Its design favours a long fight with substantial health and restrained damage.
- Killing the original creates **two smaller reapers**. Each has **75% of the original's maximum HP** and **50% of its attack damage**.
- Each of those splits once more, leaving **four normal-sized remnants** in total. Each remnant has **50% of the original's maximum HP** and **25% of its attack damage**.
- The same authored reaper artwork is reused at the smaller scales. A shrine remains active until its remaining guardians and all descendants are defeated. Splits and partial health persist through save/resume.
- **The reaper periodically fades out and returns.** It can attack and receive damage only while fully visible. Damage over time cannot hurt it during fading or hidden phases.

### Tide leviathans

- The sea-serpent boss has **blue Water, green Poison and pink Darkness variants**, with the same head, repeated body and tail structure. Attacks alternate between Water and the variant's element; the Water variant continues using Water.
- Its movement speed is **80% above the normal pursuer's base movement speed**. Its chain follows the path travelled by its head, preserving the body when the boss turns or pauses.
- The encounter begins with **ten health layers**, shown by a single framed bar and a separated **x10** counter. Damage exposes the next bar underneath. Breaking a layer removes one body piece, eventually leaving one head, one body and one tail. Damage that crosses a layer boundary carries through instead of being discarded.
- Body contacts share the head's health and status effects. One sword swing, projectile or area pulse cannot multiply its damage merely because it touches several pieces of the same serpent.
- The final death has an **80% random-item drop chance**, using the existing loot and save system.
- **Adjacent circles overlap by approximately half their visible diameter.** The body follows behind the head. Overlap is measured from the actual visible artwork rather than transparent sprite padding. Body and tail pieces face the camera at every pitch, keeping the chain joined as the view tilts while preserving its six-direction artwork and trail spacing.
- **The serpent alternates circling with committed inward attack passes.** The centre of its orbit follows the player gradually, and its orbit radius varies. When a pass begins, a warning ring marks the player's position at the start of the windup. The serpent commits to that aim point through the attack, then returns to circling.

### Cindermaw

- The main dragon uses the original reaper's large display scale, with **half its HP** and **five times its attack damage** at equivalent floor and encounter scaling.
- Its attacks deal Fire damage and include a directed fire breath. Smaller red, green and blue dragons join the encounter.
- **Explicit takeoff, flight and landing phases select their own authored animations.** Flight repositions the dragon; it can attack and receive damage only while grounded, including for damage-over-time effects.

### Upgrades and movement

- **Upgrade cards show what has already been purchased.** A medium grey line between the upgrade name and rarity displays the current contribution from chosen upgrades, beginning at zero. Percentage upgrades use values such as **(Current: +35%)**. Fixed health, stamina and recurring Skill Point bonuses keep their actual units so the readout does not mislabel them as percentages. Base stat allocations, relics and Golden Eggs are excluded from this upgrade-only total.
- **The upgrade selection delay increases from 0.2 seconds to 1.5 seconds.** Every newly shown set of choices gets its own delay. A press inherited from combat, a held activation key, or losing and regaining focus cannot skip the protection.
- **Dash speed grows with movement speed.** The dash still covers its original **3.696 metres** in clear space, but a faster character completes that distance sooner. The existing wind animation keeps its independent eight-frame, 12-FPS timing. Collision probes cover the full dash even when it finishes within one simulation frame.

## Fixes

- **Forgotten Vaults and other chests can be opened during combat actions.** A current melee strike, spell cast or dash no longer prevents a nearby living player from opening a valid chest. The player must still be close enough, any required guardians must be defeated, and a chest cannot pay twice.
- **Airborne effect sprites draw over complete enemy sprites.** Airborne impacts, spells and melee effects appear at up to **80% opacity**, retaining their existing fades. Floor effects stay on the ground. This prevents effects from making enemies look cut in half.
- **Thermal Shock does not splash a serpent through its own body.** Secondary reaction damage deduplicates other affected serpent owners too.
- **Body hits share elemental status stacks.** For example, Ice Shard hits on separate parts of the same serpent contribute to the same Frost stack and third-hit fracture.
- **Serpent spacing follows terrain height changes.** Body and tail positions follow the head's travelled distance through changes in elevation as well as along the ground, keeping the overlapping chain together on uneven terrain. Vertical steps preserve the last facing direction.
- **Invulnerability does not masquerade as a target death.** Furnace Brand, Thornline and Soul Tether retain their remaining duration while a living boss evades. They cannot damage, transfer damage or snap against an invulnerable endpoint; normal behavior resumes when the target returns. Actual deaths still trigger their existing death behavior once.
- **Shrine bosses use one dedicated name and health display.** Selecting a boss suppresses the ordinary target panel so its identity and HP are not repeated. Attacking a serpent body section keeps that section as the physical aim point while the boss display uses the leviathan's identity and shared HP. Extra body sections do not create a trail of ordinary enemy map icons.
- **Large bosses can be selected across their displayed height.** Reaper and dragon selection areas match their larger sprites.

## Art and UI

- Chests, skulls, map icons, shrine surfaces, new guardians, bosses, attacks and boss-name effects use newly generated artwork in Ember Court's pixel style.
- Skull props combine separate front and back relief surfaces into a 3D shape. Steep connecting surfaces use a bone texture instead of stretching the face image around the sides.
- Shrine landmarks are true 3D sculptures; the summoned creatures use directional sprite animation.
- Every new family has six authored directions at 12 FPS for locomotion, attacks, idle, hurt and death. Dragons also have separate flight, takeoff and landing clips. The completed validator checked the actual decoded cells for blank frames, invalid crops and identical repeated frames, and checked the runtime's selected frame in every direction.
- Generated map icons depict the actual landmark or creature category instead of the former geometric symbols.
- Actual Windows captures cover the old and new map, upgrade cards, chest, skull and three shrine models, plus the newly added bosses and their phases. They show the running game with labelled sample scenes; the boss additions have no earlier counterpart. The gallery below links the uploaded image assets.

## Actual Windows captures

These are actual 1024 × 720 captures of the previous and updated game, with labelled scripted scenes and isolated saves. The previous views use the public alpha.12 build; the updated views use the released alpha.13 production source. They are not generated stand-ins for screenshots.

### Major world and interface changes

| View | Before — alpha.12 | After — alpha.13 |
| --- | --- | --- |
| Map and exploration fog | ![Map and exploration fog before](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/map-before.png) | ![Map and exploration fog after](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/map-after.png) |
| Upgrade readout | ![Upgrade readout before](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/upgrades-before.png) | ![Upgrade readout after](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/upgrades-after.png) |
| Rounded chest | ![Rounded chest before](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/chest-before.png) | ![Rounded chest after](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/chest-after.png) |
| Relief skull | ![Relief skull before](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/difficulty-skull-before.png) | ![Relief skull after](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/difficulty-skull-after.png) |
| Veil shrine | ![Veil shrine before](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/veil-shrine-before.png) | ![Veil shrine after](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/veil-shrine-after.png) |
| Tide shrine | ![Tide shrine before](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/tide-shrine-before.png) | ![Tide shrine after](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/tide-shrine-after.png) |
| Cinder shrine | ![Cinder shrine before](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/cinder-shrine-before.png) | ![Cinder shrine after](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/cinder-shrine-after.png) |

### New boss encounters

These bosses are new additions with no previous boss counterpart. The shrine comparisons above show their former landmarks.

**Veil Reaper — visible and vulnerable.**

![Visible Veil Reaper](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/veil-boss-after.png)

Additional actual states: [fully veiled](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/veil-boss-phased-after.png), [authored death and descendants](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/veil-boss-death-after.png), [first split into two Reapers](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/veil-boss-split-after.png).

**Tide leviathan — complete moving chain, including the raised terrain crossing.**

![Tide leviathan with ten health layers](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/tide-boss-after.png)

[After a health layer is depleted: one fewer body piece and ×9](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/tide-boss-layer-after.png). The final images confirm that the round pieces remain connected across the terrain step.

**Cindermaw — grounded combat.**

![Grounded Cindermaw](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/cinder-boss-after.png)

Additional actual states: [grounded attack and fire breath](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/cinder-boss-breath-after.png), [airborne and invulnerable](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/cinder-boss-airborne-after.png).

The [native scene report](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/alpha13-native-scenes.json) and [artifact/hash summary](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/alpha13-native-ci-summary.json) record the test coverage and its limits.

## Performance

- Exploration is stored in a **256 × 256 world-space mask** and serialized as a compact bitfield.
- The four cloud layers are composited into one cached **256 × 256 pixel sheet** for each map projection. Fog updates when exploration changes; standing still reuses the cached sheet.
- Serpent bodies reuse their generated body artwork along the chain. Reaper descendants reuse the original actor sheets at smaller scales.
- These describe the implementation. A frame-rate or loading-time improvement is not claimed without a measured runtime result.

## Save compatibility and fresh runs

- **Start a fresh run to receive the new map layout.** Layout version 3 guarantees the 15 chests and the Veil/Tide/Cinder shrine set on each floor.
- Existing version 1 and version 2 runs keep their original landmark positions and chest counts so an update cannot move an opened vault, an active encounter or a saved character into a different map. Their older map layout remains associated with that run when descending.
- Existing saves without an exploration mask begin by revealing the starting area and the player's current location. They do not automatically disclose the whole old map.
- Game saves remain in **%APPDATA%\EmberCourt**.

## Update package

- The verified release package contains **2,924 installed files**, totalling **1,136,820,168 bytes**.
- The incremental change contains **103 changed files: 78 added and 25 modified**. It adds **8 packs totalling 119,504,457 bytes** and retains **51 immutable packs** from the existing public release by reference.
- All packaged file, pack and record hashes were checked. The uploaded assets match the prepared release, including the final signed manifest. The Windows public-update check then downloaded exactly the eight new packs from an intact alpha.12 installation and verified every resulting file. Pack totals exclude the signed manifest, HTTP redirect/header traffic and failed-retry overhead; installation or repair can need additional existing packs.

## Verification

- **122 deterministic game tests passed**, with zero failures, skips, cancellations or TODOs: 36 damage, 15 input/run-flow, 11 stat-allocation, 9 exploration/world, 11 gameplay-update, 22 shrine-boss and 18 phase-interaction cases. They import the actual alpha.13 game modules.
- Exploration cases exercise initial reveal, the 9.5-metre radius, continuous fast movement, teleport handling, save validation, fog transparency/cache reuse, 15 reachable chests, the three shrine themes, old layout coordinates and the actual chest and shrine geometry.
- Encounter cases exercise reaper generations and completion, shared serpent damage and statuses, health-layer overflow, variant attacks, trail spacing/orbit behavior, dragon balance, visible/grounded vulnerability, authored animation selection and encounter save/resume.
- Phase cases exercise actual Furnace Brand, Thornline, Soul Tether and Ice Shard casts; direct, environmental and transferred damage; existing hostile projectiles; Hourglass eligibility; and melee impact/contact receipts. Vulnerable controls confirm that the same attacks still work outside the evade window.
- **Generated-art integrity passed for 63 PNGs, 95 clips/atlases, 546 directional sequences and 2,532 frame/prop crops.** The validator checks real file paths, crop bounds, visible alpha occupancy and decoded-pixel hashes. It found no blank crops, opaque sprite backgrounds or repeated visible frames within an authored animation sequence after the two death-sheet background corrections.
- The actual runtime animation selector was exercised at every authored frame and in all six directions for idle, walk, attack, hurt and death, plus the dragons' fly, takeoff and landing states. A supported-state label alone was not accepted as proof that the state selects its artwork.
- The final simulation and art commands were repeated after importing the corrected floating-skull and blue-serpent death sheets and the final selector compatibility change; both passed.
- **63 toolkit tests passed.** Windows launcher CI run **48161515292** passed both its Node and native launcher jobs.
- The launcher report records **10 checks, 4 captures and zero console errors** on **Windows / Electron 45.6.1**. Three captures are read-only sample-state previews; the fourth exercises the actual main-process missing-installation profile. This verifies the recorded launcher scenarios; the separate live-feed run checks installation and update of this release from the public host.
- **Native full-game scene run 48181650895 passed 29 checks**, with **23 actual 1024 × 720 captures**, zero script errors and zero resource failures on **Windows / Electron 45.6.1**. It loads the actual prior and current game, world generator, THREE/WebGL renderer and generated assets.
- The native checks exercise immediate spawn discovery and saved fog, upgrade readout placement and input delay, shrine summons, the Reaper's visible/fading/hidden cycle and split, the serpent's health layers, round camera-facing body pieces and overlap through terrain-height changes, dedicated boss displays, and the Dragon's grounded attack, fire breath, takeoff, flight, landing and restored vulnerability.
- The corrected Tide captures show one continuous round chain across the tested terrain step, with approximately half-diameter overlap through the bend and the health counter changing from **x10** to **x9** after a layer breaks.
- The same final Game CI run passed **122 gameplay tests** and its separate **15-check, 5-capture UI regression job** with zero errors. Those UI captures cover the existing Stats/death screens; the separate full-game scene job covers the new world and bosses.
- The downloaded native scene, UI and launcher artifact ZIPs matched their GitHub SHA-256 digests.

### Verification scope

The native scenes use an isolated, labelled test save. The test restores its sample upgrade ledger and unequips automatic player skills through the real loadout API before advancing boss phases; it refreshes player health between controlled simulation steps. The Windows runner uses SwiftShader WebGL with frozen display captures scheduled at 1 FPS, while the real authored animation selector uses 12 FPS and the simulation is advanced at 60 Hz. These settings belong to the test harness and are not included in the game update.

These checks and captures do not constitute a complete player run, an interactive UAC or native file-picker test, or a hardware GPU benchmark. No frame-rate or loading-time improvement is claimed.

### Verified public installation and update

**Live Windows run 48183874999 passed all seven checks with zero errors**, using the production updater on Windows x64 / Node 24.22.3. [Read the machine-readable verification report](https://github.com/swivelz09-beep/EmberCourt-Releases/releases/download/v2.5.0-alpha.13/live-release-verification.json).

- Both public manifests verified with the existing player launcher's pinned Ed25519 key. The latest feed matched the independently prepared alpha.13 version, title, sequence and complete inventory.
- A clean disposable installation reconstructed the **2,846-file alpha.12 baseline** from **51 public packs / 786,054,105 compressed bytes**.
- Updating that intact baseline changed **103 files**, removed **zero files**, and downloaded exactly **8 new packs / 119,504,457 bytes**. No baseline pack was selected or staged for the update.
- Every one of the **2,924 installed alpha.13 files**, totalling **1,136,820,168 bytes**, matched its signed size and SHA-256 hash.
- A fresh latest-feed check followed by apply changed **zero files**, selected **zero packs**, downloaded **zero bytes**, and emitted **zero download events**. The disposable folder was removed after the check.

The tested updater and feed configuration are byte-identical to those shipped in **Launcher 1.0.0**, so existing players can keep their current launcher. The live check uses a disposable native Windows folder without UAC. It does not exercise native file picking, UAC consent or a complete manual game run; the separate native scene job verifies the specified rendering and encounter scenarios. The downloaded live-report artifact ZIP matched its GitHub SHA-256 digest.

## Updating

Close the game, open the player launcher, select **Check for updates**, and apply the offered update. Use a fresh run for the new 15-chest floor layout. The release is distributed through the existing [EmberCourt-Releases](https://github.com/swivelz09-beep/EmberCourt-Releases/releases) launcher feed.

---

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
