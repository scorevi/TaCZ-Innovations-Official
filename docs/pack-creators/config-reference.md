# Configuration Reference

Every editable `CONFIG` value shipped with TaCZ Innovations.

- Defaults are the values in the v1.0.0 release build.
- Paths use dots for nested objects.

> **Note:** `writeDataPackToDisk` and the wildcard cache are advanced options. Leave them at their defaults unless you are diagnosing ALI or a dedicated-server data-pack issue.

## Kitbashing

Where: the `CONFIG` block in `tacz_kitbash_fusion.js`.

### Top-level

| Key | Default | Meaning |
|---|---|---:|
| `enabled` | `true` | Master switch. |
| `serialSalt` | `'tacz_kitbash_v1'` | Salt used in generated serial numbers. |
| `lorePrefix` | `'[KB] '` | Prefix for the generated tooltip block. |
| `maxLoreLines` | `16` | Tooltip line cap. |
| `loreVersion` | `6` | Tooltip format version. |
| `replaceCustomName` | `true` | Rewrites a fused item’s display name. |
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

### Gun fusion

| Key | Default | Meaning |
|---|---:|---|
| `gunFusion.statShare` | `0.50` | Fraction of a positive donor stat delta kept. |
| `gunFusion.donorBonusShare` | `0.50` | Fraction of a donor's earned Kitbash bonus kept when its base stat is lower than the chassis. |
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
| `gunFusion.ejectOverflowAttachments` | `true` | Return overflow/unsupported donor parts when the result is taken. |
| `gunFusion.levelScaledStatCap` | `true` | Scales stat ceilings with fusion level. |
| `gunFusion.statCurveExponent` | `0.72` | Stat growth curve; below 1 grows faster early. |
| `gunFusion.guaranteedStatShare` | `0.25` | Share of remaining headroom gained per fusion. |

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
| `smartLock.targetPriority` | `'aim'` | `'aim'` or `'nearest'`. |
| `smartLock.requireLineOfSight` | `true` | Requires line of sight. |
| `smartLock.skipNativeFireControlGunIds` | `['pixel_gun:aam','pixel_gun:armor_s','pixel_gun:camera','pixel_gun:nbr','pixel_gun:opti']` | Guns that already have native fire control. |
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
  toxic:      { duration: 100, amplifier: 0, fireTicks: 0, particle: 'WITCH' },
  weakening:  { duration: 120, amplifier: 0, fireTicks: 0, particle: 'SMOKE' },
  cryo:       { duration: 80, amplifier: 1, fireTicks: 0, particle: 'SNOWFLAKE' },
  static:     { duration: 60, amplifier: 0, fireTicks: 0, particle: 'ELECTRIC_SPARK' }
}
```

### Stat targets and attachment fusion

| Key | Default |
|---|---:|
| `statTargets.damage` | `80.0` |
| `statTargets.armorIgnore` | `0.8` |
| `statTargets.headshot` | `2.75` |
| `statTargets.pierce` | `5.5` |
| `attachmentFusion.combineMode` | `'CUMULATIVE'` |
| `attachmentFusion.suppressNativeStats` | `true` |
| `attachmentFusion.maxLayers` | `32` |
| `attachmentFusion.inheritSecondaryStats` | `true` |

- `attachmentFusion.maxLayers` counts stored composite modifier layers, not fusion levels.
- A donor composite contributes its whole layer list, so the count can exceed the fusion cap.
- At the layer cap, attachment + attachment fusion is rejected and the log prints the exact count; raise this value for deeper chains.
- `MULTIPLICATIVE` pre-composes layers into one; `CUMULATIVE` keeps them separate.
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
  recoil_pitch: { additive: 0.85, growth: 1.45, minGrowth: 0.15, direction: 'both' },
  recoil_yaw: { additive: 0.85, growth: 1.45, minGrowth: 0.15, direction: 'both' },
  inaccuracy_stand: { growth: 1.40, minGrowth: 0.10, direction: 'positive' },
  inaccuracy_move: { growth: 1.40, minGrowth: 0.10, direction: 'positive' },
  inaccuracy_sneak: { growth: 1.40, minGrowth: 0.10, direction: 'positive' },
  inaccuracy_lie: { growth: 1.40, minGrowth: 0.10, direction: 'positive' },
  inaccuracy_aim: { growth: 1.40, minGrowth: 0.10, direction: 'positive' },
  ads: { additive: 0.18, growth: 1.20, minGrowth: 0.50, direction: 'both' },
  effective_range: { additive: 250, growth: 1.75, direction: 'positive' },
  ammo_speed: { additive: 400, growth: 1.60, direction: 'positive' },
  rpm: { additive: 400, growth: 1.35, direction: 'positive' },
  knockback: { additive: 3.0, growth: 1.60, direction: 'positive' },
  damage: { additive: 6.0, growth: 1.35, direction: 'both' },
  armor_ignore: { additive: 0.35, growth: 1.30, direction: 'both' },
  head_shot: { additive: 0.60, growth: 1.30, direction: 'both' },
  pierce: { additive: 2.0, growth: 1.25, direction: 'both' },
  weight_modifier: { additive: 3.0, growth: 1.20, direction: 'both' }
}
```

