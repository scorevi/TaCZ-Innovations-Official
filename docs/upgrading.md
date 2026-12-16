# Upgrading to v1.0.0

Back up the world before upgrading. The addon migrates item data, but it cannot move script files for you.

## Supported paths

| From | Status |
|---|---|
| `v0.9.2.2-beta` | **Primary supported path** |
| `v0.9.x` | Supported, best-effort |
| `v0.8.x` | Supported, best-effort |
| `v0.7.x` | Best-effort. Older cache and tooltip formats are rebuilt |
| `v0.6.x` | **Not guaranteed**. No reliable migration baseline |

If you are on `v0.6.x`, upgrade through `v0.8`/`v0.9` first, or start a fresh world. Test on a copy and report the exact item if something fails.

## Flat install to pack folder

Versions up to `v0.9.2.2-beta` used root-level scripts. v1.0.0 uses the `[TaCZ Innovations]/` folder.

1. Close the world and the game.
2. Back up the world and the current `kubejs/server_scripts/` directory.
3. Remove these old root-level files:
   - `tacz_kitbash_fusion.js`
   - `tacz_wildcard_loot.js`
   - `tacz_mob_ammo_drops.js`
   - `tacz_ammo_fusion.js`
   - `tacz_ali_compat.js`
   - `tacz_enchant_compat.js`
   - `tacz_amr_compat.js`
4. Copy the new `[TaCZ Innovations]/` folder into `kubejs/server_scripts/`.
5. Do not keep both the old flat files and the new folder. KubeJS will load both and register duplicate handlers.
6. Start the game with the world closed, then rejoin.

## What migrates automatically

- Existing guns and attachments in inventories, chests, and containers.
- Fusion count, cap, catalysts, welded parts, donor data, and composite layers.
- Legacy `[KB]` tooltip and names: restyled once when the item is moved or the inventory updates.
- Enchanted and AMR guns: enchantment compatibility is repaired automatically.
- Wildcard cache/data: Stale caches rebuild. Old caches are read once or replaced.

No world reset is required.

## Important

- Do not run `/reload` while enchanted guns are loaded. Install with the world closed and restart.
- If you use the old flat layout, removing the old TACZ scripts is mandatory.
- `TaczCharm` adds a `CHARM` slot that is not part of the kitbash six-slot transfer.
- `TaCZ Fixes` from its GitHub repo requires the separate `tacz_charms` mod. TaczCharm is not that dependency.
- Multiplayer/dedicated servers are not supported in v1.0.0.

## Verify after upgrading

- Load a legacy fused gun and open its tooltip. The tooltip should restyle once without duplicates.
- Fuse a legacy enchanted gun with the donor that previously caused a disconnect.
- Save, quit, rejoin, and move a legacy gun through a chest/container.
- Check `latest.log` for:
  - no container-sync errors
  - no enchantment-reference errors
  - no registry errors
- Check that wildcard loot still generates and the cache is rebuilt.

Related: [Compatibility modules](players/compatibility.md) and [Good to know](good-to-know.md).
