# TaCZ Innovations

<p align="center"><img width="574" height="350" alt="th_b" src="https://github.com/user-attachments/assets/41627499-9068-47b8-ab4f-23d92bda477f" /></p>

**An addon containing unconventional prototype mods for Timeless and Classics Zero (TaCZ), powered by KubeJS.**

What started as a **personal** mod of mine, now a highly modular bundle of mods for **Minecraft NeoForge 1.21.1** and **TaCZ 1.2.0+**, exclusively made for **single-player** only. 

It adds TaCZ guns and respective ammo to structure loot from all kinds of vanilla and modded structures existing in your pack with balance, keep your arsenal supplied with ammo on the go, and turns the anvil into a kitbashing, welding bench with fusion levels, catalysts, and level-scaled abilities.

## Why I've built this 
The sole reason why I made these mods is because I've been long wanted to explore untapped, a bit unconventional capabilities of TaCZ that can be adapted anywhere with various gunpacks, where in it actually improves the gun and attachment stats natively without going onto extremes or traditional crafting recipes, **have its own identity** and avoiding that generic feeling, something the mainstream addons existing in the modding platforms are lacking. Although, you can have the progressive feeling back by levering a switch in the config.

Also stay tuned for new features and bug fixes via the Discussions section.

## Features

- **Global Loot Tables:** structure chests including open ones can contain usable, customized guns with varying attachments. Not all the time you get so much guns out of the bat.
- **Loadout-aware mob ammo drops:** drops favor the gun in your hand and help when reserves are low. Really depends on your weapon team compositions, so may vary.
- **Anvil Kitbashing:** fuse guns, weld attachments onto guns, and build attachment composites now all enabled by default and individually toggleable via `CONFIG.fusionModes`.
- **Ammo Fusion:** Converts surplus ammo into a chosen or currently-needed caliber at a lossy, recipe-derived rate via the Fletching Table.
- **Weapon Progression:** catalysts, donor-level inheritance, level-scaled stats, and one-shot ability identity rolls. Make your weapons have its unique identity.
- **Extensive Customization:** rates, weights, chances, caps, catalysts, and ability gates are HIGHLY configurable. From time to time I may balance certain values out there without notice.

NOTICE: The configuration's baselines are adjusted with balance according to TaCZ's default gun pack and configuration. So barebones and no 3rd-party gun packs. Though I tested these on other small to large modpacks like ATM and TNP LL8.

## Requirements

- Minecraft NeoForge 1.21.1
- KubeJS 2101.7.x
- Official TaCZ 1.21.1 (1.2.0+)
- At least one gun pack (Note: TaCZ already includes a default pack)

### Optional:
- Sophisticated Backpacks
- Curios API
- GunsmithLib 7.x for **fusion abilities** 
  * Fusion and loot still work without it
 
> [!IMPORTANT]
> This addon does not **depend** on the [TaCZ JS](https://www.curseforge.com/minecraft/mc-mods/tacz-js) mod, no references are mentioned.

## Modules

| Script | Function |
|---|---|
| `tacz_wildcard_loot.js` | Adds randomized TaCZ guns, attachments, spare ammo, and rare Jury-Rigged parts to structure containers. |
| `tacz_mob_ammo_drops.js` | Makes hostile mobs drop ammo for carried calibers, favoring held guns and low reserves. |
| `tacz_ammo_fusion.js` | Fletching-table ammo fusion: converts surplus ammo into a chosen or currently-needed caliber at a lossy, recipe-derived rate. |
| `tacz_kitbash_fusion.js` | Anvil gun fusion, attachment welding/composites, fusion-level catalysts, and level-scaled abilities. |

## Compatibility

- Single-player and integrated-server scope. Kitbash is guarded off on dedicated servers by default. No plans for multiplayer support, unless you pay me well enough to do so.
- TaCZ APIs are version-sensitive, pin and test before updating a pack.
- The scripts are independent; use any subset.
- As indicated in the requirements, only current and upcoming future TaCZ versions will be supported!

### Gun Pack Compatibility

* **Inclusions:** The release archive contains only the KubeJS scripts. Third-party TaCZ gun packs are not bundled in the download.
* **Default support:** Works out of the box with the built-in **Timeless and Classics Zero** gun pack.
* **Additional gun packs:** The loot tables and anvil fusion system detect loaded TaCZ firearms automatically, so any extra gun packs you add to your instance will work without extra setup.

## Install

1. Download the latest release '.zip' located at the right sidebar of this page.
2. Extract and copy the `kubejs/server_scripts/*` files into your instance's `kubejs/server_scripts/` folder.
3. Restart or run `/reload`, then check `latest.log` to make sure they loaded properly with no errors from KubeJS.

## Documentation (must read!)

- [Documentation index](docs/README.md)
- [Player guides](docs/README.md#players)
- [Pack creator guides](docs/README.md#pack-creators)
- [Screenshots of Features](img/readme.md)

## Support and FAQ

Use the GitHub issue tracker:

**https://github.com/scorevi/TaCZ-Innovations-Official/issues**

Include Minecraft, NeoForge, KubeJS, TaCZ, and GunsmithLib versions, your gun pack/addon list, the relevant `latest.log` section, and reproduction steps.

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

AI tools were used in a light-to-moderate capacity for these:
* **Boilerplate code and configuration structure:** Generating boilerplate patterns and laying out editable `CONFIG` blocks.
* **Release packaging scripts:** Automating comment stripping and zip packaging for public builds. Ugh, just like assembling a damn thing.
* **English documentation:** Editing grammar and phrasing in `README.md` and `docs/` as a non-native English speaker (I'm from SE Asia, so expect some inconsistent grammar).
