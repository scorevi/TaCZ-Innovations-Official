# TaCZ Innovations

<p align="center"><img width="574" height="350" alt="th_b" src="https://github.com/user-attachments/assets/41627499-9068-47b8-ab4f-23d92bda477f" /></p>

**An addon containing unconventional QoL mods for Timeless and Classics Zero (TaCZ), powered by KubeJS.**

What started as a **personal** mod of mine, now a highly modular bundle of mods for **Minecraft NeoForge 1.21.1** and **TaCZ 1.2.0+**, exclusively made for **single-player / LAN** only. 

## Why I've built this 
The sole reason why I made these mods is because I've been long wanted to explore untapped, a bit unconventional capabilities of TaCZ that can be adapted anywhere with various gunpacks, wherein it actually improves the gun and attachment stats natively without going onto extremes or traditional crafting recipes, **giving each weapon its own identity** and avoiding that generic feeling, something the mainstream addons existing in the modding platforms are currently lacking. With this, you will have the progressive feel just like any major mod out there. 

Also stay tuned for new features and bug fixes via the Discussions section.

Now available on **[CurseForge](https://www.curseforge.com/minecraft/customization/tacz-innovations)**! 

## Features

- **[MODULE] Global Loot Tables:** randomized TaCZ guns, attachments, spare ammo, and rare Jury-Rigged parts in dungeon, crate, and barrel containers. Supports **most** structures from **vanilla** and **modded** loot tables.
- **[MODULE] Smart Mob Ammo Drops:** hostile mobs can drop ammo for the calibers you actually carry, favoring your held gun and calibers running low.
- **[MODULE] Anvil Kitbashing:** fuse guns, weld attachments onto guns, and build attachment composites at an anvil into a leveled, identity-bearing equipment with optional level-scaled abilities.
  - **[CORE] Weapon Progression:** catalysts, donor-level inheritance, level-scaled stats, and one-shot ability identity rolls. Give every weapon its own unique identity.
- **[MODULE] Ammo Fusion:** converts surplus ammo into a chosen or currently-needed caliber at a lossy, recipe-derived rate via the Fletching Table.

NOTICE: The configurations' baselines are balanced around TaCZ's default gun pack and config. So barebones and no 3rd-party gun packs. Though I tested these on other small to large modpacks like ATM and TNP LL8.

## Requirements

- Minecraft NeoForge 1.21.1
- KubeJS 2101.7.x
- Official TaCZ 1.21.1 (1.2.0+)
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

- **Compatibility modules** are now optionally available for certain mods and a general enchantment compatibility from other mods 
- Single-player and integrated-server scope. No plans for multiplayer support, unless you pay me well enough to do so.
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

Use the GitHub issue tracker:

**https://github.com/scorevi/TaCZ-Innovations-Official/issues**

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

The original concept, system design, and all core logic were written **manually** by hand. AI tools were only used in a **light-to-moderate** capacity strictly for the following tasks:

* **Boilerplate code and configuration structure:** Generating **boilerplate** patterns and laying out editable `CONFIG` blocks.
* **Release packaging scripts:** Automating comment stripping and zip packaging for public builds. Ugh, just like assembling a damn thing.
* **English documentation:** Editing grammar and phrasing in `README.md` and `docs/` as a non-native English speaker (I'm from SE Asia, so expect some inconsistent grammar).

