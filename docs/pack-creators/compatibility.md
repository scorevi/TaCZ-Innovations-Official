# Compatibility modules for pack creators

The compat modules are optional compatibility bridges. They never change loot, fusion, or mob-drop balance.

Full config defaults: [Configuration Reference](config-reference.md#compatibility-modules).

## Modules

TaCZ Innovations ships its optional third-party integrations as separate modules alongside the gameplay scripts.

- Each compat module is inert unless its target mod is loaded.
- Each carries no gameplay logic of its own.
- Each can be removed without changing what drops, fuses, or spawns.

| Module | Targets | Responsibility |
|---|---|---|
| `tacz_ali_compat.js` | Advanced Loot Info | Verifies wildcard loot is present for ALI and logs drift. No drop logic. |
| `tacz_enchant_compat.js` | Any enchantment | Repairs stale enchantment references on enchanted items so network sync and world saves do not fail. |
| `tacz_amr_compat.js` | Apotheosis: Modern Ragnarok (AMR) | Repairs stale AMR enchantment references on TaCZ guns promptly after item changes, on login/reload, and on a periodic pass. **Not required for fusion abilities.** |

- All three check for their dependency at load and log once if it is absent.
- None are required; install only the ones your pack needs.

> **Abilities are separate.**
>
> - Smart Lock, Explosive Rounds, and Elemental Rounds require **Gunsmith Lib 7.x**, not AMR.
> - **AMR (Apotheosis: Modern Ragnarok)** is an Apotheosis addon that makes TaCZ guns enchantable.
> - The AMR module only affects enchantment stability and Projection Magic ammo behavior.
> - A pack with Gunsmith Lib and no AMR still gets every fusion ability.

## Why enchantment compatibility exists

- Enchantments on saved items can become stale when the game reloads its data, such as after a `/reload` or a script change.
- The next inventory sync can then disconnect the client, or saving can fail with a registry error.
- This is registry hygiene, not a bug in any one mod.

- `tacz_enchant_compat.js` is the general guard. It detects broken enchantment references and repairs them while preserving every enchantment and level exactly. It runs on login, after a reload, and on a short timer.
- `tacz_amr_compat.js` is the faster AMR-focused pass. It repairs a gun when its stack changes and also runs on login, reload, and a short fallback interval. It only touches TaCZ guns carrying AMR enchantments.
- Removing `tacz_amr_compat.js` leaves `tacz_enchant_compat.js` as the slower fallback; removing both returns the raw platform behavior.

## AMR integration notes

- Gun+gun fusion merges donor enchantments and clamps them to the configured maximum, using Apotheosis's per-enchantment cap when Apothic Enchanting is present. See [Kitbashing](kitbashing.md#enchantment-merge).
- Mob drops exclude a caliber when every carried gun of it has **Projection Magic** (`projectionMagicWeight`, default `0.0` excludes; above `0` keeps it at that weight multiplier). A second gun of the same caliber without Projection Magic keeps it in the pool.
- Confluence's fletching-table menu is detected through `compat.fletchingTableMenuMods`, so Ammo Fusion switches to sneak + right-click; see [Ammo Fusion](ammo-fusion.md#interaction).

## Configuration surface

- `tacz_enchant_compat.js`: `enabled`, `repairTickInterval`, `debug`.
- `tacz_amr_compat.js`: `enabled`, `amrNamespace`, `gunItems`, `sweepIntervalTicks`, `verbose`, `debug`.
- `tacz_ali_compat.js`: `enabled`, `expectedFamilies`, `requireModifier`, `requireTable`, `debug`.

## Integration notes

- Pin TaCZ (and AMR, if used) versions and test before release.
- `tacz_amr_compat.js` only helps with AMR's enchantment support; without AMR the module is inert.
- Never hot-reload scripts into a live world while enchanted items are loaded; install with the world closed and restart.
- See [Good to Know](../good-to-know.md) for common questions.# Compatibility modules for pack creators

The compat modules are optional compatibility bridges. They never change loot, fusion, or mob-drop balance.

Full config defaults: [Configuration Reference](config-reference.md#compatibility-modules).

## Modules

TaCZ Innovations ships its optional third-party integrations as separate modules alongside the gameplay scripts.

- Each compat module is inert unless its target mod is loaded.
- Each carries no gameplay logic of its own.
- Each can be removed without changing what drops, fuses, or spawns.

| Module | Targets | Responsibility |
|---|---|---|
| `tacz_ali_compat.js` | Advanced Loot Info | Verifies wildcard loot is present for ALI and logs drift. No drop logic. |
| `tacz_enchant_compat.js` | Any enchantment | Repairs stale enchantment references on enchanted items so network sync and world saves do not fail. |
| `tacz_amr_compat.js` | Apotheosis: Modern Ragnarok (AMR) | Repairs stale AMR enchantment references on TaCZ guns promptly after item changes, on login/reload, and on a periodic pass. **Not required for fusion abilities.** |

- All three check for their dependency at load and log once if it is absent.
- None are required; install only the ones your pack needs.

> **Abilities are separate.**
>
> - Smart Lock, Explosive Rounds, and Elemental Rounds require **Gunsmith Lib 7.x**, not AMR.
> - **AMR (Apotheosis: Modern Ragnarok)** is an Apotheosis addon that makes TaCZ guns enchantable.
> - The AMR module only affects enchantment stability and Projection Magic ammo behavior.
> - A pack with Gunsmith Lib and no AMR still gets every fusion ability.

## Why enchantment compatibility exists

- Enchantments on saved items can become stale when the game reloads its data, such as after a `/reload` or a script change.
- The next inventory sync can then disconnect the client, or saving can fail with a registry error.
- This is registry hygiene, not a bug in any one mod.

- `tacz_enchant_compat.js` is the general guard. It detects broken enchantment references and repairs them while preserving every enchantment and level exactly. It runs on login, after a reload, and on a short timer.
- `tacz_amr_compat.js` is the faster AMR-focused pass. It repairs a gun when its stack changes and also runs on login, reload, and a short fallback interval. It only touches TaCZ guns carrying AMR enchantments.
- Removing `tacz_amr_compat.js` leaves `tacz_enchant_compat.js` as the slower fallback; removing both returns the raw platform behavior.

## AMR integration notes

- Gun+gun fusion merges donor enchantments and clamps them to the configured maximum, using Apotheosis's per-enchantment cap when Apothic Enchanting is present. See [Kitbashing](kitbashing.md#enchantment-merge).
- Mob drops exclude a caliber when every carried gun of it has **Projection Magic** (`projectionMagicWeight`, default `0.0` excludes; above `0` keeps it at that weight multiplier). A second gun of the same caliber without Projection Magic keeps it in the pool.
- Confluence's fletching-table menu is detected through `compat.fletchingTableMenuMods`, so Ammo Fusion switches to sneak + right-click; see [Ammo Fusion](ammo-fusion.md#interaction).

## Configuration surface

- `tacz_enchant_compat.js`: `enabled`, `repairTickInterval`, `debug`.
- `tacz_amr_compat.js`: `enabled`, `amrNamespace`, `gunItems`, `sweepIntervalTicks`, `verbose`, `debug`.
- `tacz_ali_compat.js`: `enabled`, `expectedFamilies`, `requireModifier`, `requireTable`, `debug`.

## Integration notes

- Pin TaCZ (and AMR, if used) versions and test before release.
- `tacz_amr_compat.js` only helps with AMR's enchantment support; without AMR the module is inert.
- Never hot-reload scripts into a live world while enchanted items are loaded; install with the world closed and restart.
- See [Good to Know](../good-to-know.md) for common questions.
