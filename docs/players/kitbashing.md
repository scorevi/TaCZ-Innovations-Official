# Kitbashing for Players

Kitbashing turns the anvil into a gun workshop. Put compatible items in the two input slots and take the result.

**The one-sentence rule:** the left item is the base, the right item is the donor, both are consumed, and the output gains stats, levels, or an attachment based on the inputs.

## At a glance

| Thing | Default |
|---|---:|
| Gun base fusion cap | `3` |
| Gun hard cap | `20` |
| Attachment base cap | `2` |
| Attachment hard cap | `7` |
| Fusion XP | `10` base, `+2` per level |
| Weld XP | `10` |
| Composite XP | `15` |
| XP cap | `39` (`300` with Easy Anvils/Apothic Enchanting) |
| Smart Lock unlock | level `1` |
| Elemental Rounds unlock | level `9` |
| Explosive Rounds unlock | level `15` |

The detailed tables below explain the exact catalyst costs and ability behavior.

## What you can do

| Left | Right | Result |
|---|---|---|
| Gun | Gun | Transfers effective donor stats into the chassis. A high-level donor carries over 75% of its fusion levels, and a donor whose base stat is lower still contributes part of its earned Kitbash bonus. From donor fusion count `10`, every eligible donor attachment is carried over. |
| Gun | Attachment | Welds the attachment into an open slot, including off-whitelist parts. |
| Attachment | Attachment | Combines same-type attachments into a layered composite. |

The left item is the base. The right item is the donor. Both are consumed.

> **Donor attachment warning:** a gun+gun fusion carries over donor attachments into open slots in `SCOPE` → `MUZZLE` → `GRIP` → `STOCK` → `LASER` → `EXTENDED_MAG` order. The 10-point gate is met by the **donor or the chassis**, or by a gun that has already unlocked multi-transfer; the unlock persists through later fusion. Below the gate without a high-cap partial path, only the first eligible part is carried over and the rest are consumed. At 10+, every eligible compatible part is carried over and each keeps its full stats; donor parts that do not fit or are unsupported are ejected back to you when you take the result. A high-cap gun below 10 transfers a weighted subset instead of one part, then returns the rest. Occupied, locked, dummy, hidden-disallowed, and composite `EXTENDED_MAG` parts are skipped. Each carried part costs weld XP while composite parts add a per-layer surcharge.

Jury-Rigged parts may be returned as salvage, but a loose ejected Jury-Rigged part cannot be re-welded with Mode B even if the target supports it. See the [Glossary](../glossary.md) for this and other terms.

Gun + gun, gun + attachment welding, and attachment + attachment composites are all available by default. A pack creator can disable any combination, so a pack may turn some off. Turning a combination off never changes items you already made with it. They keep working exactly as before.

Extended magazines are the exception: they cannot be combined into composites. A magazine's capacity comes from TaCZ's native level data, not from fusion.

## Fusion level and caps

- Guns start with a fusion limit of `3` while attachments start at `2`.
- The default hard gun limit is `20` while the attachment limit is `7`.
- Fusing at the current limit stops until you use a catalyst.
- Catalysts are applied with the fused item on the left and the catalyst on the right.

### Gun catalysts

| Catalyst | Cap gain | XP | Rule |
|---|---|---|---|
| Netherite Scrap | `+1` | `10` | Only while the gun cap is below `10`, you cannot raise it beyond `10` |
| End Crystal | `+3` | `20` | Up to hard cap `20` |
| Netherite Block | `+5` | `28` | Up to hard cap `20` |
| Beacon | `+10` | `39` | Up to hard cap `20` |

### Attachment catalysts

| Catalyst | Cap gain | XP | Rule |
|---|---|---|---|
| Netherite Scrap | `+1` | `10` | Up to cap `4` |
| Netherite Ingot | `+2` | `25` | Up to cap `7` |

Block, beacon, and end crystal are gun-only. If a catalyst would overshoot the cap, only the useful portion applies and the XP cost is prorated.

Since the v1.0 baseline, catalysts are used **only after the item is already at its current fusion cap**, you can no longer pre-invest cap increases early. Fuse to the cap first, then apply a catalyst to raise it.

### Composite layer cap

A composite attachment stores every inherited stat modifier as a **layer**. The `Layers: current/32` line in its lore is that stored-layer count, and it is separate from `Fusion: current/cap`.

- Fusing composite attachments adds the donor's entire layer list, so the count can jump by several layers at once.
- At `Layers: 32/32`, attachment + attachment fusion stops producing output even if `Fusion` still has room. The anvil logs the exact layer count when this happens.
- The cap is a safety/performance limit on stored layers and item data, not a stat cap. Stat magnitude is limited separately by the composite stat ceilings.
- A pack creator can raise `attachmentFusion.maxLayers`. `MULTIPLICATIVE` combine mode pre-composes layers into one and grows the list more slowly than `CUMULATIVE`.
- Composite lore also shows `Inherited: +N donor layers` and a `Stats:` line with the composed recoil, spread, weight, ADS, or damage change contributed by the donor, so you can verify the upgrade.
- Gun + gun fusion and gun + attachment welding do not use this cap.

