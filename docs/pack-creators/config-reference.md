# Configuration Reference

Every editable `CONFIG` value shipped with TaCZ Innovations.

- Defaults are the values in the v2.1.0 release build.
- Paths use dots for nested objects.
- Kitbashing, wildcard loot, loot tiers, and abilities are configured in the `CONFIG` block in `tacz_core.js`. The standalone modules keep their own config blocks (`tacz_mob_ammo_drops.js`, `tacz_ammo_fusion.js`, `tacz_compats/tacz_ali_compat.js`).
- The required **KB Helper companion mod** (`tacz_innovations_kbhelper`, contract API v1, latest `0.2.33`) owns gun-tier settings (`unfusedGuns` / `prefusedGuns`) and capacity/handling/magazine caps through its own server settings screen/config file. Those values are read live and mirrored for fallback. Missing/outdated companion disables the scripts with one clear log error.

> **Note:** `writeDataPackToDisk` and the wildcard cache are advanced options. Leave them at their defaults unless you are diagnosing ALI or a dedicated-server data-pack issue. The companion's Debug > Rebuild Wildcard Loot tool is single-player/integrated-server only.

## Kitbashing

Where: the `CONFIG` block in `tacz_core.js`.

### Top-level

| Key | Default | Meaning |
|---|---|---:|
| `enabled` | `true` | Master switch. |
| `serialSalt` | `'tacz_kitbash_v1'` | Salt used in generated serial numbers. |
| `lorePrefix` | `'[KB] '` | Prefix for the generated tooltip block. |
| `maxLoreLines` | `20` | Tooltip line cap. Ability and hint lines are kept when trimming. |
| `loreDetail` | `'compact'` | Compact summary or `full` detailed breakdown. |
| `loreVersion` | `14` | Tooltip format version. |
| `migrateLegacyNames` | `true` | Migrates old kitbash names. |
| `migrateLegacyLore` | `true` | Migrates old `[KB]` lore. |
| `allowFusionOnEmptyName` | `true` | Allows fusing items with no custom name. |
| `allowHiddenAttachments` | `false` | Allows hidden/internal attachment entries. |
| `hitContextTtlTicks` | `400` | Lifetime of a hit context for ability handling. |
| `maxContextsPerGun` | `4` | Per-gun hit-context cap. |
| `donorHistoryLimit` | `8` | Stored donor records per gun. |
| `apFallbackDamageShare` | `0.50` | Armor-pierce fallback damage share. |
| `damageSample` | `'first'` | Damage sample mode. |
| `extraSlotDataKeys` | `[]` | Extra attachment-slot data keys. |
| `previewCacheSize` | `64` | Anvil preview cache entries. |
| `multiplayerGuard` | `true` | Disables kitbash on dedicated servers. |
| `debug` | `false` | Verbose kitbash logging. |

### Build history and inspect

| Key | Default | Meaning |
|---|---:|---|
| `history.enabled` / `history.limit` | `true` / `64` | Build history on/off and max stored events. |
| `history.tooltipLines` / `history.chatPageSize` | `2` / `8` | Recent events in full tooltips. Events per chat page. |
| `history.recursiveDepth` / `history.childEntriesMax` | `1` / `3` | Donor event snapshot depth and cap. |
| `history.compactDeltaTokens` | `3` | Stat tokens shown per event in compact display. |
| `history.inspect.enabled` | `true` | Enable the anvil build-record gesture. |
| `history.inspect.channel` | `'both'` | `actionbar`, `chat`, or `both`. |
| `history.inspect.sneakOnly` / `sneakHoldTicks` | `true` / `8` | Require sneak and hold time to print. |
| `history.inspect.targetBlocks` | anvil blocks | Blocks that trigger inspect (modded anvil wrappers resolved automatically). |
| `history.inspect.liveHint` / `history.inspect.aimDistance` | `true` / `5.0` | Action-bar hint settings. |
| `history.inspect.intervalTicks` / `history.inspect.reassertTicks` | `5` / `20` | Hint check and refresh cadence. |
| `history.inspect.chatCooldownTicks` / `history.inspect.chatMaxLines` | `40` / `60` | Chat cooldown and line cap. |
| `history.inspect.detailLevel` | `'compact'` | Event lines with hover (`compact`) or inline grouped lines (`full`). |

### Gun fusion

