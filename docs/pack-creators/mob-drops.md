# Mob ammo drops for pack creators

File: `tacz_mob_ammo_drops.js`

Adds ammo drops on hostile mob death for calibers carried by the player. Requires the KB Helper companion mod like every shipped addon script.

- Its own module; no config dependency on kitbash/wildcard/ammo fusion.
- Drops favor hotbar calibers heavily.
- Drops scale with how low each caliber is.
- Never hands out placeholder or device-only "ammo." Fuel-fed blaster ammo drops as a single item per successful drop.

Full key-by-key defaults: [Configuration Reference](config-reference.md#mob-ammo-drops).

## Main configuration

| Key | Default | Meaning |
|---|---:|---|
| `dropChance` | `0.20` | Base chance per kill; the caliber choice is weighted so total income stays anchored |
| `maxDropsPerKill` | `2` | Maximum number of distinct calibers a single kill can supply |
| `minDropRatio` | `0.25` | Backup floor as a share of one magazine |
| `minStackRatio` / `maxStackRatio` | `0.10` / `0.50` | Lower/upper fraction of the drop cap |
| `maxDropMags` | `6.0` | Caps a single drop to N reloads |
| `minSingleShotMaxDrop` | `6` | Upper cap floor for one-round guns |
| `hostileOnly` | `true` | Only monsters drop ammo |
| `scanBackpacksAndCurios` | `true` | Counts stored guns and reserves |
| `heldGunWeightMultiplier` | `4.0` | Hotbar-gun weighting while not overstocked |
| `heldStockedWeightMultiplier` | `1.5` | Reduced hotbar weighting once that caliber is well stocked |
| `hotbarPriority` | `2.0` | Additional hotbar multiplier; combined with the held multiplier this is **8×** (not stocked) or **3×** (stocked). `1.0` removes this extra factor |
| `loadedMagazineCredit` | `0.5` | Fraction of a full magazine that currently-loaded rounds count as reserve (`0` = ignore, `1` = full) |
| `lowReserveMags` / `lowReserveWeightMultiplier` | `2.0` / `3.0` | Boosts low-reserve calibers |
| `stockedReserveMags` / `stockedReserveStacks` / `stockedWeightMultiplier` | `12.0` / `1.5` / `0.2` | Deprioritizes stocked calibers |
| `selfSustainingWeight` | `0.0` | Excludes self-sustaining (infinite-reload) calibers by default |
| `projectionMagicWeight` | `0.0` | Excludes a caliber only when every carried gun of it has **Apotheosis: Modern Ragnarok (AMR)** Projection Magic. `>0` keeps it at that multiplier |
| `infiniteReloadAsSelfSustaining` | `true` | Treats infinite reload as self-sustaining |
| `generalPoolFallback` | `false` | Non-gun kills (melee/spell/fist) roll a general caliber pool; off by default so kills without a carried gun cannot become an ammo source |
| `craftCostBalancer` | `true` | Dampens drops for expensive-to-craft calibers so crafting stays relevant |
| `craftCostReference` | `2.0` | Per-round craft value treated as "normal" (full rate at or below this) |
| `craftCostFloor` | `0.15` | Minimum multiplier for the most expensive calibers |
| `nonRoundMagToStackRatio` | `10` | A caliber is treated as magazine-count (non-round) if its magazine is at least this multiple of its stack size |
| `debug` | `false` | Logs the per-kill decision (tally, factor, roll) to the server log |

## Behavior

- Uses the calibers of guns carried anywhere in the player inventory, vanilla shulkers, supported carried containers, and (when Curios is installed) worn Curios slots.
- **Excludes non-firearm calibers automatically, with no id lists:** only calibers used by real firearms are eligible. Device/throwable-only calibers and magazine-count curios are skipped.
- **Craft-cost awareness:** the drop rate is reduced for expensive-to-craft calibers, including boss-gated materials, blueprints/templates, and tiered recipes. Recipe cost affects how often a caliber is chosen, not the drop size.
- Excludes placeholder and unregistered ammo.
- Counts rounds already loaded in a magazine as partial reserve (`loadedMagazineCredit`).
- Only kills credited to a real player count, so environmental, other-mob, or thorns kills with no player attacker do not drop ammo for the player.
- Native extended-mag capacity is respected when calculating reserve.
- Works across gun packs: calibers are matched by full ammo id, so shared and pack-specific calibers both work.

## Balance guidance

- Keep total income tied to `dropChance`. The per-caliber weighting redistributes which caliber drops without inflating supply.
- `hotbarPriority` and `heldGunWeightMultiplier` stack; set either to `1.0` if the active-loadout lean feels too strong.
- `craftCostBalancer` keeps sniper, anti-materiel, and explosive ammo rarer than common rounds and prices boss-gated rounds (nether star, netherite, beacon) as expensive even when the output count is high. Disable it only if the pack has no ammo crafting to protect.
- Raise `maxDropsPerKill` above `2` only if you want more than two calibers per kill; it raises total income per kill.
- `nonRoundMagToStackRatio` is a safety net for magazine-count weapons. Keep `10` unless a pack has legitimate belts that exceed it.
- Keep `selfSustainingWeight` at `0` to avoid flooding players who already have self-sustaining guns.
- Backpack and Curios scanning uses inventory contents to choose drops but adds scanning cost.

## Integration notes

- Optional: **Curios** for worn-slot gun/reserve scanning, and **Sophisticated Backpacks/Storage** (or another supported carried container) for nested-container scanning. Without them, only the main inventory and vanilla shulkers are scanned.
- No config dependency on wildcard loot or kitbash; every shipped script still requires the matching companion mod contract at startup.
- See [Compatibility](compatibility.md) for module-level details and [Good to Know](../good-to-know.md) for shared ecosystem questions.
- If ammo items fail to appear, check that the gun pack's ammo items and IDs are valid.
