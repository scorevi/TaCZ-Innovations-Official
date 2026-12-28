# TaCZ Innovations

<p align="center"><img alt="th_b" src="https://i.ibb.co/j9jmzNyQ/th-b.png" /></p>

**An addon containing unconventional QoL mods for Timeless and Classics Zero (TaCZ), powered by KubeJS.**

Now available on **[CurseForge](https://www.curseforge.com/minecraft/customization/tacz-innovations)**! 

What started as a **personal** mod of mine, now a highly modular bundle of mods for **Minecraft NeoForge 1.21.1** and **TaCZ 1.2.0+**, exclusively made for **single-player / LAN** only. 

## Why I've built this 
The sole reason why I made these mods is because I've long wanted to explore the true untapped, a bit unconventional and full-potential capabilities of TaCZ that can be adapted anywhere with various gunpacks, wherein it actually improves the gun and attachment stats natively as well as **giving each weapon its own identity**, something the existing addons/mods in the modding platforms are currently lacking.

## Core Concepts Behind the Project
- **Modularity:** All systems work as individual entities rather than a monolithic package. Each loot generation, ammo drop, weapon kit bashing, and ammo conversion does its job and stays configurable. Players and pack creators have full control to adjust the balance to the particular world. The companion mod remains modular to the main modules.

- **Agnostic-driven:** All systems are made to be adaptable to whatever is currently installed, not based on hard-coded list of weapons, pack names, or folder naming guesses. The addon reads live guns, attachments and container tables dynamically and performant. It fully functions with minimal setups as well as with various gunpacks without any need for individual pack patching.

- **Reliability and integrity:** Fully constructed using only those features that TaCZ offers natively, leaving intact all aspects of base mod mechanics and animations. Stat limits prevent over-upgrades from turning each gun into something else, and random loot chances don't take into account any additional luck and modifiers. Existing loot is kept safe for further updates, and in case some optional part is not available, only that part gets disabled while everything else keeps working.

- **Experience-driven:** The addon emphasizes the way the experience feels through the first hours and throughout the whole game, rather than adding additional options like crafting, recipe restrictions, or stat overgearing. Loot will remain interesting, every gun will retain unique characteristics and tradeoffs, and nobody will dictate how you should play the game. The addon is backed up by clear documentation to ensure the understanding of every mechanic.

- **Innovative design:** This project is dedicated to the implementation of innovative solutions, rather than just another addon with familiar features like crafting tables and standard loot. Instead of that, the addon introduces new possibilities in native ways for TaCZ.

## Features

- **[MODULE] Global Loot Tables:** randomized TaCZ guns, attachments, spare ammo, and rare Jury-Rigged parts in dungeon, crate, and barrel containers. Supports **most** structures from **vanilla** and **modded** loot tables.
- **[MODULE] Smart Mob Ammo Drops:** hostile mobs can drop ammo for the calibers you actually carry, favoring your held gun and calibers running low.
- **[MODULE] Anvil Kitbashing:** fuse guns, weld attachments onto guns, and build attachment composites at an anvil into a leveled, identity-bearing equipment with optional level-scaled abilities.
  - **[CORE] Weapon Progression:** catalysts, donor-level inheritance, level-scaled stats, and one-shot ability identity rolls. Give every weapon its own unique identity.
- **[MODULE] Ammo Fusion:** converts surplus ammo into a chosen or currently-needed caliber at a lossy, recipe-derived rate via the Fletching Table.

**BALANCING DISCLAIMER**: 

For v1.0.0 and below - The configurations' baselines are balanced around TaCZ's default gun pack and config. So barebones and no 3rd-party gun packs.

For post-v1.0.0 version updates, the baselines are balanced around multiple, various gunpacks (pre-1.2.0/1.20.1) installed from CurseForge and their latest configurations in extensive playtesting and used the TaCZ's built-in gunpack compat conversion tool. The addon **scales seamlessly** whether you remove or add more gunpacks.

## Requirements

- Minecraft NeoForge 1.21.1
- KubeJS 2101.7.x
- Official TaCZ 1.21.1 (1.2.0+)
- KB Helper companion mod (for v2.0.0 and later - to ensure stability and compatiblity)
- At least one gun pack (Note: TaCZ already includes a default pack)

### Optional:
- Sophisticated Backpacks
- Curios API
- Gunsmith Lib 7.x for **fusion abilities** 
  * Fusion and loot still work without it
  * If you have AMR (Apotheosis Modern Ragnarok) mod, it already comes with Gunsmith Lib 7.0.1 so no further installation required.
 
> [!IMPORTANT]
> No external dependencies since TaCZ currently doesn't natively support KubeJS integration. This addon does not **depend** on the [TaCZ JS](https://www.curseforge.com/minecraft/mc-mods/tacz-js) mod, no references are mentioned.

## Compatibility

- **Compatibility modules** are now optionally available for certain mods and a general enchantment compatibility from other mods. With the companion mod, these modules will be deprecated permanently.
- Single-player and LAN scope. No plans for multiplayer support, unless you pay me well enough to do so.
- TaCZ APIs are version-sensitive, test before updating a pack.
- The core scripts are independent. You may use any subset.
- Only current and upcoming future TaCZ versions will be supported!

### Gun Pack Compatibility

* **Inclusions:** The release archive contains only the KubeJS scripts. Third-party TaCZ gun packs are not bundled in the download.
* **Default support:** Works out of the box with the built-in **Timeless and Classics Zero** gun pack.
* **Additional gun packs:** The modules detect loaded TaCZ firearms automatically, so any extra gun packs you add to your instance will work without extra setup.

## Install

1. **Download** the latest release from the right sidebar on this page.
2. **Extract and merge** the contents directly into your instance's **`kubejs/`** folder.
   * *Optional:* Remove the script files for any module you do not want to use.
3. **Restart** your game or run **`/reload`** in-game to load the scripts.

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

