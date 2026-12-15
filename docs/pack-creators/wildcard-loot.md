# Wildcard Loot for Pack Creators

File: `tacz_wildcard_loot.js`

**The one-sentence rule:** each matching container generation has a fixed **10%** chance to include a wildcard gun, then the gun is picked by type weight and its attachment count is rolled and clamped to its editable slots.

Full key-by-key defaults: [Configuration Reference](config-reference.md#wildcard-loot).

## What it does

Injects randomized TaCZ guns, attachments, spare ammo, and rare Jury-Rigged parts into structure container loot tables using KubeJS data generation. No LootJS dependency.

## Main configuration

| Key | Default | Meaning |
|---|---:|---|
| `chestDropChance` | `0.10` | Chance per container loot-table generation |
| `lootTablePathFilters` | chest/barrel/crate/shulker prefixes | Paths eligible for injection |
| `autoReloadForLateGunPacks` | `true` | Retry after TaCZ gun packs load after data generation |
| `maxAutoReloadAttempts` | `1` | Reload budget per launch; only runs while no player is connected |
| `startupPollIntervalTicks` | `20` | Wait between startup readiness checks |
| `startupReloadDelayTicks` | `20` | Delay before an automatic reload after a failed check |
| `reloadFirstWorldOnce` | `true` | One-time reload when a fresh world first loads with a stale cache |
| `firstWorldReloadDelayTicks` | `60` | Delay before the one-time first-world reload |
| `minMagazines` / `maxMagazines` | `1` / `2` | Spare magazines per gun |
| `maxAmmoStacks` | `1` | Caps chest slots used by ammo |
| `allowOffSpecAttachments` | `true` | Allows rare off-whitelist parts |
| `lockOffSpecAttachments` | `true` | Keeps Jury-Rigged parts locked to their gun |
| `offSpecChancePerSlot` | `0.20` | Chance a rolled slot uses an off-spec part |
| `offSpecSuffix` | `' (Jury-Rigged)'` | Gold name suffix applied once to generated off-spec gun names |
| `nonGunDropChance` | `0.05` | Chance a chest also rolls a non-gun equipment item inside the 10% gate |
| `nonGunWeight` | `3` | Relative weight of each non-gun item in the bonus pool |
| `scaleGunWeightByTier` | `true` | Applies category weights |
| `defaultGunTypeWeight` | `5` | Fallback for unknown gun categories |
| `writeDataPackToDisk` | `'auto'` | Write generated loot files to `kubejs/data`; `'auto'` = when Advanced Loot Info is installed |

Supporting tables:

- `gunTypeWeights`: pistol `12`, SMG `10`, shotgun `8`, rifle `6`, DMR `4`, sniper `3`, MG `2`, RPG `1`
- `attachmentCountChances`: `0` `71.5%`, `1` `12.5%`, `2` `7.0%`, `3` `4.5%`, `4` `2.5%`, `5` `1.5%`, `6` `0.5%`
- `slotWeights`: scope `10`, muzzle `8`, grip `6`, stock `6`, laser `4`, extended mag `2`
- `excludedLootTables`: fishing, bartering, archaeology, villager gifts, and other special tables

## Odds

The 10% gate is per matching container generation. When it passes, the gun pool is rolled by type weight, then the attachment count is rolled from `0–6` and clamped to the gun's editable slots. Rolls above the slot cap collapse into the maximum.

Universal slot-cap fold table (share of that gun's rolls; multiply by 10% for the per-container chance):

| Max editable slots | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 | 100% | — | — | — | — | — | — |
| 1 | 71.5% | 28.5% | — | — | — | — | — |
| 2 | 71.5% | 12.5% | 16.0% | — | — | — | — |
| 3 | 71.5% | 12.5% | 7.0% | 9.0% | — | — | — |
| 4 | 71.5% | 12.5% | 7.0% | 4.5% | 4.5% | — | — |
| 5 | 71.5% | 12.5% | 7.0% | 4.5% | 2.5% | 2.0% | — |
| 6 | 71.5% | 12.5% | 7.0% | 4.5% | 2.5% | 1.5% | 0.5% |

Each filled slot has an independent `offSpecChancePerSlot` (0.20) chance to use an off-spec part, so with every slot eligible the chance of at least one off-spec part is 20% for 1 slot, 36% for 2, 48.8% for 3, 59.0% for 4, 67.2% for 5, and 73.8% for 6. More installed guns makes each specific model rarer without changing the overall 10% gate.

## Adding modded containers

Add the common loot-table path prefix to `lootTablePathFilters`, for example another `chests/` or `crates/` namespace. The script filters by path, not by hardcoded table IDs.

## Advanced Loot Info compatibility

Keep `writeDataPackToDisk: 'auto'` on packs with Advanced Loot Info so generated loot is available to ALI. Set `writeDataPackToDisk: false` to keep output in the virtual data pack only. The separate `tacz_ali_compat.js` module only checks the ALI integration and logs drift; it holds no drop logic.

## Balance guidance

- Keep `chestDropChance` low for exploration packs; the `0.10` default deliberately keeps gunsmith crafting the primary path to gear. `0.05–0.15` is a sensible range.
- Raise attachment counts for military/loot-heavy packs, but keep fully kitted guns rare.
- Off-spec parts are thematic; lower `offSpecChancePerSlot` if they should be trophies.
- Off-spec parts only roll into slots the gun can actually mount; native/integral attachments are never used as Jury-Rigged parts.
- Use `excludedLootTables` to keep special progression containers clean.
- The script is independent of fusion; it does not generate leveled fused guns or abilities.

## Good to know

- The 10% gate, the 5% non-gun equipment chance inside it, and the 20% mob ammo check are fixed; Luck and Looting do not scale them.
- A single container generation is one gate. A double chest whose halves generate separately gets two gates (about 19% for at least one). Lootr rolls independently per player on first open.
- Loot is rolled when a container is first opened; previously opened containers do not change.
- Late-loading TaCZ packs can trigger an automatic startup reload; a healthy launch does not reload. Set `autoReloadForLateGunPacks: false` to manage reloads manually.
- On a fresh install or when gun packs/config/loot tables change, the cache rebuilds automatically and may schedule the one-time first-world reload. Disable `reloadFirstWorldOnce` if a live reload mid-session is undesirable.
- Delete `kubejs/config/tacz_wildcard_loot_cache.json` to force a full regeneration.
- Set `debug: true` for wildcard diagnostic logging.
- If no guns appear, confirm TaCZ gun data is loaded and check the path filters and `latest.log` for errors.
