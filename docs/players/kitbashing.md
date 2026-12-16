# Kitbashing for Players

Kitbashing turns the anvil into a gun workshop. Put compatible items in the two input slots and take the result. Both inputs are consumed.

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
| XP cap | `39` (`300` with Easy Anvils or Apothic Enchanting) |
| Smart Lock unlock | level `1` |
| Elemental Rounds unlock | level `9` |
| Explosive Rounds unlock | level `15` |

## What you can do

| Left | Right | Result |
|---|---|---|
| Gun | Gun | Transfers effective donor stats and levels into the chassis. A high-level donor carries over 75% of its fusion levels; from Fusion 10 (on the donor or chassis) or a persisted unlock, eligible donor attachments come along too. |
| Gun | Attachment | Welds the attachment into an open slot, including off-whitelist parts. |
| Attachment | Attachment | Combines same-type attachments into a layered composite. |

The left item is the base and the right item is the donor.

> **Donor attachments:** carried-over parts fill open slots in standard priority: `SCOPE` → `MUZZLE` → `GRIP` → `STOCK` → `LASER` → `EXTENDED_MAG`. At full multi-transfer, every eligible compatible part comes along with its stats. At full or partial transfer, with overflow ejection enabled, parts that do not fit or are unsupported are returned when you take the result. Occupied, locked, hidden-disallowed, and composite `EXTENDED_MAG` parts are skipped. Each transferred part costs weld XP, and composite parts add a per-layer surcharge. Below the gate, only the first eligible part transfers unless the gun has a high enough cap for partial transfer, which moves a weighted subset.

A loose ejected Jury-Rigged part cannot be re-welded with Mode B even if the target supports it. See the [Glossary](../glossary.md) for this and other terms.

A pack creator can disable gun+gun fusion, gun+attachment welding, or attachment+attachment composites independently. Disabling a mode only stops new operations; items already made with it keep working.

Extended magazines are the exception: they cannot be combined into composites. A magazine's capacity comes from TaCZ's native level data, not from fusion.

## Fusion level and caps

- Guns start with a fusion cap of `3`; attachments start at `2`.
- Default hard caps are `20` for guns and `7` for attachments.
- Fusing at the current cap stops until you use a catalyst. Catalysts are applied with the fused item on the left and the catalyst on the right.

### Gun catalysts

| Catalyst | Cap gain | XP | Rule |
|---|---|---:|---|
| Netherite Scrap | `+1` | `10` | Only below cap `10`, and cannot raise it beyond `10` |
| End Crystal | `+3` | `20` | Up to hard cap `20` |
| Netherite Block | `+5` | `28` | Up to hard cap `20` |
| Beacon | `+10` | `39` | Up to hard cap `20` |

### Attachment catalysts

| Catalyst | Cap gain | XP | Rule |
|---|---|---:|---|
| Netherite Scrap | `+1` | `10` | Up to cap `4` |
| Netherite Ingot | `+2` | `25` | Up to cap `7` |

Block, beacon, and end crystal are gun-only. If a catalyst would overshoot the cap, only the useful portion applies and the XP cost is prorated.

Since v1.0, catalysts work **only when the item is already at its current cap**; you cannot pre-invest cap increases. Fuse to the cap first, then apply a catalyst.

### Composite layer cap

A composite attachment stores each inherited stat modifier as a **layer**. The `Layers: current/32` lore line is that stored-layer count, separate from `Fusion: current/cap`.

- Fusing composite attachments adds the donor's entire layer list, so the count can jump by several layers at once.
- At `Layers: 32/32`, attachment + attachment fusion stops producing output even if `Fusion` still has room. The anvil logs the exact layer count when this happens.
- This is a safety limit on stored layers and item data, not a stat cap; stat magnitude is limited separately by the composite stat ceilings.
- A pack creator can raise `attachmentFusion.maxLayers`. `MULTIPLICATIVE` pre-composes layers into one and grows the list more slowly than `CUMULATIVE`.
- Composite lore also shows `Inherited: +N donor layers` and a `Stats:` line with the composed recoil, spread, weight, ADS, or damage change.
- Gun + gun fusion and gun + attachment welding do not use this cap.

