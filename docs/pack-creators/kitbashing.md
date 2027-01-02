# Kitbashing for Pack Creators

Anvil inputs consume both items and produce one output:

- Gun+gun transfers stats and levels.
- Gun+attachment welds or upgrades a locked part in place.
- Attachment+attachment composites.
- Catalysts raise the fusion cap.

Full key-by-key defaults: [Configuration Reference](config-reference.md#kitbashing).

## Requirements

- Minecraft 1.21.1 / NeoForge 21.1.x
- KubeJS 2101.7.x
- Native TaCZ 1.21.1, 1.2.x LTS (1.2.0+)
- **Required companion mod:** `tacz_innovations_kbhelper` (contract API v1, latest `0.2.33`) --> needed for capacity/handling/hybrid magazines, anvil preview hints, tiered loot, and stability; The scripts fail closed if it is missing or outdated.
- **Required for abilities:** Gunsmith Lib 7.x for Smart Lock, Explosive Rounds, and Elemental Rounds. Without it, fusion, welding, composites, catalysts, and stats still work, but ability rolls are unavailable. **AMR (Apotheosis: Modern Ragnarok)** is not required for abilities; It is an Apotheosis addon for gun enchantments.

No TaCZ JS dependency. Loot and mob-drop scripts are independent modules, but all shipped scripts require the companion mod.

## Baseline rules

- Gun fusion starts at `3` with a hard cap of `20`.
- Attachment caps come from the tier settings (`tiers.attachments`): unmarked and A-UF start at `2`, hard cap `7`; A-PF starts at `2`, hard cap `4`. Legacy fallbacks live under `limits` / `attachmentFusion`.
- Composite fusion stores one combined stat block limited by the fusion cap, not a layer cap. A composite carries a `Composite: <n> donors` count (own donors + 1 + the donor's donors).
- Composite lore shows `Composite: <n> donors` separately from `Fusion: current/cap`; older composites show `Layers: <count>` until their next fusion converts them. Stat deltas are recorded in the build history.
- A donor's native stats are merged into the composite's combined block (`attachmentFusion.donorShare`, default `1.0`, range `0..1.5`), and a donor composite carries its stored combined block. Stat ceilings clamp the composed result, not a standalone attachment; Calibrate them above the strongest native single-attachment values.
- Helpful reductions have a floor as well as the penalty ceiling so stacking cannot become infinite: recoil stops at `90%` reduction, spread at `95%`, ADS at `75%` faster, and RPM reductions cannot drop below `50%` of effective base (`attachmentFusion.statCeilings` / `rpmMinRatio`). Composite ceilings also cover `effective_range`, `ammo_speed`, `knockback`, explosion/movement/recoil-push specials, and more.
- `attachmentFusion.combineMode` is deprecated and accepted only for config compatibility. `attachmentFusion.rejectNoGain` (default `true`) rejects net-negative or zero-gain composites with an anvil hint (capacity/tier-only magazine results are exempt). `attachmentFusion.penaltyFloor` / `gainCap` (both `0` = off) cap the worst donor penalty and largest donor gain, and `attachmentFusion.penaltyRelief` (`enabled true`, `perFusion 0.10`, `maxRelief 0.50`) softens donor-inherited harmful modifiers per fusion. Legacy `maxLayers` keys remain only as a fallback for unmigrated old items.
- **Extended magazines can now be welded and composited** (real mags, stat-only level-0 conversion kits/ammo mods, and hybrids). Hybrid capacity percent/tier is applied through the required companion mod using the higher tier's capacity table and reload scripts.
- Fusion XP cost is `limits.baseXpCost + outputCount * limits.xpPerFusion`, clamped to `limits.maxXpCost` (`39` by default, `300` with Easy Anvils or Apothic Enchanting). Welding costs `weldXpCost 10` per transferred part plus `multiAttachmentLayerXpCost 1` per composite donor unit (a composite counts as its donors + 1). Attachment composites cost `compositeXpCost 15` plus a compounding premium based on donor count and stat terms (`compositeXpGrowth 1.08`, `compositeTermWeight 0.25`).
- If an uncapper mod is loaded (default detection: `easyanvils`, `apothic_enchanting`), `limits.maxXpCost` rises to `300`. Add other uncapper mod ids to `limits.anvilCostUncapMods`.

## Fusion modes

Each anvil input combination is toggled independently under `CONFIG.fusionModes`:

| Key | Mode | Default |
|---|---|---|
| `gunGun` | A: gun + gun | `true` |
| `gunAttachment` | B: gun + attachment weld | `true` |
| `attachmentUpgrade` | In-place upgrade of a locked/welded mounted part | `true` |
| `attachmentAttachment` | C: attachment + attachment composite | `true` |

- All modes ship enabled; Setting a key to `false` disables that combination for new operations only. Existing items keep working.
- Mode D (cap catalysts) is gated separately by `CONFIG.catalyst.enabled`.

### Donor attachment welding (Mode A)

- Donor attachments carry over in standard slot order: `SCOPE` → `MUZZLE` → `GRIP` → `STOCK` → `LASER` → `EXTENDED_MAG`.
- Locked, occupied, hidden/disallowed, and dummy parts are skipped. Extended magazines (including composites) are eligible for donor carry-over and composites; Hybrid capacity percent/tier is handled by the companion.
- Multi-attachment transfer unlocks when the donor or chassis reaches Fusion `10`, or when the gun has already earned the persistent unlock (which survives later fusion).
- At full unlock, every eligible compatible part transfers into an open slot and keeps its full stats.
- Below the gate, only the first eligible part transfers unless the gun's cap is high enough for `multiAttachmentPartialFallback`, which transfers a weighted subset based on fusion progress and returns the rest.
- At full or partial transfer, with `ejectOverflowAttachments` enabled, overflow or unsupported parts are returned to the player inventory when the result is taken; Otherwise unpicked parts are consumed.
- Each transferred part costs `weldXpCost`; Composite parts add `multiAttachmentLayerXpCost` per composite donor unit (a composite counts as its donors + 1).
- The donor gun is consumed. Gun-level stats transfer separately from donor attachments so a transferred part is not double-counted.
- **Strict tier donor rules** (below) apply to future fusions and are enforced for both guns and attachments; Blocked pairs show hints.

## Loot tiers (UF/PF and A-UF/A-PF)

- Gun tier defaults are read live from the required companion's config (`unfusedGuns` / `prefusedGuns`) and mirrored in `tiers.unfusedGuns` / `tiers.prefusedGuns`; KubeJS reads them via companion getters at call time.
- Attachment tier settings live in `tiers.attachments` (serial salt/prefixes, enabling, chance, caps, dragon-head cost, baked bonus ranges). The legacy `maxLayers` fields are deprecated and ignored for new composites.
- **Baked attachment bonuses:** helpful modifier sides are amplified and harmful penalty sides are reduced toward neutral by the rolled percentage; Numeric special effects are enhanced; Boolean specials stay unchanged. A composite keeps the left shell's tier/baked bonus plus a share of the donor's baked terms.
- **Strict donor rules:** PF gun chassis accepts UF or unmarked donors; UF chassis accepts UF only; Unmarked chassis accepts unmarked only; PF and legacy pre-v2 donors are blocked everywhere. Attachment pairs: unmarked+unmarked, A-UF+A-UF, A-PF+A-UF/unmarked; never A-PF+A-PF.
- Existing items are not rewritten by tier-rule changes.

## Catalyst configuration

`CONFIG.catalyst.items` is gun-only while `CONFIG.catalyst.attachmentItems` is composite-only (unmarked/A-UF). Dragon heads (`catalyst.dragonHeadItemId`) are the special catalyst for PF guns and A-PF attachments.

| Catalyst | Gun yield | Gun XP | Attachment yield | Attachment XP |
|---|---:|---:|---:|---:|
| Netherite Scrap | `+1`, max cap `10` | `10` | `+1`, max cap `4` | `10` |
| End Crystal | `+3` | `20` | not allowed | - |
| Netherite Block | `+5` | `28` | not allowed | - |
| Beacon | `+10` | `39` | not allowed | - |
| Netherite Ingot | not allowed | - | `+2`, max cap `7` | `25` |
| Dragon Head | PF guns up to cap `7` | `39` | A-PF up to cap `4` | `39` |

- Full cap gains cost the listed XP; Partial gains prorate XP. Catalyst lore shows the actual XP cost.
- `requireAtCap` (default `true`): catalysts are only usable once the item is at its current fusion cap. Set `false` to allow pre-investing cap increases at any count.

## Stat progression

`gunFusion.statCurveExponent` controls how quickly stats approach the level-scaled ceiling.

- Default exponent `0.70` with `curveBaseCapShare 0.60`: growth is smooth early and full ceiling at max level.
- Default `statTargets` (`damage 50`, `armorIgnore 0.90`, `headshot 3.5`, `pierce 4.0`, `ammoSpeed 1000`) plus `relativeGains` / `baseGrants` / `categoryMultipliers` are calibrated around multiple gun packs; Set targets above your pack's highest bare value so no gun is left without headroom.
- `guaranteedStatShare` (default `0.30`) adds a floor per fusion.
- `donorLevelInheritance` default `0.75`: a maxed `20/20` donor pushes a base chassis toward `15/20` before catalysts instead of stopping at `10/20`.
- `donorBonusShare` default `0.50`: when the donor's effective stat is lower than the chassis, the output still inherits half of the donor's earned Kitbash bonus for damage, AP, headshot, pierce, ammo speed, and composite donor baked terms.
- `levelScaledStatCap: false` restores absolute ceilings.
- Existing bonuses above the current ceiling are never reduced.

## Enchantment merge

- Donor-only enchantments are added.
- Shared enchantments sum their levels.
- The result is clamped to the enchantment's configured maximum.
- With Apothic Enchanting installed, its per-enchantment maximum is used (e.g. Looting VIII); Otherwise the vanilla cap applies.
- Merged enchantments save and sync normally. The anvil preview may not show them until the result is taken.

## Abilities

- Abilities use **one-shot identity rolls** by default.
- Each ability is decided exactly once, at the first gun fusion or attachment weld that reaches its unlock level, and recorded on the item.
- It is never rolled again, so a fused gun can finish with none, some, or all abilities.
- `abilities.rollMode`: `'identity'` (default) or `'legacy'` (old per-fusion chance accumulation).
- Unlock gates: `smartLock.minFusionCount` `1`, `explosive.minFusionCount` `15`, `explosive.emergent.minFusionCount` `15`, `elemental.minFusionCount` `9`.
- `abilities.maxActive` default `3`. `abilities.groups` defines conflict groups (Explosive/Elemental separate, SmartLock trajectory).
- Single-roll chances: `explosive.emergent.baseChance` `0.25`, `elemental.baseChance` `0.20`, each scaled by `categoryChanceMultipliers`. These are one-shot rolls, not guarantees; A miss is permanent.
- `explosive.donorChance` (`0.35`): a separate donor path. Fusing a natively explosive donor rolls for Explosive Rounds at the shared level 15 gate, independent of the identity roll.
- Potency scales with the gun's **current** fusion level and is recalculated on every fusion (`abilities.powerScaling.perLevel` `0.05`, `maxMultiplier` `2.5`): Explosive radius/damage grow from their stored base. Elemental effect count grows with fusion level, adding one effect per `levelsPerExtraEffect` levels up to `maxEffects`; A placed effect set only gains effects as the gun levels.
- `smartLock`: categories, range curve, target priority, hostiles-only, native skip IDs, and `modeRoll` for the one-shot `aim` → `nearest` upgrade. Guns start in `aim`; the roll happens once the first time a gun reaches `modeRoll.nearestMinFusion` (default `2`), and the result is locked for good (later fusions, welds, reloads, and donor guns never change it).
- If the output becomes natively explosive, emulated Explosive Rounds are removed.
- Elemental Rounds skip incendiary effects when the gun already ignites targets natively.

## Tooltip, history, and inspect

- `loreDetail`: `compact` (default) shows a readable summary; `full` shows the detailed breakdown (best with scrollable tooltips).
- `maxLoreLines` caps tooltip lines; Important ability/hint lines are preserved when trimming.
- `history.*` controls stored build history, recent tooltip lines, chat page size, donor snapshots, and anvil inspect gestures (`history.inspect.*`).
- Changing `loreDetail` restyles existing items on their next inventory update.

## Compatibility notes

- Pin TaCZ (and AMR, if used) to a supported 1.2.x LTS version and test before pack release.
- Standard six attachment slots only; TaczCharm adds a seventh slot not included.
- Smart Lock can be configured to skip guns with native fire control.
- Gunsmith Lib airburst, proximity fuse, potion clouds, shields, and fire-control attachments are not yet inherited.
- TaCZ Attributes is not integrated yet.
- Single-player is the tested scope and this module is guarded off on dedicated servers by default.
- A fully maxed multi-slot composite build may approach display-zero recoil/spread and very high accuracy. This is intended late-endgame single-player progression after hundreds of fusion levels, not a multiplayer balance baseline.

## Verification checklist

1. Install the matching companion jar, restart with the world closed, and check `latest.log` for no dependency/contract errors.
2. Fuse a base gun with a low donor and inspect the build record.
3. Fuse a base gun with a heavily fused donor and verify the fusion delta in the build record and the `Kitbash Transfer:` lore.
4. Test scrap stopping at cap `10`, end crystal/block/beacon gun caps, attachment scrap/ingot caps, and dragon-head PF/A-PF caps.
5. Open a fresh chest and confirm UF/PF and A-UF/A-PF tiered loot; test blocked donor hints.
6. Fuse two same-type attachments and verify `Composite: 1 donor`, then fuse an identical copy and confirm it is rejected with a hint.
7. Fire each ability and check `Ability:` lore.
8. Restart and verify levels, stats, abilities, history, and lore persist.
