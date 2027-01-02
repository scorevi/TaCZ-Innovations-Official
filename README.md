# TaCZ Innovations

<p align="center"><img alt="th_b" src="https://i.ibb.co/j9jmzNyQ/th-b.png" /></p>

**An addon containing unconventional QoL mods for Timeless and Classics Zero (TaCZ), powered by KubeJS and KB Helper.**

What started as a **personal** mod of mine, now a highly modular bundle of mods for **Minecraft NeoForge 1.21.1** and **TaCZ 1.2.x**, exclusively made for **single-player / LAN** only. 

**NOTICE**: The **required companion mod** for **v2.0.0 and later** is now available separately on [**CurseForge**](https://www.curseforge.com/minecraft/mc-mods/tacz-innovations-kb-helper) and [**GitHub**](https://github.com/scorevi/tacz-innovations-kb-helper/). 

**Both scripts and companion mod are now strictly bundled as a single package** on this repository, **scripts-only** packages are no longer available here starting with v2.0.0 though you may get it separately via [**CurseForge**](https://www.curseforge.com/minecraft/customization/tacz-innovations). 

## Why I've built this 
The sole reason why I made these mods is because I've long wanted to explore the true untapped, a bit unconventional and full-potential capabilities of TaCZ that can be adapted anywhere with various gunpacks, wherein it actually improves the gun and attachment stats natively as well as **giving each weapon its own identity**, something the existing addons/mods in the modding platforms are currently lacking.

## Core Concepts Behind the Project
- **Modularity:** All systems work as individual entities rather than a monolithic package. Each loot generation, ammo drop, weapon kit bashing, and ammo conversion does its job and stays configurable. Players and pack creators have full control to adjust the balance to the particular world. The KB Helper companion mod is required for v2.0.0+ and follows the addon's contract handshake, while remaining usable standalone with script-only settings hidden.

- **Agnostic-driven:** All systems are made to be adaptable to whatever is currently installed, not based on hard-coded list of weapons, pack names, or folder naming guesses. The addon reads live guns, attachments and container tables dynamically and performant. It fully functions with minimal setups as well as with various gunpacks without any need for individual pack patching.

- **Reliability and integrity:** Fully constructed using only those features that TaCZ offers natively, leaving intact all aspects of base mod mechanics and animations. Stat limits prevent over-upgrades from turning each gun into something else, and random loot chances don't take into account any additional luck and modifiers. Existing loot is kept safe for further updates, and enchantment references are stabilized at save/sync boundaries by the companion mod. Every shipped script independently checks the required companion contract at startup and fails closed with one clear log error if it is missing or outdated, instead of running with partial or unsafe behavior.

- **Experience-driven:** The addon emphasizes the way the experience feels through the first hours and throughout the whole game, rather than adding additional options like crafting, recipe restrictions, or stat overgearing. Loot will remain interesting, every gun will retain unique characteristics and tradeoffs, and nobody will dictate how you should play the game. The addon is backed up by clear documentation to ensure the understanding of every mechanic.

- **Innovative design:** This project is dedicated to the implementation of innovative solutions, rather than just another addon with familiar features like crafting tables and standard loot. Instead of that, the addon introduces new possibilities in native ways for TaCZ.

## Features

- **[MODULE] Global Loot Tables:** randomized TaCZ guns, attachments, spare ammo, rare Jury-Rigged parts, and tiered **Unfused (UF)** / **Pre-Fused (PF)** guns plus **A-UF / A-PF** loose attachments in dungeon, crate, and barrel containers. Supports **most** structures from **vanilla** and **modded** loot tables.
- **[MODULE] Smart Mob Ammo Drops:** hostile mobs can drop ammo for the calibers you actually carry, favoring your held gun and calibers running low.
- **[MODULE] Anvil Kitbashing:** fuse guns, weld attachments onto guns, upgrade locked parts in place, and build attachment composites (merged into one combined stat block, including hybrid extended magazines) at an anvil into leveled, identity-bearing equipment with one-shot level-scaled abilities and permanent build history/inspect records.
  - **[CORE] Weapon Progression:** catalysts, donor-level inheritance, level-scaled stats and ammo speed, strict loot-tier donor rules, and one-shot ability identity rolls (gun fusion and attachment welds both advance them). Give every weapon its own unique identity.
- **[MODULE] Ammo Fusion:** converts surplus ammo into a chosen or currently-needed caliber at a lossy, recipe-derived rate via the Fletching Table.
- **[COMPANION] KB Helper (required):** fusion magazine capacity (`Capacity:`), permanent handling speed-ups (`Handling:`), hybrid magazine percent/tier, anvil preview hints, dynamic wildcard container injection, enchantment save/sync stability, optional HUD readability and tier slot borders, and responsive server/client settings screens with a single-player Debug > Rebuild Wildcard Loot tool.

**BALANCING DISCLAIMER**: 

For v1.0.0 and below - The configurations' baselines are balanced around TaCZ's default gun pack and config. So barebones and no 3rd-party gun packs.

For v2.0.0 and later - The configurations' baselines are balanced around multiple, various gunpacks (1.21.1 conversions of pre-1.2.0/1.20.1 packs) installed from CurseForge and their latest configurations in extensive playtesting and used the TaCZ's built-in gunpack compat conversion tool. The addon **scales seamlessly** whether you remove or add more gunpacks.

## Requirements

- Minecraft 1.21.1 with NeoForge 21.1.x
- KubeJS 2101.7.x
- Official TaCZ 1.21.1 (1.2.x+)
- **Required for v2.0.0+:** **KB Helper companion mod** (`tacz_innovations_kbhelper`) --> install the matching jar in your instance's `mods/` folder. Missing or outdated companion disables the addon scripts with one clear log error. GitHub bundles include the companion jar and `INSTALL.txt`. On CurseForge the companion is a separate download marked as a required dependency.
- At least one gun pack (Note: TaCZ already includes a default pack)

### Optional:
- Sophisticated Backpacks
- Curios API
- Gunsmith Lib 7.x for **fusion abilities** 
  * Fusion and loot still work without it
  * If you have AMR (Apotheosis Modern Ragnarok) mod, it already comes with Gunsmith Lib 7.0.1 so no further installation required.
- Advanced Loot Info (ALI) for loot-viewer integration (the optional ALI diagnostic module logs drift)
 
> [!IMPORTANT]
> The only external dependency is the **required KB Helper companion mod** for v2.0.0+. TaCZ itself still has no native KubeJS integration. This addon does not **depend** on the [TaCZ JS](https://www.curseforge.com/minecraft/mc-mods/tacz-js) mod, and no references are mentioned.

## Compatibility

- **Compatibility modules:** The old enchantment/AMR repair compat scripts were removed in v2.0.0. Enchantment holder stability is handled directly by the required companion mod at save/sync boundaries. Only the optional `tacz_ali_compat.js` diagnostic module remains. Its config and behavior are optional and inert without ALI.
- Single-player and LAN scope. No plans for multiplayer support, unless you pay me well enough to do so.
- TaCZ APIs are version-sensitive, test before updating a pack.
- Each shipped script is its own independent module, but all shipped scripts require the companion mod and verify its contract version at startup.
- Only current and upcoming future TaCZ 1.2.x versions will be supported! No backports are planned.

### Gun Pack Compatibility

* **Inclusions:** The GitHub bundled archive (`[TaCZ Innovations] <version> - Bundled.zip`) contains the KubeJS scripts, the matching required companion jar, and `INSTALL.txt`. Third-party TaCZ gun packs are not bundled in the download. On CurseForge, the script package and companion package are separate downloads with the companion marked as a required dependency.
* **Default support:** Works out of the box with the built-in **Timeless and Classics Zero** gun pack.
* **Additional gun packs:** The modules detect loaded TaCZ firearms automatically, so any extra gun packs you add to your instance will work without extra setup.

## Install

1. **Download** the latest release from the right sidebar on this page (or the GitHub bundled archive `[TaCZ Innovations] <version> - Bundled.zip` with the companion jar).
2. **Close Minecraft fully** and back up your world.
3. **Install the companion mod:** copy the matching `tacz_innovations_kbhelper-#.#.#.jar` into your instance's **`mods/`** folder. Keep only one companion jar in `mods/`. On CurseForge, install the companion file from its separate project.
4. **Install the scripts:** copy the contents of the archive's **`kubejs/`** folder into your instance's **`kubejs/`** folder, keeping the **`[TaCZ Innovations]/`** folder intact (it contains `tacz_core.js`, `tacz_mob_ammo_drops.js`, `tacz_ammo_fusion.js`, and `tacz_compats/tacz_ali_compat.js`).
   * *Upgrading from v1.0.0?* Delete the entire old `kubejs/server_scripts/[TaCZ Innovations]/` folder first (and old root-level TaCZ scripts from pre-v1 installs) so removed v1 files (`tacz_kitbash_fusion.js`, `tacz_wildcard_loot.js`, old enchantment-repair compat scripts) do not remain. Copy custom `CONFIG` values into the new config blocks manually, they are not migrated automatically.
   * *Updating from v2.0.x?* Replace the `[TaCZ Innovations]/` folder and update the companion jar; existing composites keep working and convert on their next fusion, weld, or upgrade. See the [upgrading guide](docs/upgrading.md).
   * *Optional:* Remove the script files for any module you do not want to use if you do not need that feature.
5. **Restart** your game. Do not hot-reload with `/reload` to avoid issues in loading the addon scripts and companion mod. Perform a full restart, and on first install let the loot tables generate for the next launch.

## Documentation (must read!)

- [Documentation index](docs/README.md)
- [Player guides](docs/README.md#players)
- [Pack creator guides](docs/README.md#pack-creators)
- [Screenshots of Features](img/readme.md)

## Support and FAQ
Stay tuned for new features and bug fixes via the Discussions section.

For bug reports, feature requests and compatibilities, you are hereby directed:
Use the GitHub issue tracker: **https://github.com/scorevi/TaCZ-Innovations-Official/issues**

Include **Minecraft**, **NeoForge**, **KubeJS**, **TaCZ**, and **Gunsmith Lib** versions, your gun pack/addon list, the relevant `latest.log` section, the **specific module/s you're having issue with** and reproduction steps.

Before you proceed in making an issue, visit the FAQ first.
[Frequently Asked Questions](FAQ.md)

## License

Copyright (c) 2026-2027 SP SCOREVI. All rights reserved. See [LICENSE.md](LICENSE.md).

## Credits

- [Timeless and Classics Zero (TaCZ)](https://github.com/MCModderAnchor/TACZ) - MCModderAnchor and the TaCZ team
- [KubeJS](https://github.com/KubeJS-Mods/KubeJS) - LatvianModder
- [GunsmithLib](https://github.com/ChloePrime/GunsmithLib) - ChloePrime

## Authors
- @scorevi (lead developer, no one else)

## AI Usage Disclosure

The original concept, system design, and all core logic were planned for a long period of time with human oversight prior to initial release and were written **manually** by hand. AI-assisted tools were only used in a **light-to-moderate** capacity strictly for the following tasks:

* **Boilerplate code and configuration structure:** Generating **boilerplate** patterns and laying out editable `CONFIG` blocks.
* **Release packaging scripts:** Automating comment stripping and zip packaging for public builds. Ugh, just like assembling a damn thing.
* **English documentation:** Editing grammar and phrasing in `README.md` and `docs/` as a non-native English speaker (I'm from SE Asia, so expect some inconsistent grammar).

The addon's own assets, logos and screenshots will remain as-is and manually edited via drawing tools without AI assistance.

