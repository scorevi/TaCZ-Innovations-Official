# Upgrading to v2.1.0

Back up the world before upgrading. The addon migrates item data, but it cannot move script files for you.

## Supported paths

| From | Status |
|---|---|
| `v2.0.x` | **Direct update**. Replace scripts and companion, keep your world |
| `v1.0.0` | **Primary supported path** |
| `v0.9.x` | Supported, best-effort |
| `v0.8.x` | Supported, best-effort |
| `v0.7.x` | Best-effort. Older cache and tooltip formats are rebuilt |
| `v0.6.x` | **Not guaranteed**. No reliable migration baseline |

If you are on `v0.6.x`, upgrade through `v0.8`/`v0.9` first, or start a fresh world. Test on a copy and report the exact item if something fails.

## Clean script-folder upgrade

Versions up to `v0.9.2.2-beta` used root-level scripts. v1.0.0 used the `[TaCZ Innovations]/` folder with separate kitbash/wildcard/compat scripts. v2.0.0 replaces them with a consolidated `tacz_core.js` and removes the old enchantment-repair compat modules.

1. Close the world and the game.
2. Back up the world and the current `kubejs/server_scripts/` directory.
3. Remove the old scripts completely:
   - **From v1.0.0:** delete the entire old `[TaCZ Innovations]/` folder. Do not merge over it, old `tacz_kitbash_fusion.js`, `tacz_wildcard_loot.js`, `tacz_compats/tacz_enchant_compat.js`, and `tacz_compats/tacz_amr_compat.js` must not remain.
   - **From pre-v1 flat installs:** remove these old root-level files:
     - `tacz_kitbash_fusion.js`
     - `tacz_wildcard_loot.js`
     - `tacz_mob_ammo_drops.js`
     - `tacz_ammo_fusion.js`
     - `tacz_ali_compat.js`
     - `tacz_enchant_compat.js`
     - `tacz_amr_compat.js`
4. Copy the new `[TaCZ Innovations]/` folder into `kubejs/server_scripts/`. Its main script is now `tacz_core.js`.
5. Install the **required** companion mod: place the matching `tacz_innovations_kbhelper-0.2.33.jar` (or newer with contract API v1) into your instance's `mods/` folder. v1.0.0 did not use a companion. Install it before rejoining. Keep only one companion jar.
6. Copy your customized `CONFIG` values from the old v1 kitbash/wildcard scripts into the new config blocks in `tacz_core.js` (and the standalone mob/ammo scripts). Settings are not migrated automatically.
7. Do not keep both the old files and the new folder. KubeJS will load both and register duplicate handlers.
8. Start the game, then load the world.

## Updating from v2.0.x

1. Close the world and the game.
2. Back up the world.
3. Replace the `[TaCZ Innovations]/` folder in `kubejs/server_scripts/` with the new one.
4. Update the companion jar in `mods/` to `tacz_innovations_kbhelper-0.2.33.jar` (or newer with contract API v1). Keep only one companion jar.
5. Start the game, then load the world. No world reset is needed.

- Existing composites keep working and convert to the combined stat block on their next fusion, weld, or upgrade. Until then they still show `Layers: <count>`.
- Layer-limit settings (`attachmentFusion.maxLayers`, `tiers.attachments.*.maxLayers`) are deprecated and no longer limit new composites.
- The wildcard loot cache rebuilds automatically on first launch after updating.
- New composite and Smart Lock settings are filled in from defaults.

## What migrates automatically

- Existing guns and attachments in inventories, chests, and containers.
- Fusion count, cap, catalysts, welded parts, donor data, composites (old layer-based composites convert on their next fusion, weld, or upgrade), and abilities.
- Smart Lock modes: existing guns that were still in `aim` make their one-time `aim` → `nearest` roll when they next reach the mode level (or on their next fusion/weld if already past it). A decided mode is never changed.
- Legacy `[KB]` tooltips and names: restyled once when the item is moved or the inventory updates.
- Build history and inspect records: old items migrate on first interaction. Pre-tier attachments behave as unmarked.
- Enchanted and AMR guns: the companion's serialization-boundary fixes protect stale references during save/sync. The old KubeJS repair scripts are removed.
- Wildcard cache/data: stale caches rebuild. Old caches are read once or replaced.

No world reset is required. Existing items do not receive new companion capacity/handling data retroactively. Those bonuses roll on the next fusion.

## Important

- The companion mod is **required**. On CurseForge the addon script archive (`[TaCZ Innovations] <v> - Scripts.zip`) and companion package (`[TaCZ Innovations] <v> - Companion.zip` / companion jar) are separate downloads with the companion marked as a required dependency. GitHub official releases provide `[TaCZ Innovations] <v> - Bundled.zip` with the matching companion jar and `INSTALL.txt`.
- Do not run `/reload` while enchanted guns are loaded. Install with the world closed and restart.
- Removing the old scripts is mandatory. Leaving v1 compat scripts behind reintroduces removed workarounds and duplicate handlers.
- `TaczCharm` adds a `CHARM` slot that is not part of the kitbash six-slot transfer.
- Multiplayer/dedicated servers are not supported in the current version.

## Verify after upgrading

- Load a legacy fused gun and open its tooltip. It should restyle once without duplicates, and the anvil build record should show history.
- Fuse a legacy enchanted gun with a donor, save, quit, rejoin, and move it through a chest/container.
- Open a fresh chest and confirm tiered UF/PF and A-UF/A-PF loot appears and blocked donor pairs show the anvil hint.
- Fuse a composite with an identical copy and confirm the fusion is refused with a short hint instead of consuming both items.
- Check `latest.log` for:
  - companion contract API startup line and no `REQUIRED DEPENDENCY` error
  - no container-sync / enchantment-reference / registry errors
  - no duplicate-handler or removed-v1-file errors
- Verify none of the removed v1 files (`tacz_kitbash_fusion.js`, `tacz_wildcard_loot.js`, old enchantment compat scripts) remain.

Related: [Compatibility and Companion Mod](players/compatibility.md) and [Good to know](good-to-know.md).