| Key | Default | Meaning |
|---|---:|---|
| `gunFusion.statShare` | `0.50` | Fraction of a positive donor stat delta kept. |
| `gunFusion.donorBonusShare` | `0.50` | Fraction of a donor's earned Kitbash bonus (and composite donor baked tier bonus) kept when its base stat is lower than the chassis. |
| `gunFusion.maxChamberReturn` | `0.25` | Absolute chamber-return ceiling. |
| `gunFusion.inheritPierce` | `true` | Inherit donor pierce. |
| `gunFusion.matchedReceiverDamageRatio` | `0.05` | Same-gun fallback damage gain. |
| `gunFusion.matchedReceiverChamberReturn` | `0.03` | Same-gun fallback chamber gain. |
| `gunFusion.allowLevelOnlyFusion` | `true` | Allows cap progression with no transferable stat gain. |
| `gunFusion.donorLevelInheritance` | `0.75` | Fraction of a fused donor's levels inherited. |
| `gunFusion.multiAttachmentTransfer` | `true` | Allows every eligible donor attachment to transfer. |
| `gunFusion.multiAttachmentMinDonorFusionCount` | `10` | Donor **or chassis** fusion count required for multi-attachment transfer. |
| `gunFusion.multiAttachmentChassisGate` | `true` | Allows a sufficiently fused chassis to unlock multi-attachment transfer. |
| `gunFusion.multiAttachmentPartialFallback` | `true` | High-cap guns below 10 transfer a weighted subset instead of only one part. |
| `gunFusion.multiAttachmentLayerWeight` / `multiAttachmentSlotWeights` | `0.25` / slot map | Weighting when trimming a partial transfer (`SCOPE 6, MUZZLE 5, GRIP 4, STOCK 4, LASER 3, EXTENDED_MAG 2`); composite units count as donors + 1. |
| `gunFusion.ejectOverflowAttachments` | `true` | Return overflow/unsupported donor parts when the result is taken. |
| `gunFusion.levelScaledStatCap` | `true` | Scales stat ceilings with fusion level. |
| `gunFusion.curveBaseCapShare` | `0.60` | Early-cap vs overall progress mixture. |
| `gunFusion.statCurveExponent` | `0.70` | Stat growth curve. Below 1 grows faster early. |
| `gunFusion.guaranteedStatShare` | `0.30` | Share of remaining headroom gained per fusion. |
| `gunFusion.immutableStatReductions.*` | reload `0.35`, bolt `0.30`, sprint `0.35`, draw `0.30` | Companion timing reduction caps (`0..0.9`). |

### Smart Lock

| Key | Default | Meaning |
|---|---:|---|
| `smartLock.enabled` | `true` | Enables Smart Lock rolls/behavior. |
| `smartLock.categories` | `['PISTOL','SMG','RIFLE','SHOTGUN','SNIPER','LMG','GENERIC']` | Eligible gun categories. |
| `smartLock.minFusionCount` | `1` | Unlock level. |
| `smartLock.rangeMode` | `'effective'` | Range basis. |
| `smartLock.range` | `48.0` | Base range. |
| `smartLock.rangeRatio` | `1.0` | Range ratio. |
| `smartLock.rangePerFusion` | `0.10` | Range per fusion level. |
| `smartLock.rangePerCatalyst` | `0.05` | Range per catalyst point. |
| `smartLock.minRange` | `6.0` | Minimum range. |
| `smartLock.maxRange` | `256.0` | Maximum range. |
| `smartLock.angleDegrees` | `30.0` | Homing cone. |
| `smartLock.torque` | `90.0` | Turning torque. |
| `smartLock.torqueLerpRate` | `0.5` | Torque smoothing. |
| `smartLock.initialSnap` | `true` | Initial target snap. |
| `smartLock.hostilesOnly` | `true` | Hostile targets only. |
| `smartLock.targetPriority` | `'aim'` | `'aim'` or `'nearest'`. Fallback when a gun has no stored Smart Lock mode; rolled guns carry their own mode. |
| `smartLock.requireLineOfSight` | `true` | Requires line of sight. |
| `smartLock.skipNativeFireControlGunIds` | `['pixel_gun:aam','pixel_gun:armor_s','pixel_gun:camera','pixel_gun:nbr','pixel_gun:opti']` | Guns that already have native fire control. |
| `smartLock.rangeCacheMaxEntries` | `256` | Range cache entry cap. |
| `smartLock.categoryOverrides` | `{}` | Per-category overrides. |
| `smartLock.debug` | `false` | Verbose Smart Lock logging. |

`smartLock.categoryRangeMultipliers`:

```js
{ PISTOL: 0.90, SMG: 1.00, RIFLE: 1.15, SHOTGUN: 0.75, SNIPER: 1.50, LMG: 1.10, GENERIC: 1.00 }
```

`smartLock.modeRoll`:

| Key | Default |
|---|---:|
| `baseNearestChance` | `0.05` |
| `nearestChancePerFusion` | `0.05` |
| `nearestChancePerCatalyst` | `0.03` |
| `nearestMinFusion` | `2` |

```js
modeRoll.categoryNearestMultipliers = { PISTOL: 1.00, SMG: 1.00, RIFLE: 0.80, SHOTGUN: 0.40, SNIPER: 0.60, LMG: 0.50, GENERIC: 1.00 }
```

- Smart Lock guns start in `aim` mode. The first time a gun reaches `nearestMinFusion` (default `2`), the `aim` → `nearest` upgrade is rolled once with chance `baseNearestChance + nearestChancePerFusion × (fusion − 1) + nearestChancePerCatalyst × catalyst points`, scaled by `categoryNearestMultipliers`.
- A success upgrades the gun to `nearest` for good; a miss locks `aim` for good. Later fusions, welds, reloads, and donor guns never change a decided mode.

### Abilities

> **Requires Gunsmith Lib 7.x.** Without it, fusion/welding/composites/catalysts and stats still work, but these ability settings are inert. **AMR (Apotheosis: Modern Ragnarok)** is not required for abilities.