- `minGrowth` is the helpful-reduction floor.
- `0.15` = at most 85% recoil reduction; `0.10` = at most 90% spread reduction; `0.50` = at most 50% faster ADS.
- `1.0` disables the floor.
- It applies only to composites, not to standalone native attachments.

- `effective_range`, `ammo_speed`, `rpm`, and `knockback` now have composite ceilings like the other keys.
- `direction: 'positive'` caps increases; decrease penalties remain unclamped.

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
| `catalyst.baseXpCost` | `5` |
| `catalyst.xpPerPoint` | `2` |
| `fusionModes.gunGun` | `true` |
| `fusionModes.gunAttachment` | `true` |
| `fusionModes.attachmentAttachment` | `true` |
| `itemIds.gun` | `'tacz:modern_kinetic_gun'` |
| `itemIds.attachment` | `'tacz:attachment'` |

- Composite XP increases with inherited complexity: `compositeXpCost` plus a premium based on donor layer count and stat terms (`compositeTermWeight`), scaled by `compositeXpGrowth`.
- The final anvil cost is `limits.maxXpCost` (`39`) normally.
- If any mod id in `limits.anvilCostUncapMods` is loaded (default `easyanvils` and `apothic_enchanting`), it is raised to `limits.maxXpCostWithEasyAnvils` (`300`). Add other anvil-uncapper mod ids to the list if needed.
- Gun+gun multi-attachment transfer charges `weldXpCost` per transferred part and `multiAttachmentLayerXpCost` per stored composite layer.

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

## Wildcard Loot

File: `tacz_wildcard_loot.js`.

| Key | Default | Meaning |
|---|---|---:|
| `debug` | `false` | Verbose wildcard logging; does not force cache regeneration. |
| `writeDataPackToDisk` | `'auto'` | Controls whether generated loot files are written to `kubejs/data`. `'auto'` = when Advanced Loot Info is installed; `true`/`false` force on/off. |
| `chestDropChance` | `0.10` | Gate per matching container loot-table generation. |
| `lootTablePathFilters` | `['chests/','chest/','barrels/','barrel/','crates/','crate/','shulkers/','shulker/','shulker_box/','shulker_boxes/']` | Container path prefixes. |
| `autoReloadForLateGunPacks` | `true` | Allows a bounded offline startup reload. |
| `maxAutoReloadAttempts` | `1` | Reload budget per launch (offline only). |
| `startupPollIntervalTicks` | `20` | Startup readiness poll interval. |
| `startupReloadDelayTicks` | `20` | Delay before an offline `/reload`. |
| `reloadFirstWorldOnce` | `true` | One-time live reload when a fresh world loads with a stale cache. |
| `firstWorldReloadDelayTicks` | `60` | Delay before the one-time live reload. |
| `minMagazines` / `maxMagazines` | `1` / `2` | Ammo pool floor/ceiling in magazines. |
| `maxAmmoStacks` | `1` | Ammo pool hard cap in stack sizes. |
| `allowOffSpecAttachments` | `true` | Enables Jury-Rigged parts. |
| `lockOffSpecAttachments` | `true` | Locks off-spec parts to their parent gun. |
| `offSpecChancePerSlot` | `0.20` | Per-eligible-slot off-spec chance. |
| `offSpecSuffix` | `' (Jury-Rigged)'` | Gold name suffix applied once to generated off-spec gun names. |
| `scaleGunWeightByTier` | `true` | Applies category weights. |
| `includeNonGunEquipment` | `true` | Adds the non-gun bonus pool. |
| `nonGunDropChance` | `0.05` | Bonus pool chance inside the 10% gate. |
| `nonGunWeight` | `3` | Relative weight per non-gun entry. |
| `nonGunIdDenylist` | `[]` | Gun ids never used as non-gun equipment. |
| `defaultGunTypeWeight` | `5` | Fallback type weight. |
| `excludedLootTables` | fishing/bartering/archaeology/villager-gift list | Tables never injected. |

