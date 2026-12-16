# Mob Ammo Drops for Pack Creators

File: `tacz_mob_ammo_drops.js`

Each hostile kill credited to a player has a fixed **20%** chance to drop 10%-50% of a size ceiling for one carried caliber, weighted toward low reserves and hotbar guns.

Full key-by-key defaults: [Configuration Reference](config-reference.md#mob-ammo-drops).

## What it does

Adds ammo drops on hostile mob death for calibers carried by the player. It is independent of the kitbash module. Drops favor hotbar calibers heavily, scale with how low each caliber is, and never hand out placeholder or device-only "ammo." Guns anywhere in the inventory count while a caliber on the hotbar gets `heldGunWeightMultiplier 4× × hotbarPriority 2×` = **8×** while not stocked, and **3×** when stocked.

## Main configuration

| Key | Default | Meaning |
|---|---:|---|
| `dropChance` | `0.20` | Base chance per kill that is spread across the carried pool so total income stays anchored |
| `maxDropsPerKill` | `2` | Maximum number of distinct calibers a single kill can supply |
| `minDropRatio` | `0.25` | Minimum fraction of magazine size |
| `minStackRatio` / `maxStackRatio` | `0.10` / `0.50` | Lower/upper fraction of the drop cap |
| `maxDropMags` | `6.0` | Caps a single drop to N reloads |
| `minSingleShotMaxDrop` | `6` | Upper cap floor for one-round guns |
| `hostileOnly` | `true` | Only monsters drop ammo |
| `scanBackpacksAndCurios` | `true` | Counts stored guns and reserves |
| `heldGunWeightMultiplier` | `4.0` | Hotbar-gun weighting while not overstocked (the script applies it to any hotbar gun) |
| `heldStockedWeightMultiplier` | `1.5` | Reduced hotbar weighting once that caliber is well stocked |
| `hotbarPriority` | `2.0` | Additional hotbar multiplier, combined with the held multiplier this is **8×** (not stocked) or **3×** (stocked). `1.0` removes this extra factor |
| `loadedMagazineCredit` | `0.5` | Fraction of a full magazine that currently-loaded rounds count as reserve (`0` = ignore, `1` = full) |
| `lowReserveMags` / `lowReserveWeightMultiplier` | `2.0` / `3.0` | Boosts low-reserve calibers |
| `stockedReserveMags` / `stockedReserveStacks` / `stockedWeightMultiplier` | `12.0` / `1.5` / `0.2` | Deprioritizes stocked calibers |
| `selfSustainingWeight` | `0.0` | Excludes self-sustaining (infinite-reload) calibers by default |
| `projectionMagicWeight` | `0.0` | Excludes a caliber only when every carried gun of it has **Apotheosis: Modern Ragnarok (AMR)** Projection Magic. `>0` keeps it at that multiplier |
| `infiniteReloadAsSelfSustaining` | `true` | Treats infinite reload as self-sustaining |
| `generalPoolFallback` | `false` | Non-gun kills (melee/spell/fist) roll a general caliber pool and is turned off by default so kills without a carried gun cannot become an ammo source |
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

## Good to know

- `dropChance` is the **only** kill-level gate, it is fixed at 20% by default and does not scale with Luck or Looting.
- The kill weapon does not affect ammo. A Looting sword on the final hit cannot multiply the drop.
- Drop size is **10%-50% of the ceiling**, where the ceiling is `min(ammo stack limit, maxAmmo × maxDropMags)` with a `minSingleShotMaxDrop` floor. Recipe cost changes **which caliber is chosen**, not the stack size.
- Hotbar is a weighting factor, not a requirement. `heldGunWeightMultiplier` (4.0) and `hotbarPriority` (2.0) both apply to hotbar guns: **8×** total while not stocked, **3×** when stocked. Set either to `1.0` to reduce the preference.
- `heldGunWeightMultiplier` (4.0) applies while a gun of that caliber is in the hotbar and the caliber is not overstocked, it drops to `heldStockedWeightMultiplier` (1.5) when stocked.
- `generalPoolFallback` is off by default, so kills without a carried gun do not create ammo from nothing.

## Balance guidance

- Keep total income tied to `dropChance`. The per-caliber split redistributes which caliber drops without inflating supply.
- `hotbarPriority` is an additional `2.0` on top of the `4.0` hotbar weighting, so the combined preference is **8×** (or **3×** when stocked). That is a strong active-loadout lean. Set either multiplier to `1.0` for a weaker preference.
- `craftCostBalancer` keeps sniper, anti-materiel, and explosive ammo (roughly 0.25× and 0.15× by default) rarer than common rounds, and prices boss-gated rounds (nether star, netherite, beacon) as expensive even when the output count is high. Disable it only if the pack has no ammo crafting to protect.
- Raise `maxDropsPerKill` above `2` only if you want more than two calibers per kill and it also raises total income per kill.
- `nonRoundMagToStackRatio` is a safety net for magazine-count weapons. Keep `10` unless a pack has legitimate belts that exceed it.
- Keep `selfSustainingWeight` at `0` to avoid flooding players who already have self-sustaining guns.
- Backpack/Curios scanning makes drops feel smart but increases scanning cost.

## Integration notes

- Optional: **Curios** for worn-slot gun/reserve scanning, and **Sophisticated Backpacks/Storage** (or another supported carried container) for nested-container scanning. Without them, only the main inventory and vanilla shulkers are scanned.
- No config dependency on wildcard loot or kitbash.
- Placeholder and device-only ammo are excluded automatically, so no per-pack id list is needed when adding new gun packs.
- If ammo items fail to appear, check that the gun pack's ammo items and IDs are valid.
- Set `debug: true` for per-kill decision logging in `latest.log`.
