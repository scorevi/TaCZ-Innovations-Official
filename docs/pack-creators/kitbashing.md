# Kitbashing for Pack Creators

Anvil inputs consume both items and produce one output, in all modes: gun+gun transfers stats/levels, gun+attachment welds, attachment+attachment composites, and catalysts raise the fusion cap.

Full key-by-key defaults: [Configuration Reference](config-reference.md#kitbashing).

## Requirements

- Minecraft 1.21.1 / NeoForge 21.1.x
- KubeJS 2101.7.x
- Native TaCZ 1.21.1, 1.2.0+
- **Required for abilities:** Gunsmith Lib 7.x for Smart Lock, Explosive Rounds, and Elemental Rounds. Without it, fusion, welding, composites, catalysts, and stats still work but ability rolls are unavailable. **AMR (Apotheosis: Modern Ragnarok)** is not required for abilities, it is an Apotheosis addon for gun enchantments.

No TaCZ JS dependency. Loot and mob-drop scripts are independent and optional.

## Baseline rules

- Gun fusion limit starts at `3` with hard cap of `20`.
- Composite attachment limit starts at `2` with hard cap of `7`.
- Composite layer safety cap defaults to `32`. It is auto-raised to at least `maxAttachmentFusionCap + 1`, but that minimum is not enough once composites carry inherited layers: a donor composite contributes its whole layer list, so repeated composite fusion can exceed the fusion cap in stored layers. If you reach the cap, raise `attachmentFusion.maxLayers`, the anvil logs the exact layer count when it rejects.
- Composite lore shows `Layers: current/32`. This is the stored-layer count, separate from `Fusion: current/cap`.
- Composite lore also shows `Inherited: +N donor layers` and a `Stats:` delta for the composed recoil/spread/weight/ADS/damage contribution, so the upgrade can be verified without guessing.
- A donor's native stats become one inherited layer, and a donor composite contributes its whole stored layer list. Ceilings clamp the composed result, not a standalone attachment. Calibrate them above the strongest native single-attachment values so intended attachment behavior is preserved.
- Helpful reductions use a floor as well as a ceiling: the existing positive ceiling stops penalties, and the floor stops infinite beneficial stacking. Both are configurable under `attachmentFusion.statCeilings`.
- The layer cap is a safety/performance bound on stored modifier descriptors and item data, not a stat cap. Composite stat magnitude is still bounded by `attachmentFusion.statCeilings`. `MULTIPLICATIVE` pre-composes layers into one while `CUMULATIVE` keeps them separate and grows the layer list faster.
- Mode C rejects `EXTENDED_MAG`: extended magazines cannot be fused into composites since the capacity follows TaCZ's native level data.
- Fusion XP cost uses `limits.baseXpCost + outputCount * limits.xpPerFusion`, clamped to `limits.maxXpCost` (`39` by default, `300` with Easy Anvils or Apothic Enchanting). Current defaults: `baseXpCost 10`, `xpPerFusion 2` while welding costs `weldXpCost 10` per transferred part plus `multiAttachmentLayerXpCost 1` per stored composite layer and attachment composites cost `compositeXpCost 15` plus a compounding premium based on donor layers and stat terms (`compositeXpGrowth 1.08`, `compositeTermWeight 0.25`).
- Helpful composite reductions are floored: recoil can reach at most `85%` reduction, spread at most `90%`, ADS at most `50%` faster. The floor applies only to composites. Standalone native attachments keep their intended values.
- `effective_range`, `ammo_speed`, `rpm`, and `knockback` now have composite ceilings. Previously they were uncapped.
- Without an uncapper, the anvil cost is capped at `39` levels. With Easy Anvils or Apothic Enchanting detected, it can rise to `300`. High-layer composites should reach the available cap while the layer cap and stat floors remain the safety bounds beyond it.
- If an uncapper mod is loaded (default detection: `easyanvils`, `apothic_enchanting`), `limits.maxXpCost` rises to `limits.maxXpCostWithEasyAnvils` (`300`). Add other uncapper mod ids to `limits.anvilCostUncapMods`.

## Fusion modes

Each anvil input combination is toggled independently under `CONFIG.fusionModes`:

| Key | Mode | Default |
|---|---|---|
| `gunGun` | A: gun + gun | `true` |
| `gunAttachment` | B: gun + attachment weld | `true` |
| `attachmentAttachment` | C: attachment + attachment composite | `true` |

- All three modes ship enabled and are stable. Each is independently toggleable: set a key to `false` to disable that combination for your pack. Turning a combination off never affects items already made with it.
- Mode D (cap catalysts) is gated separately by `CONFIG.catalyst.enabled`.
- Disabling a mode only affects new anvil operations and existing fused items keep their stored data and remain catalyst-upgradable.

### Donor attachment welding (Mode A)

Gun+gun fusion carries over donor attachments in standard slot order: `SCOPE` → `MUZZLE` → `GRIP` → `STOCK` → `LASER` → `EXTENDED_MAG`. It skips locked, occupied, hidden/disallowed, dummy, and composite `EXTENDED_MAG` parts. Multi-attachment transfer unlocks when the donor or chassis reaches Fusion `10`, or when the gun has already earned the persistent unlock and survives later fusion. Below the gate, a high-cap gun with `multiAttachmentPartialFallback` can transfer a weighted subset based on fusion progress instead of only one part, and the rest are returned. At full unlock, every eligible compatible part transfers into an open slot and keeps its full stats. With `ejectOverflowAttachments` enabled, overflow or unsupported parts are returned to the player inventory when the result is taken. Each transferred part costs `weldXpCost` while composite parts add `multiAttachmentLayerXpCost` per stored layer.

A Jury-Rigged or welded overflow item is salvage only: Mode B rejects it as a new weld input. See [Glossary](../glossary.md).

Built-in attachment data does not automatically block a type: TaCZ also lists replaceable OEM/default parts there (for example, the AK-74M factory stock). Welds are gated by attachment type, not by the gun's item allow-list, so intentional off-whitelist welding still works.

The donor gun is consumed. Below the multi-attachment threshold without partial eligibility, only the first eligible part transfers and the others are consumed. With a high-cap partial path, a weighted subset transfers and the rest are returned. At full unlock, every eligible part transfers into an open slot. Overflow or unsupported parts are returned when the result is taken. Gun-level stats are transferred separately from donor attachments so a transferred part is not double-counted; use Mode B if you want to keep a part on the chassis without consuming the donor gun.

## Catalyst configuration

`CONFIG.catalyst.items` is gun-only while `CONFIG.catalyst.attachmentItems` is composite-only.

| Catalyst | Gun yield | Gun XP | Attachment yield | Attachment XP |
|---|---:|---:|---:|---:|
| Netherite Scrap | `+1`, max cap `10` | `10` | `+1`, max cap `4` | `10` |
| End Crystal | `+3` | `20` | not allowed | - |
| Netherite Block | `+5` | `28` | not allowed | - |
| Beacon | `+10` | `39` | not allowed | - |
| Netherite Ingot | not allowed | - | `+2`, max cap `7` | `25` |

- Full cap gains cost the listed XP and partial gains prorate XP.
- `requireAtCap` (default `true`): catalysts are only usable once the item is at its current fusion cap. Set `false` to allow pre-investing cap increases at any count (the pre-v1.0 behaviour).
- Catalyst lore shows the actual XP cost.

## Stat progression

`gunFusion.statCurveExponent` controls how quickly stats approach the level-scaled ceiling.

- Default exponent `0.72`: Lv. 10/20 is about 61% of the ceiling, and Lv. 20/20 reaches the full ceiling.
- Default `statTargets` (damage `80`, armor ignore `0.8`, headshot `2.75`, pierce `5.5`) are calibrated to the default TaCZ gun pack, so a fully fused gun lands just above the pack's best-in-class. Retune per pack by setting each target above that pack's highest bare value so no gun is left without headroom.
- `guaranteedStatShare` (default `0.25`) adds a floor per fusion.
- `donorLevelInheritance` default `0.75`: a maxed `20/20` donor pushes a base chassis toward `15/20` before catalysts instead of stopping at `10/20`.
- `donorBonusShare` default `0.50`: when the donor's effective stat is lower than the chassis, the output still inherits half of the donor's **earned** Kitbash bonus for damage, AP, headshot, and pierce. This prevents a maxed donor from being wasted on a higher-base chassis such as the M95. Base-stat advantage still uses `statShare`, the earned-bonus path does not double-count when the donor is already higher.
- `levelScaledStatCap: false` restores absolute ceilings.
- Existing bonuses above the current ceiling are never reduced.

## Enchantment merge

On gun+gun fusion the donor's enchantments are merged onto the output: donor-only enchantments are added, shared enchantments sum their levels, and the result is clamped to the enchantment's configured maximum. When Apothic Enchanting is installed, its per-enchantment maximum is used (e.g. Looting VIII), otherwise the vanilla cap applies. Merged enchantments save and sync normally. The anvil preview may not show them until the result is taken.

## Abilities

Abilities use **one-shot identity rolls** by default. Each ability is decided exactly once, at the first fusion that reaches its unlock level, and then recorded on the item. It is never rolled again, so a fused gun can finish with none, some, or all abilities.

- `abilities.rollMode`: `'identity'` (default) or `'legacy'` (old per-fusion chance accumulation).
- Unlock gates: `smartLock.minFusionCount` `1`, `explosive.minFusionCount` `15`, `explosive.emergent.minFusionCount` `15`, `elemental.minFusionCount` `9`.
- `abilities.maxActive` default `3`. `abilities.groups` prevents conflicts (Explosive/Elemental separate, SmartLock trajectory).
- Single-roll chances: `explosive.emergent.baseChance` `0.25`, `elemental.baseChance` `0.20`, each scaled by `categoryChanceMultipliers`. These are one-shot rolls, not guarantees. A miss is permanent.
- `explosive.donorChance` (`0.35`): a deliberate, separate path. Fusing a natively explosive donor rolls for Explosive Rounds where it shares the level 15 gate and is independent of the identity roll.
- Potency scales with the gun's **current** fusion level and is recalculated on every fusion (`abilities.powerScaling.perLevel` `0.05`, `maxMultiplier` `2.5`): Explosive radius/damage grow from their stored base. Elemental effect count grows with fusion level, adding one effect per `levelsPerExtraEffect` levels up to `maxEffects`. A placed effect set only gains effects as the gun levels.
- `smartLock`: categories, mode roll, range curve, target priority, hostiles-only, native skip IDs.

Native explosive and igniting guns are recognized from their gun data and attachments. Emulated Explosive/Elemental entries are removed if the output becomes natively explosive or igniting.

## Compatibility notes

- Pin TaCZ (and AMR, if used) to known-good versions and test before pack release.
- Standard six attachment slots only.
- Smart Lock can be configured to skip guns with native fire control.
- Gunsmith Lib airburst, proximity fuse, potion clouds, shields, and fire-control attachments are not yet inherited.
- TaCZ Attributes is not integrated yet.
- Single-player is the tested scope and this module is guarded off on dedicated servers by default.
- A fully maxed multi-slot composite build may approach display-zero recoil/spread and very high accuracy. This is intended late-endgame single-player progression after hundreds of fusion levels, DO NOT use it as a multiplayer balance baseline.
- A multiplayer variant with aggregate per-gun stat floors is a separate v2/v3 scope, not part of this release.

## Good to know

- Ability rolls are one-shot while stats and levels are deterministic.
- `requireAtCap` defaults to `true`, so catalysts cannot be pre-invested.
- All three fusion modes ship enabled. Disabling one only affects new operations.
- The one-time live reload in wildcard loot is separate from kitbash, kitbash module never triggers a reload.
- See [Good to Know](../good-to-know.md) for Luck/Looting, container rolls, and wildcard/ALI questions.

## Verification checklist

1. Reload or restart with the world closed and check `latest.log` for errors.
2. Fuse a base gun with a low donor.
3. Fuse a base gun with a heavily fused donor and verify `Inherited:`.
4. Test scrap stopping at cap `10`, end crystal/block/beacon gun caps, and attachment scrap/ingot caps.
5. Fire each ability and check `Ability:` lore.
6. Restart and verify levels, stats, abilities, and lore persist.