| Key | Default | Meaning |
|---|---:|---|
| `abilities.enabled` | `true` | Enables ability rolls. |
| `abilities.maxActive` | `3` | Maximum active abilities. |
| `abilities.groups` | `{Explosive:'explosive', Elemental:'elemental', SmartLock:'trajectory'}` | Conflict groups. |
| `abilities.rollMode` | `'identity'` | One-shot identity rolls. |
| `abilities.powerScaling.enabled` | `true` | Scales potency with fusion level. |
| `abilities.powerScaling.perLevel` | `0.05` | Potency per level. |
| `abilities.powerScaling.maxMultiplier` | `2.5` | Potency multiplier cap. |

Each ability is decided once when gun fusion or an attachment weld first reaches its unlock level; a miss is permanent for that item.

`abilities.explosive`:

| Key | Default |
|---|---:|
| `enabled` | `true` |
| `minFusionCount` | `15` |
| `baseChance` | `0.35` |
| `chancePerFusion` | `0.10` |
| `chancePerCatalyst` | `0.05` |
| `maxChance` | `0.90` |
| `radiusScale` | `0.50` |
| `damageScale` | `1.50` |
| `knockback` | `true` |
| `destroyBlocks` | `false` |
| `minRadius` | `1.0` |
| `maxRadius` | `8.0` |
| `minDamage` | `1.0` |
| `maxDamage` | `45.0` |
| `donorChance` | `0.35` |

```js
explosive.categoryChanceMultipliers = { PISTOL: 1.00, SMG: 1.00, RIFLE: 1.00, SHOTGUN: 0.50, SNIPER: 0.80, LMG: 0.40, GENERIC: 1.00 }
```

`abilities.explosive.emergent`:

| Key | Default |
|---|---:|
| `enabled` | `true` |
| `minFusionCount` | `15` |
| `minCatalystBonus` | `0` |
| `baseChance` | `0.25` |
| `chancePerFusion` | `0.05` |
| `chancePerCatalyst` | `0.03` |
| `maxChance` | `0.35` |
| `radius` | `2.5` |
| `damage` | `8.0` |
| `knockback` | `true` |
| `destroyBlocks` | `false` |

```js
emergent.categoryChanceMultipliers = { PISTOL: 1.00, SMG: 1.00, RIFLE: 0.90, SHOTGUN: 0.40, SNIPER: 0.80, LMG: 0.50, GENERIC: 1.00 }
```

`abilities.elemental`:

| Key | Default |
|---|---:|
| `enabled` | `true` |
| `minFusionCount` | `9` |
| `maxEffects` | `5` |
| `levelsPerExtraEffect` | `4` |
| `baseChance` | `0.20` |
| `chancePerFusion` | `0.05` |
| `chancePerCatalyst` | `0.03` |
| `maxChance` | `0.90` |
| `suppressNativeIgnite` | `true` |
| `donorIncendiaryWeightMultiplier` | `2.0` |
| `oncePerBullet` | `true` |
| `particleCount` | `8` |

```js
elemental.categoryChanceMultipliers = { PISTOL: 1.00, SMG: 1.00, RIFLE: 1.00, SHOTGUN: 0.50, SNIPER: 0.80, LMG: 0.40, GENERIC: 1.00 }
elemental.effectWeights = { incendiary: 1.0, toxic: 1.0, weakening: 1.0, cryo: 1.0, static: 0.5 }
elemental.effects = {
  incendiary: { duration: 80, amplifier: 0, fireTicks: 80, particle: 'FLAME' },
  toxic:      { duration: 100, amplifier: 0, particle: 'WITCH' },
  weakening:  { duration: 120, amplifier: 0, particle: 'SMOKE' },
  cryo:       { duration: 80, amplifier: 1, particle: 'SNOWFLAKE' },
  static:     { duration: 60, amplifier: 0, particle: 'ELECTRIC_SPARK' }
}
```

### Stat targets and attachment fusion

| Key | Default |
|---|---:|
| `statTargets.damage` | `50.0` |
| `statTargets.armorIgnore` | `0.90` |
| `statTargets.headshot` | `3.5` |
| `statTargets.pierce` | `4.0` |
| `statTargets.ammoSpeed` | `1000.0` |
| `statTargets.ammoCapacityRatio` / `ammoCapacityMaxBonus` | `0.5` / `0` |
| `statTargets.relativeGains.*` | damage `0.80`, armorIgnore `1.00`, headshot `0.80`, pierce `0.80`, ammoSpeed `0.85` |
| `statTargets.baseGrants.*` | armorIgnore `0.35`, others `0` |
| `statTargets.categoryMultipliers.*` | `1.0` (per-category ceiling map) |
| `attachmentFusion.combineMode` | `'CUMULATIVE'` (deprecated) |
| `attachmentFusion.suppressNativeStats` | `true` |
| `attachmentFusion.donorShare` | `1.0` (0–1.5) |
| `attachmentFusion.rejectNoGain` | `true` |
| `attachmentFusion.penaltyFloor` / `gainCap` | `0` / `0` |
| `attachmentFusion.penaltyRelief.enabled` / `perFusion` / `maxRelief` | `true` / `0.10` / `0.50` |
| `attachmentFusion.maxLayers` | `32` (deprecated legacy fallback) |
| `attachmentFusion.magazineCapacityPercentPerTier` / `magazineCapacityPercentCap` / `magazineCapacityMinFloor` | `0.05` / `0` / `0.01` |
| `attachmentFusion.rpmMinRatio` | `0.5` |
| `attachmentFusion.inaccuracyZeroAddendThreshold` | `100` |

