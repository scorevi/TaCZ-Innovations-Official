# Compatibility Modules for Pack Creators

**The one-sentence rule:** the compat modules are optional compatibility bridges; they never change loot, fusion, or mob-drop balance.

Full config defaults: [Configuration Reference](config-reference.md#compatibility-modules).

TaCZ Innovations ships its optional third-party integrations as separate, self-contained modules alongside the gameplay scripts. Each compat module is inert unless its target mod is loaded, carries no gameplay logic of its own, and can be removed without changing what drops, fuses, or spawns.

## Modules

| Module | Targets | Responsibility |
|---|---|---|
| `tacz_ali_compat.js` | Advanced Loot Info | Verifies wildcard loot is present for ALI and logs drift. No drop logic. |
| `tacz_enchant_compat.js` | Any enchantment | Repairs stale enchantment references on enchanted items so network sync and world saves do not fail. |
| `tacz_amr_compat.js` | Apotheosis: Modern Ragnarok (AMR) | Repairs stale AMR enchantment references on TaCZ guns promptly after item changes, on login/reload, and on a periodic pass. **Not required for fusion abilities.** |

All three check for their dependency at load and log once if it is absent. None are required; install only the ones your pack needs.

> **Abilities are separate.** Smart Lock, Explosive Rounds, and Elemental Rounds require **Gunsmith Lib 7.x**, not AMR. **AMR (Apotheosis: Modern Ragnarok)** is an Apotheosis addon that makes TaCZ guns enchantable; the AMR module only affects enchantment stability and Projection Magic ammo behavior. A pack with Gunsmith Lib and no AMR still gets every fusion ability.

## Why enchantment compatibility exists

Enchantments on saved items can become stale when the game reloads its data, such as after a `/reload` or a script change. The next inventory sync can then disconnect the client, or saving can fail with a registry error.

This is registry hygiene, not a bug in any one mod:

- `tacz_enchant_compat.js` is the general guard. It detects broken enchantment references and repairs them while preserving every enchantment and level exactly. It runs on login, after a reload, and on a short timer.
- `tacz_amr_compat.js` is the faster AMR-focused pass. It repairs a gun when its stack changes and also runs on login, reload, and a short fallback interval. It only touches TaCZ guns carrying AMR enchantments.

Removing `tacz_amr_compat.js` leaves `tacz_enchant_compat.js` as the slower fallback; removing both returns the raw platform behavior.

## Enchantment merge on fusion

Gun+gun fusion merges the donor's enchantments onto the output: donor-only enchantments are added, shared enchantments sum their levels, and the result is clamped to the enchantment's configured maximum. When Apothic Enchanting is installed, its per-enchantment maximum is used (for example Looting VIII); otherwise the vanilla cap applies. Merged enchantments save and sync normally. The anvil preview may not show them until the result is taken. (See [Kitbashing](kitbashing.md), "Enchantment merge".)

## Mob drops: Projection Magic exclusion

AMR's Projection Magic recycles bullets, so a gun carrying it is self-sufficient for ammo. The mob-drop script excludes a caliber from the drop pool when **every** carried gun of that caliber has Projection Magic, controlled by `projectionMagicWeight` (default `0.0` = exclude; set above `0` to keep it at that weight multiplier). A second gun of the same caliber without Projection Magic keeps the caliber in the pool.

## Confluence: Otherworld and the Fletching Table

Confluence registers its own fletching-table menu and does not handle crouching. Ammo Fusion detects `confluence` in `compat.fletchingTableMenuMods`, leaves the plain right-click to Confluence, and uses **sneak + right-click**: top face = bulk, sides = single by default. Both modes stay reachable. See [Ammo Fusion](ammo-fusion.md) for the interaction and config table.

## Configuration surface

These modules expose only toggles and diagnostics, not balance knobs:

- `tacz_enchant_compat.js`: `enabled`, `repairTickInterval`, `debug`.
- `tacz_amr_compat.js`: `enabled`, `amrNamespace`, `gunItems`, `sweepIntervalTicks`, `verbose`, `debug`.
- `tacz_ali_compat.js`: `enabled`, `expectedFamilies`, `requireModifier`, `requireTable`, `debug`.

## Integration notes

- Pin TaCZ (and AMR, if used) versions and test before release.
- `tacz_amr_compat.js` only helps with AMR's enchantment support. Without AMR, the module is inert.
- Never hot-reload scripts into a live world while enchanted items are loaded; install with the world closed and restart.
- See [Good to Know](../good-to-know.md) for common ecosystem questions.
