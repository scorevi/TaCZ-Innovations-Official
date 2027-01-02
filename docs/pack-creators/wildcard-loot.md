# Wildcard Loot for Pack Creators

File: `tacz_core.js` (compiled runtime).

Full key-by-key defaults: [Configuration Reference](config-reference.md#wildcard-loot).

## What it does

- Injects randomized TaCZ guns, attachments, spare ammo, loose attachments, and rare Jury-Rigged parts into structure container loot tables using KubeJS data generation.
- No LootJS dependency.
- Requires the KB Helper companion mod for the addon, tier stamping, and live container injection.

## Main configuration

| Key | Default | Meaning |
|---|---:|---|
| `wildcard.chestDropChance` | `0.10` | Chance per container loot-table generation. `0` disables all wildcard loot |
| `wildcard.attachmentPoolChance` | `0.5` | Chance for one loose attachment inside the container gate (`0` disables). Requires `chestDropChance > 0` |
| `wildcard.rareAttachmentWeight` | `0.025` | Relative weight for built-in/uncraftable attachments in the loose pool (`1` = craftable. `0` removes them) |
| `wildcard.gunTypeWeights` | pistol `12`, SMG `10`, shotgun `8`, rifle `6`, DMR `4`, sniper `3`, MG `2`, RPG `1` | Category weights |
| `wildcard.attachmentCountChances` | `0:50, 1:20, 2:15, 3:7.5, 4:5, 5:2, 6:0.5` | Attachment count distribution before clamping to slots |
| `wildcard.slotWeights` | scope `15`, muzzle `10`, grip `8`, stock `6`, laser `4`, extended mag `2` | Loose-attachment slot preference |
| `wildcard.allowOffSpecAttachments` / `lockOffSpecAttachments` | `true` / `true` | Jury-Rigged parts enabled and locked |
| `wildcard.offSpecChancePerSlot` | `0.20` | Chance a rolled filled slot uses an off-spec part |
| `wildcard.offSpecSuffix` | `' (Jury-Rigged)'` | Gold name suffix applied once to generated off-spec gun names |
| `wildcard.includeNonGunEquipment` / `nonGunDropChance` / `nonGunWeight` / `nonGunIdDenylist` | `true` / `0.05` / `3` / `[]` | Small non-gun equipment bonus pool inside the gate |
| `wildcard.minMagazines` / `maxMagazines` / `maxAmmoStacks` | `1` / `2` / `1` | Spare magazines and ammo stack caps |
| `wildcard.lootTablePathFilters` | chest/barrel/crate/shulker prefixes | Eligible table paths (fallback when companion scanning is unavailable) |
| `wildcard.scanStructureLootTables` | `true` | Auto-detect container tables inside structure templates even without container path prefixes |
| `wildcard.excludeUntranslatedAttachments` / `excludeMissingTextureAttachments` / `excludeStatlessAttachments` | `true` / `true` / `true` | Opt-out exclusions for untranslated names, missing client slot icons, or attachments with no numeric stat attributes. Hidden attachments always excluded |
| `wildcard.writeDataPackToDisk` | `'auto'` | Writes generated loot files to `kubejs/data`. `'auto'` = when Advanced Loot Info is installed |
| `wildcard.autoReloadForLateGunPacks` / `maxAutoReloadAttempts` | `true` / `1` | Bounded offline startup reload when gun packs load late |
| `wildcard.reloadFirstWorldOnce` / `firstWorldReloadDelayTicks` | `true` / `60` | One-time live reload fallback when live companion injection is unavailable |

- `wildcard.excludedLootTables`: fishing, bartering, archaeology, villager gifts, and other special tables.

Gun-tier settings (`unfusedGuns` / `prefusedGuns`, including chance, prefixes, caps, and bonus ranges) live in the required companion's server config and are read live. KubeJS mirrors them in `tiers.unfusedGuns` / `tiers.prefusedGuns` for fallback and docs. Attachment tier settings (`tiers.attachments.*`) live in the script config.

### Gun tiers (UF/PF)

- **UF (Unfused):** default bonus `2–5%` of each gun's own base stat. Marker `UF-...`.
- **PF (Pre-Fused):** default chance `1.5%`. Bonus `6–12%`. Starts at fusion level `1`/cap `3`, cap up to `7` with dragon heads. Always carries attachments.

### Attachment tiers and loose attachment pool

- The standalone pool can add one loose attachment alongside a wildcard gun inside the same roll.
- Craftable attachments have weight `1`. Built-in/uncraftable attachments use `rareAttachmentWeight` (`0` removes them).
- Tiered attachments stamp as **A-UF** by default (bonus `5–10%`. marker `A-UF-...`). A rare roll (default `1.5%`) becomes **A-PF** (Bonus `20–35%`. Marker `A-PF-...`. Base cap `2`, max `4`, two dragon-head upgrades).
- Attachments with no numeric modifiers are excluded from wildcard loot by default (`excludeStatlessAttachments`).

## Odds

- The 10% gate is per matching container generation.
- When it passes, the gun pool is rolled by type weight.
- The attachment count is rolled from `0-6` and clamped to the gun's editable slots. Rolls above the slot cap collapse into the maximum.

Universal slot-cap fold table (share of that gun's rolls, multiplied by 10% for the per-container chance):

| Max editable slots | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 | 100% | — | — | — | — | — | — |
| 1 | 50% | 50% | — | — | — | — | — |
| 2 | 50% | 20% | 30% | — | — | — | — |
| 3 | 50% | 20% | 15% | 15% | — | — | — |
| 4 | 50% | 20% | 15% | 7.5% | 7.5% | — | — |
| 5 | 50% | 20% | 15% | 7.5% | 5% | 2.5% | — |
| 6 | 50% | 20% | 15% | 7.5% | 5% | 2% | 0.5% |

- Each filled slot has an independent `offSpecChancePerSlot` (0.20) chance to use an off-spec part.
- With every slot eligible, the chance of at least one off-spec part is 20% for 1 slot, 36% for 2, 48.8% for 3, 59.0% for 4, 67.2% for 5, and 73.8% for 6.
- **Loose attachment roll:** inside the same gate, `attachmentPoolChance` (default 50%) independently rolls one loose attachment, so its overall rate is `0.10 × 0.50 = 5%` of eligible containers. It never appears without a wildcard gun.
- Adding more gun packs makes each specific model rarer without changing the overall 10% gate.

## Adding modded containers

- Add the common loot-table path prefix to `lootTablePathFilters`, for example another `chests/` or `crates/` namespace.
- The script filters by path rather than hardcoded table IDs. Structure-template scanning also auto-detects referenced container tables, and the companion injects containers dynamically.

## Advanced Loot Info compatibility

- Keep `writeDataPackToDisk: 'auto'` on packs with Advanced Loot Info so generated loot is available to ALI.
- Set `writeDataPackToDisk: false` to keep output in the virtual data pack only.
- The separate `tacz_ali_compat.js` module only checks the ALI integration and logs drift. It holds no drop logic.

## Balance guidance

- Keep `chestDropChance` low for exploration packs. The `0.10` default keeps gunsmith crafting the primary path to gear. `0.05–0.15` is a sensible range.
- Raise attachment counts for military/loot-heavy packs, but keep fully kitted guns rare.
- Keep `attachmentPoolChance` at `0.5` or lower so loose attachments feel like a bonus rather than the main source.
- Set `rareAttachmentWeight` to `0` if you want crafted-only attachments in the loose pool.
- Off-spec parts are thematic. Lower `offSpecChancePerSlot` if they should be trophies. They only roll into slots the gun can actually mount. Native/integral attachments are never used.
- Use `excludedLootTables` to keep special progression containers clean.
- The script is independent of fusion. It stamps tiered loot and attachments but does not generate leveled fused guns or abilities.

## Cache and reload

- Late-loading TaCZ packs can trigger an automatic startup reload. A healthy launch does not reload. Set `autoReloadForLateGunPacks: false` to manage reloads manually.
- On a fresh install or when gun packs, config, tier settings, or loot tables change, the cache rebuilds automatically. The required companion injects containers live so the current session is ready immediately. Legacy first-world reload fallback remains available if live injection is unavailable.
- Avoid `/reload` with enchanted guns loaded. close the world and restart instead.
- Delete `kubejs/config/tacz_wildcard_loot_cache.json` to force a full regeneration. Set `debug: true` for diagnostic logging.
- If no guns appear, confirm TaCZ gun data is loaded, the companion mod is present and matching, then check path filters and `latest.log` for errors.
- Shared loot questions (Luck/Looting, container rolls, ALI odds) are covered in [Good to Know](../good-to-know.md).
