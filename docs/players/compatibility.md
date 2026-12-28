# Compatibility and Companion Mod for Players

TaCZ Innovations requires the **TaCZ Innovations - KB Helper** companion mod. A small optional ALI diagnostic module sits next to the main scripts. The companion is **not optional**.

## Required companion mod

**TaCZ Innovations - KB Helper** (`tacz_innovations_kbhelper`, contract API v1, latest `0.2.31`) is a separate Java mod that provides:

- Extra magazine capacity and handling upgrades from fusion (`Capacity:` and `Handling:` tooltip lines).
- Hybrid magazine upgrades for fused extended magazines.
- Anvil preview hints when a combination is blocked.
- Loot tiers: Unfused (`UF-...`) and Pre-Fused (`PF-...`) guns plus `A-UF-...` / `A-PF-...` attachments, with baked bonuses and strict donor rules.
- Live wildcard loot injection, so new containers work right away without a restart.
- HUD readability options, optional tier slot borders, and responsive in-game server/client settings screens.
- Protection against enchantment-data reload glitches, so enchanted items keep saving and syncing cleanly.

Install the companion jar in your instance's `mods/` folder and keep it version-matched with the script addon. The scripts check for the companion and its contract version at startup. If it is missing or outdated, the main script logs one clear `REQUIRED DEPENDENCY` error and all addon scripts disable themselves instead of running without safety guarantees.

If you install the companion alone, companion-only settings remain available while script-only sections (UF/PF categories and the Debug tab) are hidden automatically. The HUD Slot Borders tab stays available for existing tiered items and shows a small note that new tiered items will not be generated. Outdated scripts are treated the same as missing scripts. The companion's settings screens are responsive and keep a stable layout across tabs. Debug > Rebuild Wildcard Loot is single-player only, works while startup readiness is pending, and syncs live tier settings before rebuilding.

## Compat module functions

| Module | What it does |
|---|---|
| `tacz_compats/tacz_ali_compat.js` | Verifies the wildcard loot modifier and addon table are present for **Advanced Loot Info (ALI)** and logs drift. Diagnostic only. ALI itself does the display. |

- The ALI module quietly does nothing when ALI is not installed.
- The old v1 `tacz_enchant_compat.js` and `tacz_amr_compat.js` repair scripts were removed in v2.0.0. Enchantment reference stability is now handled directly by the required companion mod at save/network-sync boundaries.

## Enchanted guns should not crash you anymore

- Enchantments in modern Minecraft are stored by reference.
- A `/reload` or script change can leave an already-loaded item pointing at an enchantment reference the game can no longer find.
- The next inventory sync then fails with a message like `Failed to encode packet` or `Can't find id for 'Reference{...}'` and disconnects you, or saving fails with a registry error.
- The companion now canonicalizes stale enchantment references during network encoding and accepts them on save when the live registry has the same key without rewriting your items.
- Install the companion before rejoining with old enchanted/AMR items. Avoid `/reload` with enchanted guns loaded and use a full restart instead.

> **AMR is not required for fusion abilities.**
>
> - Smart Lock, Explosive Rounds, and Elemental Rounds require **Gunsmith Lib 7.x**.
> - AMR (**Apotheosis: Modern Ragnarok**) is an Apotheosis addon that makes TaCZ guns enchantable and adds gun enchantments such as Projection Magic.
> - AMR only affects enchantability, enchantment stability, and Projection Magic ammo behavior.

## Fused guns keep and merge enchantments

- When you fuse two guns, donor-only enchantments are added.
- Shared enchantments stack up to the configured maximum (for example Looting III + Looting II = Looting V, capped at Looting VIII with Apotheosis).
- See [Kitbashing](kitbashing.md#what-fusion-improves) for the fusion overview.

## AMR gun enchantments and ammo drops

- AMR's **Projection Magic** makes a gun recycle its own bullets, so it does not need dropped ammo.
- A caliber stops dropping when **every** gun you carry of that caliber has Projection Magic.
- Carry a second gun of the same caliber without Projection Magic and the caliber drops again.

## Fletching-table overhaul mods

- If a mod gives the Fletching Table its own GUI, Ammo Fusion automatically switches to **sneak + right-click** for conversions.
- See [Ammo Fusion](ammo-fusion.md) for the controls.

## Installing them

- Keep the required companion jar in `mods/` and the optional compat module in the `tacz_compats/` subfolder of the `[TaCZ Innovations]` pack folder alongside the main scripts (`tacz_core.js`, `tacz_mob_ammo_drops.js`, `tacz_ammo_fusion.js`).
- Keep exactly one companion jar in `mods/`. Do not keep old v1 repair compat scripts.
- For more answers, see [Good to Know](../good-to-know.md).