- New composites store one combined stat block limited by the fusion cap, not a layer cap. `attachmentFusion.combineMode` and `attachmentFusion.maxLayers` are deprecated: accepted for config compatibility and used only as a legacy fallback for unmigrated old items.
- `attachmentFusion.donorShare` scales the donor's native modifiers merged into the composite (`1.0` = full). `attachmentFusion.rejectNoGain` rejects net-negative or zero-gain composites (for example duplicate attachments) with an anvil hint; capacity/tier-only magazine outcomes are exempt.
- `attachmentFusion.penaltyRelief` softens donor-inherited harmful modifiers per fusion: each fusion level removes `perFusion` of the donor's penalty deviation, capped at `maxRelief`. `attachmentFusion.penaltyFloor` / `gainCap` (`0` = off) cap the worst donor penalty and largest donor gain.
- Stat magnitude is still bounded by `attachmentFusion.statCeilings`.

```js
categoryComplexWeights = {
  PISTOL: { spread: 0.75, recoil: 0.75 }, SMG: { spread: 1.00, recoil: 1.00 },
  RIFLE: { spread: 0.75, recoil: 1.00 }, SHOTGUN: { spread: 0.50, recoil: 1.25 },
  SNIPER: { spread: 0.25, recoil: 0.75 }, LMG: { spread: 0.50, recoil: 1.25 },
  GENERIC: { spread: 1.00, recoil: 1.00 }
}
chamberReturnByBolt = { OPEN_BOLT: 0.00, CLOSED_BOLT: 0.06, MANUAL_ACTION: 0.10 }
```

`attachmentFusion.statCeilings`:

```js
{
  recoil_pitch: { additive: 0.85, growth: 1.45, minGrowth: 0.10, direction: 'both', prefer: 'lower' },
  recoil_yaw: { additive: 0.85, growth: 1.45, minGrowth: 0.10, direction: 'both', prefer: 'lower' },
  inaccuracy_stand: { growth: 1.40, minGrowth: 0.05, direction: 'positive', prefer: 'lower' },
  inaccuracy_move: { growth: 1.40, minGrowth: 0.05, direction: 'positive', prefer: 'lower' },
  inaccuracy_sneak: { growth: 1.40, minGrowth: 0.05, direction: 'positive', prefer: 'lower' },
  inaccuracy_lie: { growth: 1.40, minGrowth: 0.05, direction: 'positive', prefer: 'lower' },
  inaccuracy_aim: { growth: 1.40, minGrowth: 0.05, direction: 'positive', prefer: 'lower' },
  ads: { additive: 0.18, growth: 1.20, minGrowth: 0.25, direction: 'both', prefer: 'lower' },
  effective_range: { additive: 250, growth: 1.75, direction: 'positive', prefer: 'higher' },
  ammo_speed: { additive: 400, growth: 1.60, direction: 'positive', prefer: 'higher' },
  rpm: { additive: 400, growth: 1.35, minGrowth: 0.5, direction: 'both', prefer: 'higher' },
  knockback: { additive: 3.0, growth: 1.60, direction: 'positive', prefer: 'higher' },
  damage: { additive: 6.0, growth: 1.35, direction: 'both', prefer: 'higher' },
  armor_ignore: { additive: 0.35, growth: 1.30, direction: 'both', prefer: 'higher' },
  head_shot: { additive: 0.60, growth: 1.30, direction: 'both', prefer: 'higher' },
  pierce: { additive: 2.0, growth: 1.25, direction: 'both', prefer: 'higher' },
  weight_modifier: { additive: 3.0, growth: 1.20, direction: 'both', prefer: 'lower' },
  explosion_radius: { additive: 10.0, growth: 1.50, direction: 'both', prefer: 'higher' },
  explosion_damage: { additive: 50.0, growth: 1.50, direction: 'both', prefer: 'higher' },
  explosion_delay: { additive: 5.0, growth: 1.50, direction: 'both', prefer: 'lower' },
  movement_speed: { additive: 0.50, growth: 1.50, direction: 'both', prefer: 'higher' },
  movement_speed_aim: { additive: 0.50, growth: 1.50, direction: 'both', prefer: 'higher' },
  movement_speed_reload: { additive: 0.50, growth: 1.50, direction: 'both', prefer: 'higher' },
  recoil_push_ground: { additive: 2.0, growth: 1.50, direction: 'both', prefer: 'lower' },
  recoil_push_air: { additive: 2.0, growth: 1.50, direction: 'both', prefer: 'lower' },
  recoil_push_sneak: { additive: 2.0, growth: 1.50, direction: 'both', prefer: 'lower' },
  recoil_push_crawl: { additive: 2.0, growth: 1.50, direction: 'both', prefer: 'lower' },
  recoil_push_projectile: { additive: 1.0, growth: 1.50, direction: 'both', prefer: 'lower' }
}
```