### Inheritance, floors, and cost

- A donor's native attachment stats become inherited layers. A donor composite contributes its entire stored layer list.
- Composite stats are bounded in both directions: penalty growth is capped, and helpful reductions have a floor. Recoil can reach at most `85%` reduction, spread at most `90%`, and ADS at most `50%` faster. A standalone attachment is not affected.
- `effective_range`, `ammo_speed`, `rpm`, and `knockback` also have composite ceilings and back then previously they could stack without a bound.
- Composite XP compounds with inherited layers and stat terms. A high-layer donor costs more than a single-layer donor, but the anvil caps at `39` levels without an uncapper, or `300` with Easy Anvils/Apothic Enchanting. Beyond that, the layer cap and stat floors are the remaining safety bounds.
- If an anvil-uncap mod such as Easy Anvils or Apothic Enchanting is installed, the configured anvil maximum rises automatically to `300` levels. Add similar mod ids to `limits.anvilCostUncapMods` if needed.
- A fully maxed multi-slot composite build can still approach display-zero recoil/spread and very high accuracy. That is the intended late-endgame single-player outcome after hundreds of fusion levels and thousands of in-game days. It is not a multiplayer balance target.
- This balance is single-player only. A multiplayer-specific variant with aggregate stat floors is a separate v2/v3 scope, not part of this release.

## What fusion improves

Fusion can transfer damage, armor pierce, headshot damage, pierce, spread, recoil, and chamber return. Donor attachments are carried into open slots. From donor fusion count or level `10`, all eligible parts can transfer.

- Stats grow toward level-scaled ceilings, not instantly to the absolute maximum.
- Each fusion also adds a guaranteed portion of the remaining headroom.
- Existing stats above the current level ceiling are kept, they simply wait for the ceiling to rise.
- A heavily fused donor can raise the output's starting level, so high-end donors are worth using on a base gun.
- A donor with no transferable gain still advances the level and can roll abilities, showing `Level-up`.
- Enchantments merge: enchantments only the donor has are added, and enchantments both guns share stack up to the enchantment's maximum level (chassis Looting III + donor Looting II = Looting V, capped at the configured max, e.g. Looting VIII with Apotheosis).

## Abilities

> **Gunsmith Lib 7.x is required for abilities.** Without it, fusion, welding, composites, catalysts, and stats still work, but Smart Lock, Explosive Rounds, and Elemental Rounds never appear. **AMR (Apotheosis: Modern Ragnarok)** is **not** required for abilities, it is an Apotheosis addon for gun enchantments and only affects enchantment compatibility and Projection Magic ammo behavior.

Fused guns can develop colored `Ability:` lines, but an ability is an identity, not a guarantee. A fused gun may end up with none, one, or several:

- **Smart Lock**: curves bullets toward a target. `aim` favors the crosshair while `nearest` favors the closest hostile. Available from the first fusion.
- **Explosive Rounds**: adds an impact explosion. Unlocks at fusion level `15`. A natively explosive donor can also grant it on a roll once that level is reached.
- **Elemental Rounds**: adds on-hit effects such as fire, poison, weakness, slowness, or glowing. Unlocks at fusion level `9` and arrives with a set of effects.

Each ability is decided **once**, at the fusion that reaches its unlock level, and is final. A gun that misses never gets it, and reloading cannot reroll it. Rarer abilities make each fused gun's identity matter.

Abilities grow stronger the further you fuse: a higher-level gun detonates harder (Explosive radius/damage scale with fusion level) and holds more Elemental effects (one at unlock, then one more every few levels).

Native explosive or igniting guns do not stack the emulated equivalent. A welded explosive magazine replaces emulated Explosive Rounds.

## Tooltip

Fused gear shows a compact `[KB]` block with chassis, donor, offense, chamber, spread, recoil, welded part, fusion level/cap, catalyst XP, and abilities. Older items restyle once when moved in an inventory.

## Good to know

- Fusion stats and levels are deterministic. Only **abilities** are one-shot random rolls.
- A gun that misses an ability at its unlock level never gets that ability later, reloading does not reroll it.
- Catalysts only work once the item is at its current cap (`requireAtCap` is on by default).
- A disabled fusion mode stops new fusions of that type but never changes items already made with it.
- Keep a backup test world: fusion consumes both inputs.

## Practical tips

- Use a weak donor to level cheaply, and use a strong donor when you want a real stat jump.
- Check the `Fusion: x/y` line before adding catalysts.
- Composite attachments also show `Layers: x/32`. That is the stored-layer safety cap, separate from the fusion cap.
- Use scrap to reach gun cap `10`, then end crystals, blocks, or beacons for the final push (netherite ingots are for attachment composites).
- Remember catalysts only work once the item is already at its cap.
- Keep a backup test world: fusion consumes both input items.