```js
gunTypeWeights = { pistol: 12, smg: 10, shotgun: 8, rifle: 6, dmr: 4, sniper: 3, mg: 2, rpg: 1 }
attachmentCountChances = { 0: 71.5, 1: 12.5, 2: 7.0, 3: 4.5, 4: 2.5, 5: 1.5, 6: 0.5 }
slotWeights = { SCOPE: 10, MUZZLE: 8, GRIP: 6, STOCK: 6, LASER: 4, EXTENDED_MAG: 2 }
excludedLootTables = [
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
| `hotbarPriority` | `2.0` | Additional hotbar multiplier; combined total is 8× not stocked / 3× stocked. |
| `generalPoolFallback` | `false` | Non-gun kills use a general pool. |
| `craftCostBalancer` | `true` | Scales drop rate by recipe cost. |
| `craftCostReference` | `2.0` | Per-round value treated as normal. |
| `craftCostFloor` | `0.15` | Minimum expensive-caliber multiplier. |
| `maxDropsPerKill` | `2` | Distinct calibers per kill cap. |
| `nonRoundMagToStackRatio` | `10` | Magazine-count safety threshold. |
| `debug` | `false` | Per-kill decision logging. |

## Ammo Fusion

File: `tacz_ammo_fusion.js`.

| Key | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Master switch. |
| `debug` | `false` | Verbose ammo fusion logging. |
| `stations.fletchingTable` | `true` | Enables the Fletching Table station. |
| `stations.fletchingTableSneakOnly` | `false` | Always require sneak; auto-enabled by a GUI mod. |
| `compat.fletchingTableMenuMods` | `['confluence']` | Mods that own the plain right-click. |
| `compat.fletchingTableTopFace` | `'bulk'` | Top face is bulk; sides are single. |
| `fletching.gunAsTarget` | `true` | Offhand gun selects its caliber. |
| `fletching.loadoutTargeting` | `true` | Auto-target the biggest carried deficit. |
| `fletching.loadoutTargetMags` | `6` | Target reserve in magazines. |
| `fletching.loadoutExcludeBelowMultiplier` | `0.75` | Skip heavily penalized groups in auto mode. |
| `fletching.ignoreInfiniteReloadGuns` | `true` | Skip infinite-reload calibers. |
| `fletching.scanBackpacksAndCurios` | `true` | Count/draw carried backpacks and shulkers; Curios are not counted. |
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
| `nominalStack` | `60` | Heuristic nominal stack. |
| `minValue` | `0.05` | Minimum per-round value. |
| `valueOverrides` | `{}` | Per-ammo value overrides. |
| `categoryOverrides` | `{}` | Per-ammo category overrides. |
| `excludeAmmoIds` | `[]` | Hard source/target bans. |
| `excludeAmmoNames` | `[]` | Display-name substring bans. |
| `allowHeuristicAmmo` | `true` | Allows recipe-less ammo via the heuristic. |

```js
targetGroupMultipliers = { explosives: 0.25, alternative_proj: 0.3, lc_specialized: 0.5, special: 0.3 }
targetGroupPatternMultipliers = { explosive: 0.25, grenade: 0.25, rocket: 0.2, ordnance: 0.25, launcher: 0.25, special: 0.3 }
materialWeights = {
  'ingots/copper': 1, 'ingots/iron': 2, 'nuggets/iron': 0.2, 'ingots/gold': 6,
  'ingots/netherite': 60, 'gems/lapis': 8, 'gems/diamond': 20, 'gems/emerald': 12,
  'rods/blaze': 16, 'dusts/redstone': 2, 'dusts/glowstone': 3, 'gunpowder': 4,
  'gunpowders': 4, 'cobblestones': 0.5, 'cobblestone': 0.5, 'logs': 1, 'string': 1
}
categoryBaseValue = { pistol: 1, smg: 1.2, rifle: 2, dmr: 3, mg: 3, shotgun: 1.5, sniper: 6, rpg: 24, special: 8 }
```

## Compatibility Modules

| File | Key | Default |
|---|---|---:|
| `tacz_enchant_compat.js` | `enabled` | `true` |
| | `repairTickInterval` | `40` |
| | `debug` | `false` |
| `tacz_amr_compat.js` | `enabled` | `true` |
| | `amrNamespace` | `'apotheosis_modern_ragnarok'` |
| | `gunItems` | `['tacz:modern_kinetic_gun']` |
| | `sweepIntervalTicks` | `10` |
| | `verbose` | `false` |
| | `debug` | `false` |
| `tacz_ali_compat.js` | `enabled` | `true` |
| | `expectedFamilies` | `['chests','barrels','crates','shulkers']` |
| | `requireModifier` | `true` |
| | `requireTable` | `true` |
| | `debug` | `false` |
