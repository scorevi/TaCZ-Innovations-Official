# Ammo Fusion for Pack Creators

File: `tacz_ammo_fusion.js`

**The one-sentence rule:** convert source ammo into a chosen/needed caliber at a lossy, recipe-derived ratio; every operation floors output and ceils consumption so value can never be created.

Full key-by-key defaults: [Configuration Reference](config-reference.md#ammo-fusion).

## What it does

A standalone Fletching Table station that converts surplus ammo into a chosen or needed caliber. It is independent of kitbash, wildcard loot, and mob drops.

## Requirements

- TaCZ 1.21.1 (1.2.0+) and KubeJS on NeoForge.
- Optional: **Sophisticated Backpacks/Storage** or another supported carried container, for reserve scanning and source drawing. Without one, only the main inventory and vanilla shulkers are scanned. **Curios are not counted or drawn from** by ammo fusion. No new mods are required.

## Interaction

- Main hand = source ammo (consumed). Offhand ammo = target caliber (kept). Offhand gun = its caliber (kept). Offhand empty = auto-target.
- Plain right-click = one small step; sneak + right-click = bulk (both configurable).
- When a fletching-table GUI mod is loaded (see `compat.fletchingTableMenuMods`), the plain click belongs to that mod; Ammo Fusion then uses Sneak + Right-Click, with the block face selecting the mode (top = bulk, sides = single by default).

## General configuration

| Key | Default | Meaning |
|---|---:|---|
| `enabled` | `true` | Master toggle. |
| `debug` | `false` | Verbose `[tacz_ammo_fusion]` logs, including value and loadout diagnostics. |
| `stations.fletchingTable` | `true` | Enables the fletching-table station. |
| `stations.fletchingTableSneakOnly` | `false` | Force Sneak + Right-Click with face-selected modes. Auto-enabled when a mod in `compat.fletchingTableMenuMods` is loaded. |
| `compat.fletchingTableMenuMods` | `['confluence']` | Mod ids whose fletching-table GUI owns the plain right-click. Remove an id to override a false positive. |
| `compat.fletchingTableTopFace` | `'bulk'` | Sneak-only packs: which mode the top face performs; the other faces get the opposite. `'bulk'` or `'single'`. |

## Fletching station

| Key | Default | Meaning |
|---|---:|---|
| `gunAsTarget` | `true` | An offhand gun selects its caliber, even if you carry no target ammo. |
| `loadoutTargeting` | `true` | With an empty/non-ammo offhand, targets the carried caliber with the largest reserve deficit. |
| `loadoutTargetMags` | `6` | Target reserve per caliber = effective magazine size × this. |
| `loadoutExcludeBelowMultiplier` | `0.75` | Auto-targeting skips groups whose target multiplier is below this (specials stay opt-in). |
| `ignoreInfiniteReloadGuns` | `true` | Auto-targeting skips calibers whose only carried guns are infinite-reload. |
| `scanBackpacksAndCurios` | `true` | Count and draw from backpacks/shulkers carried in the inventory. Curio slots are worn gear and are never counted (the key name is retained for config compatibility). |
| `sneakSelectsBulk` | `true` | Normal packs: sneak = bulk, plain = single; set `false` to invert. Sneak-only packs ignore this and use the block face (`compat.fletchingTableTopFace`). |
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
| `minRatio` | `0.01` | Reject conversions whose true ratio is below this; never inflated. |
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
| `valueOverrides` | `{}` | Pin per-round values; wins over recipes and heuristics. |
| `categoryOverrides` | `{}` | Force a category for an ammo id. |
| `excludeAmmoIds` / `excludeAmmoNames` | `[]` | Hard-exclude ammo by id or case-insensitive display-name substring. |
| `allowHeuristicAmmo` | `true` | Allow recipe-less ammo to convert; `false` limits conversion to recipe-priced or overridden ammo. |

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

Weights apply across namespaces, so `forge:` and `c:` tags are priced the same.

## How values are chosen

- An ammo's per-round value comes from the pack's own `tacz:gun_smith_table_crafting` ammo recipes; when several recipes produce it, the cheapest wins.
- Ammo without a resolvable recipe uses the category/stack heuristic unless `allowHeuristicAmmo` is off. `valueOverrides` always wins.
- Because tags are matched namespace-agnostically, packs using `forge:` or `c:` tags price the same.

## Auto-target selection

- Offhand ammo takes priority, then offhand gun, then auto-targeting.
- Auto skips the source caliber, excluded ammo, heuristic ammo when disabled, steep groups below `loadoutExcludeBelowMultiplier`, and calibers whose only carried guns are infinite-reload. A creative all-type ammo box disables auto-targeting entirely.
- If no caliber is below target, the preview shows the offhand hint. That is expected, not a detection failure. Overstacked backpack ammo counts fully toward reserve and can suppress auto-targeting by design; use explicit offhand targeting to convert surplus.

## Reserve scope

- Demand counts the main inventory, carried containers, TaCZ ammo boxes, and dummy ammo.
- Drawing uses the main inventory and carried containers; TaCZ ammo boxes are not drawn from, and Curio slots are never counted or drawn from.
- Overstacked (stack-upgrade) backpack ammo counts at full count, so it can mark a caliber as stocked and suppress auto-targeting for it.

## Balance guidance

- `loadoutTargetMags` sets how much auto mode wants; `6` is a full loadout's worth.
- Lower `loadoutExcludeBelowMultiplier` to let specials into auto-targeting, or leave it at `0.75` to keep them manual.
- `loss` is the main dial; `0.15` is a fair default, raise it for scarcity.
- Material-ammo such as Octarium should usually stay a crafting currency; exclude it with `excludeAmmoNames: ['octarium']`.
- On large packs, raise `previewIntervalTicks` or set `livePreview: false`; `scanBackpacksAndCurios` adds scanning and drawing cost.

## Compatibility and integration

- Vanilla fletching-table right-clicks are handled by Ammo Fusion. A mod that opens its own fletching-table GUI is detected via `compat.fletchingTableMenuMods` (`confluence` by default); Ammo Fusion then leaves plain right-click to that mod and uses Sneak + Right-Click, with the block face selecting the mode (top = bulk, sides = single by default; both modes stay reachable).
- Confluence's fletching-table menu does not handle crouching, so the sneak gesture is conflict-free.
- Add other mod ids to `compat.fletchingTableMenuMods` if they open their own fletching-table GUI; set `stations.fletchingTableSneakOnly: true` when automatic detection is not possible.
- Set `compat.fletchingTableTopFace: 'single'` to make the top face single and the sides bulk.
- To disable the automatic switch, remove the mod id from `compat.fletchingTableMenuMods`.
- Works alongside kitbash, wildcard loot, and mob drops independently.
- Optional **Sophisticated Backpacks/Storage** or another supported carried container provides reserve scanning and source drawing. Curios are not counted or drawn from by ammo fusion (mob drops do scan Curios separately). Without carried containers, only the main inventory and vanilla shulkers are scanned.

## Good to know

- The conversion is always value-lossy; `ratio` never exceeds the true value ratio.
- Plain right-click is one step; sneak + right-click is bulk. With Confluence or another detected GUI mod, the plain click opens that mod's menu and sneak + **top face** = bulk, **sides** = single.
- Only the main-hand interaction is consumed; offhand right-click is ignored.
- Curios are not counted or drawn from by ammo fusion. Carried backpacks/shulkers are.
- TaCZ ammo boxes count as stock but are not drawn from.
- Auto-targeting skips the source caliber, steep/forbidden groups, excluded ammo, and calibers whose only carried guns are infinite-reload.
- Overstocked backpack ammo counts at full value and can correctly make auto mode report "no target"; use explicit offhand targeting to convert surplus.

## Troubleshooting

- **No preview:** the main hand must hold TaCZ ammo and the crosshair must be on a fletching table within reach.
- **"No target":** no carried caliber is below its reserve target (a full backpack does this on purpose), or the candidate is excluded, steep, or infinite-reload only. Use an explicit offhand target to convert surplus.
- **Container detection:** enable `debug: true` to check whether backpack/shulker ammo is found and drawn from.
- **Odd rates:** check the debug output, then pin a value with `valueOverrides` or exclude the ammo.
- **"Need N … for 1":** that is the exact source amount required for one output at the current rate.
