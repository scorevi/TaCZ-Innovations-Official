# Compatibility and Companion Mod for Pack Creators

The **KB Helper companion mod** is a required dependency for v2.0.0+. It is a separate Java project (`tacz_innovations_kbhelper`, contract API v1, latest `0.2.33`) installed in `mods/`. The optional compat modules still ship as small JS bridges alongside the scripts.

Full config defaults: [Configuration Reference](config-reference.md#compatibility-modules-and-diagnostics).

## Required companion mod

- Every shipped script checks for the companion mod and its contract API at startup (build-time parity is verified against `CompanionContract.java`).
- Missing or outdated companion: the central script logs one `REQUIRED DEPENDENCY` error and all shipped scripts register no behavior. Standalone scripts exit silently after the same check.
- The companion works standalone without the script addon: script-only settings categories (`unfusedGuns`, `prefusedGuns`) and the Debug tab are hidden automatically (title-screen scan validates the script's contract constant too), stored values stay preserved, companion-only settings stay editable, one info log plus a screen status note report the state, and Reset Defaults resets only visible catalog entries. The HUD Slot Borders tab stays available for existing tiered items with a note that new tiered items will not be generated.
- The companion's settings screens are responsive with a fixed panel/row/preview/footer layout across tabs. Title-screen server values show saved TOML read-only. Fraction options show percentage hints. Debug > Rebuild Wildcard Loot is single-player/integrated-server only, is consumed even while startup readiness is pending, re-arms readiness, and syncs live companion tier config before rebuilding.
- GitHub bundled archive includes the matching companion jar plus root `INSTALL.txt`. CurseForge publishes the scripts-only archive and companion jar separately (companion marked as a Required Dependency on the addon project. No instruction files inside either CF archive).

## Modules

TaCZ Innovations ships one optional third-party diagnostic module alongside the required companion:

- Each compat module is inert unless its target mod is loaded.
- Each carries no gameplay logic of its own.
- Each can be removed without changing what drops, fuses, or spawns.

| Module | Targets | Responsibility |
|---|---|---|
| `tacz_ali_compat.js` | Advanced Loot Info | Verifies wildcard loot is present for ALI and logs drift. No drop logic. |

- The old v1 `tacz_enchant_compat.js` and `tacz_amr_compat.js` repair scripts were removed. Enchantment stability is owned by the companion mod's serialization-boundary fixes.

> **Abilities are separate.**
>
> - Smart Lock, Explosive Rounds, and Elemental Rounds require **Gunsmith Lib 7.x**, not AMR.
> - **AMR (Apotheosis: Modern Ragnarok)** is an Apotheosis addon that makes TaCZ guns enchantable.
> - A pack with Gunsmith Lib and no AMR still gets every fusion ability.

## AMR integration notes

- Gun+gun fusion merges donor enchantments and clamps them to the configured maximum, using Apotheosis's per-enchantment cap when Apothic Enchanting is present. See [Kitbashing](kitbashing.md#enchantment-merge).
- Mob drops exclude a caliber when every carried gun of it has **Projection Magic** (`projectionMagicWeight`, default `0.0` excludes. Above `0` keeps it at that weight multiplier). A second gun of the same caliber without Projection Magic keeps it in the pool.
- Confluence's fletching-table menu is detected through `compat.fletchingTableMenuMods`, so Ammo Fusion switches to sneak + right-click. See [Ammo Fusion](ammo-fusion.md#interaction).

## Configuration surface

- `tacz_ali_compat.js`: `enabled`, `expectedFamilies`, `requireModifier`, `requireTable`, `debug`.
- Companion server config: `unfusedGuns`, `prefusedGuns`, capacity/magazine/handling caps, and HUD/client options are edited through the companion's in-game settings screens or config files.

## Integration notes

- Pin TaCZ (and AMR, if used) versions and test before release. Supported line is TaCZ 1.2.x LTS.
- The companion is required for the addon. It does not require KubeJS directly and can run standalone.
- Never hot-reload scripts into a live world while enchanted items are loaded. Install with the world closed and restart.
- Do not use `/reload` with enchanted guns loaded. The companion's stability fixes protect save/sync boundaries, but a full restart is always safer.
- See [Good to Know](../good-to-know.md) for common questions.
