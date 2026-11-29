# Ammo Fusion for Pack Creators

File: `tacz_ammo_fusion.js`

## What it does

A standalone fletching-table station that converts surplus ammo into a chosen or needed caliber. It is independent of kitbash, wildcard loot, and mob drops, and ships with no client scripts or assets.

## Requirements

- TaCZ 1.21.1 (1.2.0+) and KubeJS on NeoForge.
- Optional: Curios and Sophisticated Backpacks/Storage for reserve scanning and source drawing. No new mods are required.

## Interaction

- Main hand = source ammo (consumed). Offhand ammo = target caliber (kept). Offhand gun = its caliber (kept). Offhand empty = auto-target.
- Plain right-click = one small step; sneak + right-click = bulk (both configurable).

## General configuration

| Key | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Master toggle. |
| `debug` | `false` | Verbose `[tacz_ammo_fusion]` logs, including value and loadout diagnostics. |
| `stations.fletchingTable` | `true` | Enables the fletching-table station. |

## Fletching station

| Key | Default | Meaning |
|---|---:|---|
| `gunAsTarget` | `true` | An offhand gun selects its caliber, even if you carry no target ammo. |
| `loadoutTargeting` | `true` | With an empty/non-ammo offhand, targets the carried caliber with the largest reserve deficit. |
| `loadoutTargetMags` | `6` | Target reserve per caliber = effective magazine size × this. |
| `loadoutExcludeBelowMultiplier` | `0.75` | Auto-targeting skips groups whose target multiplier is below this (specials stay opt-in). |
| `ignoreInfiniteReloadGuns` | `true` | Auto-targeting skips calibers whose only carried guns are infinite-reload. |
| `scanBackpacksAndCurios` | `true` | Count and draw from backpacks, shulkers, and Curios. |
| `sneakSelectsBulk` | `true` | Sneak = bulk, plain = single. Set `false` to invert. |
| `allowSingle` / `allowBulk` | `true` | Enable each mode. |
| `singleAmount` | `1` | Intended output per single step (the smallest value-honest step is used). |
| `maxOutPerClick` | `64` | Per-output-stack ceiling. |
| `maxOutPerRun` | `512` | Total output ceiling per bulk interaction. |
| `dropOverflow` | `false` | When `true`, if the main inventory cannot hold a produced output stack, the fused ammo is dropped on the ground instead of stopping the conversion. |

## Preview and feedback

| Key | Default | Meaning |
|---|---:|---|
| `livePreview` | `true` | Action-bar preview while aiming at a table. |
| `previewChannel` | `'actionbar'` | `'actionbar'` live line, or `'chat'` multi-line card updated on change. |
| `previewIntervalTicks` | `10` | Preview refresh cadence. |
| `previewReassertTicks` | `40` | Keep-alive re-send of an unchanged action-bar line. |
| `previewSuppressTicks` | `100` | Quiet period after a fusion result. |
| `previewChatCooldownTicks` | `40` | Minimum gap between chat preview cards. |
| `fuseResultChannel` | `'chat'` | Where the `Fused …` result is shown: `'actionbar'`, `'chat'`, or `'both'`. |
| `feedback` / `sound` | `true` | Action-bar messages and pickup sound. |

## Economy

| Key | Default | Meaning |
|---|---:|---|
| `loss` | `0.15` | Value burned per conversion (clamped to 0.05–0.9). |
| `minRatio` | `0.01` | Reject conversions whose true ratio is below this, never inflated. |
| `maxRatio` | `50` | Upper ratio clamp. |
| `minOutput` / `minConsume` | `1` | Minimum step size. |

## Category rules

| Key | Default | Meaning |
|---|---:|---|
| `forbidTargetGroups` | `[]` | Hard-ban these target groups. |
| `targetGroupMultipliers` | explosives `0.25`, alternative_proj `0.3`, lc_specialized `0.5`, special `0.3` | Extra target penalty (`1` = none, `0` = effectively banned). |
| `targetGroupPatternMultipliers` | explosive/grenade/ordnance/launcher `0.25`, rocket `0.2`, special `0.3` | Substring fallback for custom group ids. |
| `defaultTargetMultiplier` | `1` | Fallback for unknown groups. |

## Value derivation