- `minGrowth` is the helpful-reduction floor and can apply in both directions for composite stats.
- `prefer` (`higher`/`lower`) marks which direction is helpful for `penaltyFloor` / `gainCap` clamping.
- `minGrowth 0.10` = at most 90% recoil reduction. `0.05` = at most 95% spread reduction. `0.25` = at most 75% faster ADS. RPM `minGrowth 0.5` = cannot drop below half effective base.
- `attachmentFusion.rpmMinRatio` provides an additional RPM floor check (`1` disables).
- `attachmentFusion.inaccuracyZeroAddendThreshold` treats extreme zeroing values (e.g. `-4096`) as an exact zero-inaccuracy lock (`0` disables).
- `1.0` disables a floor.
- Floors apply only to composites, not to standalone native attachments.
- `direction: 'positive'` caps increases. Decrease penalties remain unclamped unless otherwise noted.
- `attachmentFusion.magazineCapacityPercentPerTier` / `magazineCapacityPercentCap` / `magazineCapacityMinFloor` tune hybrid magazine capacity through the companion. `0` cap defers to the companion config.

### Limits, catalysts, and modes

| Key | Default |
|---|---:|
| `limits.maxGunFusions` | `3` |
| `limits.maxGunFusionCap` | `20` |
| `limits.maxAttachmentFusions` | `2` |
| `limits.maxAttachmentFusionCap` | `7` |
| `limits.maxXpCost` | `39` |
| `limits.maxXpCostWithEasyAnvils` | `300` |
| `limits.anvilCostUncapMods` | `['easyanvils', 'apothic_enchanting']` |
| `limits.baseXpCost` | `10` |
| `limits.xpPerFusion` | `2` |
| `limits.weldXpCost` | `10` |
| `limits.multiAttachmentLayerXpCost` | `1` |
| `limits.compositeXpCost` | `15` |
| `limits.compositeXpGrowth` | `1.08` |
| `limits.compositeTermWeight` | `0.25` |
| `catalyst.enabled` | `true` |
| `catalyst.requireAtCap` | `true` |
| `catalyst.dragonHeadItemId` | `'minecraft:dragon_head'` |
| `catalyst.baseXpCost` | `5` |
| `catalyst.xpPerPoint` | `2` |
| `fusionModes.gunGun` | `true` |
| `fusionModes.gunAttachment` | `true` |
| `fusionModes.attachmentUpgrade` | `true` |
| `fusionModes.attachmentAttachment` | `true` |
| `itemIds.gun` | `'tacz:modern_kinetic_gun'` |
| `itemIds.attachment` | `'tacz:attachment'` |

- `fusionModes.attachmentUpgrade` enables in-place upgrades of locked/welded mounted parts. Natively supported parts are redirected to refit.
- Composite XP increases with inherited complexity: `compositeXpCost` plus a premium based on donor count and stat terms (`compositeTermWeight`), scaled by `compositeXpGrowth`.
- The final anvil cost is `limits.maxXpCost` (`39`) normally.
- If any mod id in `limits.anvilCostUncapMods` is loaded (default `easyanvils` and `apothic_enchanting`), it is raised to `limits.maxXpCostWithEasyAnvils` (`300`). Add other anvil-uncapper mod ids to the list if needed.
- Gun+gun multi-attachment transfer charges `weldXpCost` per transferred part and `multiAttachmentLayerXpCost` per composite donor unit (a composite counts as its donors + 1).
- Dragon heads are the special catalyst for PF guns (up to cap 7) and A-PF attachments (up to cap 4). See the Loot tiers section.

```js
catalyst.items = {
  'minecraft:netherite_scrap': { points: 1, xp: 10, maxCap: 10 },
  'minecraft:end_crystal':     { points: 3, xp: 20 },
  'minecraft:netherite_block': { points: 5, xp: 28 },
  'minecraft:beacon':          { points: 10, xp: 39 }
}
catalyst.attachmentItems = {
  'minecraft:netherite_scrap': { points: 1, xp: 10, maxCap: 4 },
  'minecraft:netherite_ingot': { points: 2, xp: 25, maxCap: 7 }
}
```

## Loot tiers (UF/PF and attachment tiers)

Gun tier settings live in the companion's `unfusedGuns` / `prefusedGuns` sections and are mirrored in `tiers.unfusedGuns` / `tiers.prefusedGuns` for fallback. Attachment tier settings are script-side under `tiers.attachments`.