### Inheritance, floors, and cost

- A donor's native attachment stats become inherited layers; a donor composite contributes its entire stored layer list.
- Composite stats are bounded in both directions. Penalty growth is capped, and helpful reductions have a floor: recoil can reach at most `85%` reduction, spread at most `90%`, and ADS at most `50%` faster. Standalone attachments are not affected.
- `effective_range`, `ammo_speed`, `rpm`, and `knockback` also have composite ceilings; previously they could stack without a bound.
- Composite XP grows with inherited layers and stat terms. A high-layer donor costs more than a single-layer donor, but the anvil caps at `39` levels without an uncapper or `300` with Easy Anvils/Apothic Enchanting. Beyond that, the layer cap and stat floors are the remaining safety bounds.
- If Easy Anvils or Apothic Enchanting is installed, the anvil maximum rises to `300` automatically. Add similar mod ids to `limits.anvilCostUncapMods` if needed.
- A fully maxed multi-slot composite build can still approach display-zero recoil/spread and very high accuracy. That is the intended late-endgame single-player outcome, not a multiplayer balance target. A multiplayer-specific variant with aggregate stat floors is separate v2/v3 scope.

## What fusion improves

- Transfers damage, armor pierce, headshot damage, pierce, spread, recoil, and chamber return.
- Stats grow toward level-scaled ceilings, not instantly to the absolute maximum.
- Each fusion also adds a guaranteed portion of the remaining headroom.
- Existing stats above the current level ceiling are kept; they wait for the ceiling to rise.
- A heavily fused donor can raise the output's starting level, so high-end donors are useful on a base gun.
- A donor with no transferable gain still advances the level and can roll abilities, showing `Level-up`.
- Enchantments merge: donor-only enchantments are added, and shared enchantments stack up to the enchantment's maximum level (chassis Looting III + donor Looting II = Looting V, capped at the configured maximum, e.g. Looting VIII with Apotheosis).

## Abilities

> **Gunsmith Lib 7.x is required for abilities.** Without it, fusion, welding, composites, catalysts, and stats still work, but Smart Lock, Explosive Rounds, and Elemental Rounds never appear. **AMR (Apotheosis: Modern Ragnarok)** is **not** required; it is an Apotheosis addon for gun enchantments and only affects enchantment compatibility and Projection Magic ammo behavior.

Fused guns can develop colored `Ability:` lines, but each ability is an identity, not a guarantee. A gun may end up with none, one, or several:

- **Smart Lock**: curves bullets toward a target. `aim` favors the crosshair while `nearest` favors the closest hostile. Available from the first fusion.
- **Explosive Rounds**: adds an impact explosion. Unlocks at fusion level `15`. A natively explosive donor can also roll for it once that level is reached.
- **Elemental Rounds**: adds on-hit effects such as fire, poison, weakness, slowness, or glowing. Unlocks at fusion level `9` and arrives with a set of effects.

Each ability is decided **once**, at the fusion that reaches its unlock level, and is final. A gun that misses never gets it, and reloading cannot reroll it. Rarer abilities make each fused gun's identity matter.

Abilities grow stronger with fusion level: Explosive radius and damage scale with level, and Elemental Rounds gain one extra effect at unlock and another every `4` levels up to `5`.

If the output is natively explosive (including through an explosive attachment such as a welded magazine), emulated Explosive Rounds are removed. Elemental Rounds also skip incendiary effects when the gun already ignites targets natively.

## Tooltip

Fused gear shows a compact `[KB]` block with chassis, donor, offense, chamber, spread, recoil, welded part, fusion level/cap, catalyst XP, and abilities. Older items restyle once when moved in an inventory.

## Practical tips

- Use a weak donor to level cheaply, and a strong donor when you want a real stat jump.
- Check the `Fusion: x/y` line before adding catalysts. Use scrap to reach gun cap `10`, then end crystals, blocks, or beacons for the final push (netherite ingots are for attachment composites).
- Keep a backup test world: fusion consumes both inputs.