| Key | Default | Meaning |
|---|---:|---|
| `materialWeights` | see below | Relative weight of each material tag when pricing ammo recipes. |
| `materialWeightDefault` | `1` | Weight for unknown materials. |
| `nominalStack` / `minValue` | `60` / `0.05` | Heuristic scale and floor for recipe-less ammo. |
| `categoryBaseValue` | pistol `1`, smg `1.2`, rifle `2`, dmr `3`, mg `3`, shotgun `1.5`, sniper `6`, rpg `24`, special `8` | Heuristic base per category. |
| `valueOverrides` | `{}` | Pin per-round values wins over recipes and heuristics. |
| `categoryOverrides` | `{}` | Force a category for an ammo id. |
| `excludeAmmoIds` / `excludeAmmoNames` | `[]` | Hard-exclude ammo by id or case-insensitive display-name substring. |
| `allowHeuristicAmmo` | `true` | Allow recipe-less ammo to convert `false` limits conversion to recipe-priced or overridden ammo. |

Default `materialWeights` (tag paths, not namespaced ids):

| Path | Weight | Path | Weight |
|---|---:|---|---:|
| `ingots/copper` | `1` | `ingots/iron` | `2` |
| `nuggets/iron` | `0.2` | `ingots/gold` | `6` |
| `ingots/netherite` | `60` | `gems/lapis` | `8` |
| `gems/diamond` | `20` | `gems/emerald` | `12` |
| `rods/blaze` | `16` | `dusts/redstone` | `2` |
| `dusts/glowstone` | `3` | `gunpowder` / `gunpowders` | `4` |
| `cobblestones` / `cobblestone` | `0.5` | `logs` | `1` |
| `string` | `1` | | |

Weights are matched by full key, then tag path (`ingots/iron`), then last segment (`gunpowders`), so `forge:` and `c:` tags share a weight.

## How values are chosen

- An ammo's per-round value comes from the pack's own `tacz:gun_smith_table_crafting` ammo recipes. When several recipes produce it, the cheapest wins.
- Ammo without a resolvable recipe uses the category/stack heuristic unless `allowHeuristicAmmo` is off. `valueOverrides` always wins.
- Because tags are matched namespace-agnostically, packs using `forge:` or `c:` tags price the same.

## Auto-target selection

- Offhand ammo takes priority, then offhand gun, then auto-targeting.
- Auto skips the source caliber, excluded ammo, heuristic ammo when disabled, steep groups below `loadoutExcludeBelowMultiplier`, and calibers whose only carried guns are infinite-reload. A creative all-type ammo box disables auto-targeting entirely.
- If no caliber is below target, the preview shows the offhand hint. That is expected, not a detection failure. Overstacked backpack ammo counts fully toward reserve and can suppress auto-targeting by design, use explicit offhand targeting to convert surplus.

## Reserve scope

- Demand counts the main inventory, carried containers, Curios, TaCZ ammo boxes, and dummy ammo.
- Drawing uses the main inventory, carried containers, and Curios. TaCZ ammo boxes are not drawn from.
- Overstacked (stack-upgrade) backpack ammo counts at full count, so it can mark a caliber as stocked and suppress auto-targeting for it.

## Balance guidance

- `loadoutTargetMags` sets how much auto mode wants. `6` is a full loadout's worth.
- Lower `loadoutExcludeBelowMultiplier` to let specials into auto-targeting, or leave it at `0.75` to keep them manual.
- `loss` is the main dial. `0.15` is a fair default, raise it for scarcity.
- Material-ammo such as Octarium (from MW Gun Pack) should usually stay a crafting currency, exclude it with `excludeAmmoNames: ['octarium']`.
- On large packs, raise `previewIntervalTicks` or set `livePreview: false`, `scanBackpacksAndCurios` adds scanning and drawing cost.

## Compatibility and integration

- Cancels fletching-table right-clicks while holding ammo. Vanilla has no fletching-table use, but a mod that repurposes it would be blocked for that interaction.
- Server-side only. No client scripts or assets.
- Works alongside kitbash, wildcard loot, and mob drops without shared state.
- Optional Curios/Sophisticated provide reserve scanning and source drawing.

## Troubleshooting

- **No preview:** the main hand must hold TaCZ ammo and the crosshair must be on a fletching table within reach. Set `debug: true` for `preview:` reasons.
- **"No target":** no carried caliber is below its reserve target (a full backpack does this on purpose), or the candidate is excluded, steep, or infinite-reload only. Use an explicit offhand target to convert surplus.
- **Container detection:** with `debug: true`, `preview source: <id> main=… nested=… total=…` shows whether backpack/shulker/Curios ammo was found and is being drawn from.
- **Odd rates:** check the debug `value:` line and the `heuristic ammo` list, then pin with `valueOverrides` or exclude it.
- **"Need N … for 1":** that is the exact source amount required for one output at the current rate.