| Key | Default | Meaning |
|---|---:|---|
| `tiers.unfusedGuns.enabled` | `true` | Enable UF gun stamping. |
| `tiers.unfusedGuns.markerPrefix` / `nameSuffix` / `serialSalt` | `'UF-'` / `'UF'` / `'tacz_wildcard_ufpf_v2'` | UF serial naming/salt. |
| `tiers.unfusedGuns.bonusPercentMin` / `bonusPercentMax` | `0.02` / `0.05` | UF baked stat range. |
| `tiers.prefusedGuns.enabled` / `chance` | `true` / `0.015` | Enable PF and roll chance. |
| `tiers.prefusedGuns.markerPrefix` / `nameSuffix` / `serialSalt` | `'PF-'` / `'PF'` / `'tacz_wildcard_ufpf_v2'` | PF serial naming/salt. |
| `tiers.prefusedGuns.maxFusionCap` / `baseFusionCap` / `dragonHeadXpCost` / `xpDensityMultiplier` | `7` / `3` / `39` / `2.86` | PF track settings. |
| `tiers.prefusedGuns.bonusPercentMin` / `bonusPercentMax` | `0.06` / `0.12` | PF baked stat range. |
| `tiers.attachments.serialSalt` | `'tacz_wildcard_att_ufpf_v1'` | Attachment tier serial salt. |
| `tiers.attachments.unmarked.baseFusionCap` / `maxFusionCap` | `2` / `7` | Unmarked attachment limits. |
| `tiers.attachments.unfused.enabled` / `markerPrefix` / `nameSuffix` | `true` / `'A-UF-'` / `'A-UF'` | A-UF stamping. |
| `tiers.attachments.unfused.baseFusionCap` / `maxFusionCap` | `2` / `7` | A-UF caps. |
| `tiers.attachments.unfused.bonusPercentMin` / `bonusPercentMax` | `0.05` / `0.10` | A-UF baked bonus range. |
| `tiers.attachments.prefused.enabled` / `chance` / `markerPrefix` / `nameSuffix` | `true` / `0.015` / `'A-PF-'` / `'A-PF'` | A-PF stamping. |
| `tiers.attachments.prefused.baseFusionCap` / `maxFusionCap` / `dragonHeadXpCost` | `2` / `4` / `39` | A-PF track settings. |
| `tiers.attachments.prefused.bonusPercentMin` / `bonusPercentMax` | `0.20` / `0.35` | A-PF baked bonus range. |

`tiers.attachments.*.maxLayers` and `attachmentFusion.maxLayers` are deprecated: accepted for compatibility, ignored for new composites, and retained only as a legacy fallback for unmigrated old items.

## Wildcard Loot

File: `tacz_core.js` (`CONFIG.wildcard`).

| Key | Default | Meaning |
|---|---|---:|
| `wildcard.writeDataPackToDisk` | `'auto'` | Controls whether generated loot files are written to `kubejs/data`. `'auto'` = when Advanced Loot Info is installed. `true`/`false` force on/off. |
| `wildcard.chestDropChance` | `0.10` | Gate per matching container loot-table generation. `0` disables all wildcard loot. |
| `wildcard.attachmentPoolChance` | `0.5` | Loose-attachment roll chance inside the container gate (requires `chestDropChance > 0`). |
| `wildcard.rareAttachmentWeight` | `0.025` | Relative weight of built-in/uncraftable attachments in the loose pool (`1` = craftable. `0` removes them). |
| `wildcard.excludeUntranslatedAttachments` | `true` | Opt-out: skip attachments whose display name key has no translation (raw key shown in-game). |
| `wildcard.excludeMissingTextureAttachments` | `true` | Opt-out: skip attachments whose client slot icon/display definition is missing. |
| `wildcard.excludeStatlessAttachments` | `true` | Opt-out: skip attachments that provide no numeric stat attributes at all from wildcard loot (gun slots and the loose pool). |
| `wildcard.lootTablePathFilters` | `['chests/','chest/','barrels/','barrel/','crates/','crate/','shulkers/','shulker/','shulker_box/','shulker_boxes/']` | Container path prefixes (fallback when companion scanning is unavailable). |
| `wildcard.scanStructureLootTables` | `true` | Auto-detect container tables inside structure templates. |
| `wildcard.autoReloadForLateGunPacks` | `true` | Allows a bounded offline startup reload. |
| `wildcard.maxAutoReloadAttempts` | `1` | Reload budget per launch (offline only). |
| `wildcard.startupPollIntervalTicks` | `20` | Startup readiness poll interval. |
| `wildcard.startupReloadDelayTicks` | `20` | Delay before an offline `/reload`. |
| `wildcard.reloadFirstWorldOnce` | `true` | One-time live reload fallback when live companion injection is unavailable. |
| `wildcard.firstWorldReloadDelayTicks` | `60` | Delay before the one-time live reload. |
| `wildcard.minMagazines` / `wildcard.maxMagazines` | `1` / `2` | Ammo pool floor/ceiling in magazines. |
| `wildcard.maxAmmoStacks` | `1` | Ammo pool hard cap in stack sizes. |
| `wildcard.allowOffSpecAttachments` | `true` | Enables Jury-Rigged parts. |
| `wildcard.lockOffSpecAttachments` | `true` | Locks off-spec parts to their parent gun. |
| `wildcard.offSpecChancePerSlot` | `0.20` | Per-eligible-slot off-spec chance. |
| `wildcard.offSpecSuffix` | `' (Jury-Rigged)'` | Gold name suffix applied once to generated off-spec gun names. |
| `wildcard.scaleGunWeightByTier` | `true` | Applies category weights. |
| `wildcard.includeNonGunEquipment` | `true` | Adds the non-gun bonus pool. |
| `wildcard.nonGunDropChance` | `0.05` | Bonus pool chance inside the 10% gate. |
| `wildcard.nonGunWeight` | `3` | Relative weight per non-gun entry. |
| `wildcard.nonGunIdDenylist` | `[]` | Gun ids never used as non-gun equipment. |
| `wildcard.defaultGunTypeWeight` | `5` | Fallback type weight. |
| `wildcard.excludedLootTables` | fishing/bartering/archaeology/villager-gift list | Tables never injected. |

