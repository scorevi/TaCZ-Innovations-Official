# Compatibility Modules for Pack Creators

TaCZ Innovations ships its optional third-party integrations as separate, self-contained modules alongside the gameplay scripts. This keeps the loot, fusion, and mob-drop cores free of any single mod's assumptions: each compat module is inert unless its target mod is loaded, holds no gameplay logic of its own, and can be removed without changing what drops, fuses, or spawns.

## Modules

| Module | Targets | Responsibility |
|---|---|---|
| `tacz_ali_compat.js` | Advanced Loot Info | Verifies the wildcard per-table loot modifiers landed; documents the ALI phase regexes the injection relies on. No drop logic. |
| `tacz_enchant_compat.js` | Framework-level (any enchantment) | Repairs stale enchantment `Holder` references on any enchanted item so network sync and world saves never fail. |
| `tacz_amr_compat.js` | Apotheosis Modern Ragnarok | Canonicalizes AMR enchantment holders on TaCZ guns at item-change time (plus login and reload), targeting the class of enchantment that AMR places on guns. |

All three probe for their dependency at load and early-out (logging once) when it is absent. None are required; install only the ones your pack needs.

## Why enchantments need explicit compatibility at all

An enchantment on an item is a `Holder<Enchantment>`. The clientbound container packet encodes that holder by its numeric id in the current server-to-client registry `IdMap`. If the holder instance on the item is not the exact instance the live registry expects, the encode throws `Can't find id for 'Reference{...}'` and the player is disconnected; if it happens at save time the world fails to save with `not valid in current registry set`.

This is registry hygiene, not a bug in any one mod:

- **`tacz_enchant_compat.js`** is the general guard. It detects a broken holder with `registry.getIdOrThrow(value)` (which throws when the value is not the registry's instance), rebuilds via `registry.getHolderOrThrow(id)`, and preserves every enchantment id and level exactly. It runs on login, on datapack reload (`ServerEvents.recipes`), and on a throttled tick.
- **`tacz_amr_compat.js`** exists because AMR is the mod that makes TaCZ guns enchantable (`MakeGunEnchantableMixin` overrides `isEnchantable`), and two of its gun enchantments (`projection_magic`, `perfect_block`) declare `"supported_items": []`, so they are written through Apotheosis's mainhand-slot path rather than normal item-type gating. Those writes are exactly the ones that can carry a non-canonical holder. The AMR module adds a `PlayerEvents.inventoryChanged` pass so a gun is canonicalized the moment its stack changes — the decisive improvement over a poll — and only touches TaCZ guns carrying `apotheosis_modern_ragnarok:*` ids.

Removing `tacz_amr_compat.js` leaves `tacz_enchant_compat.js` as the slower fallback; removing both returns the raw platform behavior.

## Enchantment merge on fusion

Gun+gun fusion merges the donor's enchantments onto the output: donor-only enchantments are added, shared enchantments sum their levels, and the result is clamped to each enchantment's configured maximum. The cap prefers Apotheosis's `EnchantmentInfo#getMaxLevel()` when Apothic Enchanting is present, else vanilla `Enchantment#getMaxLevel()`. Fused holders are rebuilt as canonical references so the item saves and syncs cleanly. (Documented in full under [Kitbashing](kitbashing.md), "Enchantment merge".)

## Mob drops: Projection Magic exclusion

AMR's Projection Magic recycles bullets, so a gun carrying it is self-sufficient for ammo. The mob-drop script excludes a caliber from the drop pool when **every** carried gun of that caliber has Projection Magic, controlled by `projectionMagicWeight` (default `0.0` = exclude; set above `0` to keep it at that weight multiplier). The check reads the enchantment from the 1.21.1 component and is guarded, so it is a no-op without AMR. A second, non-Projection-Magic gun of the same caliber keeps the caliber in the pool.

## Configuration surface

These modules expose only toggles and diagnostics, not balance knobs:

- `tacz_enchant_compat.js`: `enabled`, `repairTickInterval`, `debug`.
- `tacz_amr_compat.js`: `enabled`, `amrNamespace`, `gunItems`, `sweepIntervalTicks`, `verbose`, `debug`.
- `tacz_ali_compat.js`: `expectedFamilies`, `minInjectedModifiers`, `debug`.

## Integration notes

- TaCZ cache and registry APIs are version-sensitive; pin TaCZ (and AMR, if used) and test before release.
- `tacz_amr_compat.js` depends on AMR's bridge that lets guns accept enchantments. Without AMR the module is inert and guns are not enchantable through Apotheosis.
- Never hot-reload scripts into a live world while enchanted items are loaded; deploy when the world is closed and restart. This is the operational half of the enchantment-stability rule.