```js
wildcard.gunTypeWeights = { pistol: 12, smg: 10, shotgun: 8, rifle: 6, dmr: 4, sniper: 3, mg: 2, rpg: 1 }
wildcard.attachmentCountChances = { 0: 50, 1: 20, 2: 15, 3: 7.5, 4: 5, 5: 2, 6: 0.5 }
wildcard.slotWeights = { SCOPE: 15, MUZZLE: 10, GRIP: 8, STOCK: 6, LASER: 4, EXTENDED_MAG: 2 }
wildcard.excludedLootTables = [
  'minecraft:gameplay/fishing', 'minecraft:gameplay/fishing/fish',
  'minecraft:gameplay/fishing/junk', 'minecraft:gameplay/fishing/treasure',
  'minecraft:gameplay/piglin_bartering', 'minecraft:gameplay/cat_morning_gift',
  'minecraft:gameplay/sniffer_digging', 'minecraft:gameplay/panda_sneeze',
  'minecraft:gameplay/hero_of_the_village/armorer_gift',
  'minecraft:gameplay/hero_of_the_village/butcher_gift',
  'minecraft:gameplay/hero_of_the_village/cartographer_gift',
  'minecraft:gameplay/hero_of_the_village/cleric_gift',
  'minecraft:gameplay/hero_of_the_village/farmer_gift',
  'minecraft:gameplay/hero_of_the_village/fisherman_gift',
  'minecraft:gameplay/hero_of_the_village/fletcher_gift',
  'minecraft:gameplay/hero_of_the_village/leatherworker_gift',
  'minecraft:gameplay/hero_of_the_village/librarian_gift',
  'minecraft:gameplay/hero_of_the_village/mason_gift',
  'minecraft:gameplay/hero_of_the_village/shepherd_gift',
  'minecraft:gameplay/hero_of_the_village/toolsmith_gift',
  'minecraft:gameplay/hero_of_the_village/weaponsmith_gift',
  'minecraft:gameplay/hero_of_the_village/nitwit_gift',
  'minecraft:gameplay/hero_of_the_village/unemployed_gift',
  'minecraft:archaeology/desert_pyramid', 'minecraft:archaeology/desert_well',
  'minecraft:archaeology/ocean_ruin_cold', 'minecraft:archaeology/ocean_ruin_warm',
  'minecraft:archaeology/trail_ruins_common', 'minecraft:archaeology/trail_ruins_rare'
]
```

## Diagnostics

| Key | Default | Meaning |
|---|---:|---|
| `diagnostics.minReloadDelayTicks` / `telemetryMinTicks` | `20` / `1200` | Reload and telemetry pacing. |
| `diagnostics.emptyPollLogInterval` / `emptyPollLimit` | `120` / `40` | Empty-index log pacing. |
| `diagnostics.structureScanBudgetMs` / `structureScanBatchSize` | `12` / `128` | Incremental structure scan pacing. |

## Mob Ammo Drops

File: `tacz_mob_ammo_drops.js`.

| Key | Default | Meaning |
|---|---:|---|
| `dropChance` | `0.20` | Chance per kill that any ammo drops. |
| `maxDropMags` | `6.0` | Size ceiling in magazines. |
| `minSingleShotMaxDrop` | `6` | Ceiling floor for tiny-mag guns. |
| `minStackRatio` | `0.10` | Smallest drop as a share of the ceiling. |
| `maxStackRatio` | `0.50` | Largest drop as a share of the ceiling. |
| `minDropRatio` | `0.25` | Backup floor as a share of one magazine. |
| `hostileOnly` | `true` | Monsters only. |
| `scanBackpacksAndCurios` | `true` | Scans carried backpacks/shulkers and worn Curios (requires Curios). |
| `heldGunWeightMultiplier` | `4.0` | Hotbar-gun weighting while not overstocked (applies to any hotbar gun in this build). |
| `heldStockedWeightMultiplier` | `1.5` | Reduced hotbar weighting when stocked. |
| `projectionMagicWeight` | `0.0` | Calibers with only Projection Magic guns are excluded (0). |
| `selfSustainingWeight` | `0.0` | Self-sustaining calibers are excluded (0). |
| `infiniteReloadAsSelfSustaining` | `true` | Counts infinite reload as self-sustaining. |
| `lowReserveMags` | `2.0` | Low-reserve threshold. |
| `lowReserveWeightMultiplier` | `3.0` | Low-reserve boost. |
| `loadedMagazineCredit` | `0.5` | Loaded rounds counted as reserve. |
| `stockedReserveMags` | `12.0` | Stocked threshold in magazines. |
| `stockedReserveStacks` | `1.5` | Stocked threshold in stacks (larger wins). |
| `stockedWeightMultiplier` | `0.2` | Stocked penalty. |
| `hotbarPriority` | `2.0` | Additional hotbar multiplier. Combined total is 8× not stocked / 3× stocked. |
| `generalPoolFallback` | `false` | Non-gun kills use a general pool. |
| `craftCostBalancer` | `true` | Scales drop rate by recipe cost. |
| `craftCostReference` | `2.0` | Per-round value treated as normal. |
| `craftCostFloor` | `0.15` | Minimum expensive-caliber multiplier. |
| `maxDropsPerKill` | `2` | Distinct calibers per kill cap. |
| `nonRoundMagToStackRatio` | `10` | Magazine-count safety threshold. |
| `debug` | `false` | Per-kill decision logging. |

## Ammo Fusion

File: `tacz_ammo_fusion.js` (requires the matching KB Helper companion contract at startup).

| Key | Default | Meaning |
|---|---|---:|
| `enabled` | `true` | Master switch. |
| `debug` | `false` | Verbose ammo fusion logging. |
| `stations.fletchingTable` | `true` | Enables the Fletching Table station. |
| `stations.fletchingTableSneakOnly` | `false` | Always require sneak. Auto-enabled by a GUI mod. |
| `compat.fletchingTableMenuMods` | `['confluence']` | Mods that own the plain right-click. |
| `compat.fletchingTableTopFace` | `'bulk'` | Top face is bulk. Sides are single. |
| `fletching.gunAsTarget` | `true` | Offhand gun selects its caliber. |
| `fletching.loadoutTargeting` | `true` | Auto-target the biggest carried deficit. |
| `fletching.loadoutTargetMags` | `6` | Target reserve in magazines. |
| `fletching.loadoutExcludeBelowMultiplier` | `0.75` | Skip heavily penalized groups in auto mode. |
| `fletching.ignoreInfiniteReloadGuns` | `true` | Skip infinite-reload calibers. |
| `fletching.scanBackpacksAndCurios` | `true` | Count/draw carried backpacks and shulkers. Curios are not counted. |
| `fletching.sneakSelectsBulk` | `true` | Sneak = bulk. |
| `fletching.allowSingle` | `true` | Enables single mode. |
| `fletching.allowBulk` | `true` | Enables bulk mode. |
| `fletching.singleAmount` | `1` | Rounds per single interaction. |
| `fletching.livePreview` | `true` | Action-bar preview. |
| `fletching.previewChannel` | `'actionbar'` | Preview channel. |
| `fletching.previewIntervalTicks` | `10` | Preview refresh rate. |
| `fletching.previewReassertTicks` | `40` | Re-send cadence. |
| `fletching.previewSuppressTicks` | `100` | Result visibility. |
| `fletching.previewChatCooldownTicks` | `40` | Chat preview cooldown. |
| `fletching.fuseResultChannel` | `'chat'` | Result channel. |
| `fletching.maxOutPerClick` | `64` | Per-step output cap. |
| `fletching.maxOutPerRun` | `512` | Per-bulk-run output cap. |
| `fletching.dropOverflow` | `false` | Drop overflow instead of stopping. |
| `fletching.feedback` | `true` | Action-bar messages. |
| `fletching.sound` | `true` | Success sound. |
| `loss` | `0.15` | Value burned per conversion (clamped 0.05–0.9). |
| `minRatio` / `maxRatio` | `0.01` / `50` | Ratio safety bounds. |
| `minOutput` / `minConsume` | `1` / `1` | Minimum operation size. |
| `forbidTargetGroups` | `[]` | Hard target bans. |
| `defaultTargetMultiplier` | `1` | Unknown-group target multiplier. |
| `materialWeightDefault` | `1` | Unknown material weight. |
| `minValue` | `0.05` | Minimum per-round value. |
| `valueOverrides` | `{}` | Per-ammo value overrides. |
| `categoryOverrides` | `{}` | Per-ammo category overrides. |
| `excludeAmmoIds` | `[]` | Hard source/target bans. |
| `excludeAmmoNames` | `[]` | Display-name substring bans. |

```js
targetGroupMultipliers = { explosives: 0.25, alternative_proj: 0.3, lc_specialized: 0.5, special: 0.3 }
targetGroupPatternMultipliers = { explosive: 0.25, grenade: 0.25, rocket: 0.2, ordnance: 0.25, launcher: 0.25, special: 0.3 }
materialWeights = {
  'ingots/copper': 1, 'ingots/iron': 2, 'nuggets/iron': 0.2, 'ingots/gold': 6,
  'ingots/netherite': 60, 'gems/lapis': 8, 'gems/diamond': 20, 'gems/emerald': 12,
  'rods/blaze': 16, 'dusts/redstone': 2, 'dusts/glowstone': 3, 'gunpowder': 4,
  'gunpowders': 4, 'cobblestones': 0.5, 'cobblestone': 0.5, 'logs': 1, 'string': 1
}
```

- Recipe-less or custom ammo is blocked unless the pack supplies `valueOverrides` or matching material/category pricing. Guessed heuristic values were removed.
- Stack sizes above 99 are not convertible. Output stacks are capped at 99.

## Compatibility Modules and Diagnostics

The KB Helper companion mod is required for the addon. The only remaining optional JS compat module is the ALI diagnostic. Old v1 `tacz_enchant_compat.js` / `tacz_amr_compat.js` are removed (enchantment stability is owned by the companion).

| File | Key | Default |
|---|---|---:|
| `tacz_ali_compat.js` | `enabled` | `true` |
| | `expectedFamilies` | `['chests','barrels','crates','shulkers']` |
| | `requireModifier` | `true` |
| | `requireTable` | `true` |
| | `debug` | `false` |
