# Kitbashing for Players

Kitbashing turns the anvil into a gun workshop. Put compatible items in the two input slots and take the result.

**The one-sentence rule:** the left item is the base, the right item is the donor, both are used up, and the output gains stats, levels, or an attachment from the inputs.

## At a glance

| You put in | You get |
|---|---|
| Two guns | Stats, fusion levels, and eligible donor attachments transfer to the left gun |
| Gun + attachment | Welds an off-list attachment, or upgrades a locked/welded part in place |
| Two attachments of the same type | One composite attachment |
| Fused item + catalyst | Raises the fusion cap once the item is at its current cap |

- The **left gun** is the one that survives. The donor is consumed.
- Both inputs are consumed, so keep backups on a test world while experimenting.
- All modes are enabled by default. A pack or server config can turn some off.
- **Gunsmith Lib 7.x is required for abilities** (Smart Lock, Explosive Rounds, Elemental Rounds). **AMR (Apotheosis: Modern Ragnarok)** is not required for abilities. It only affects gun enchantments and Projection Magic.

## What you can do

- **Gun + gun:** transfer damage, armor pierce, headshot damage, pierce, ammo speed, spread, recoil, and chamber return, and advance the fusion level. Donor enchantments merge (donor-only enchantments are added. Shared enchantments sum up to their maximum).
- **Gun + attachment:** weld an off-list attachment into an open slot, or upgrade an existing locked/welded part in place. Normally mountable attachments (including scope riser/grip adapter parts) should be installed at the refit screen instead.
- **Attachment + attachment:** combine two same-type attachments into one composite with a single combined stat block, including extended magazines.
- **Catalyst:** raise the fusion cap of a fused gun or attachment. Catalysts only work when the item is **already at its current cap**, and raising a cap never lowers existing bonuses.
- **Loot-tier donor rules:** looted guns and attachments carry **UF/PF** and **A-UF/A-PF** tier markers that restrict which donors can combine (see below).

## Fusion level and caps

- Guns start with a fusion cap of **3** and can reach **20**.
- Unmarked and A-UF attachments start at **2** and can reach **7**. Rare A-PF attachments start at **2** and can reach **4**.
- PF guns start at fusion level 1 with cap 3 and can reach cap **7**.
- Fusion stops at the current cap until you add a catalyst.

### Gun catalysts

| Catalyst | Cap increase | XP cost | Notes |
|---|---:|---:|---|
| Netherite Scrap | +1 | 10 | Only up to cap 10 |
| End Crystal | +3 | 20 | Up to cap 20 |
| Netherite Block | +5 | 28 | Up to cap 20 |
| Beacon | +10 | 39 | Up to cap 20 |

### Attachment catalysts

| Catalyst | Cap increase | XP cost | Notes |
|---|---:|---:|---|
| Netherite Scrap | +1 | 10 | Up to cap 4 |
| Netherite Ingot | +2 | 25 | Up to cap 7 |

**Dragon heads** are the special catalyst for **Pre-Fused (PF) guns** and **A-PF attachments**: they raise their tier caps (PF up to 7, A-PF up to 4. 39 XP levels each by default). If a catalyst would go past the cap, only the useful part is applied and the XP cost is prorated.

### Composite attachments

- Attachment + attachment fusion keeps the left shell and stores one combined stat block. The tooltip shows a composite summary (`Composite: <n> donors`) separately from `Fusion: current/cap`. Older composites from before v2.1.0 may still show `Layers: <count>` until their next fusion converts them.
- Composites are limited by the fusion cap, not by a layer bar.
- Composite stats have their own safety limits: recoil reduction tops out at 90%, spread at 95%, ADS speed-up at 75%, and RPM changes cannot drop below half of the effective base value. Composites also cap range/ammo speed/RPM/knockback.
- Every fusion softens the donor-inherited penalties of a composite (for all tiers and unmarked attachments); the effect has a cap. The base shell's own stats are never weakened.
- Fusions that would make the composite no better (net-negative or no-gain results, such as fusing an attachment with an identical copy) are rejected with a short hint. Packs can allow them in configuration.
- Composite XP rises with the number of donors and stat terms.

## Loot tiers and donor rules

Looted guns and attachments can carry tiers:

- **Unfused (UF / A-UF)** --> the common tiered loot item with a small baked bonus (guns: 2–5% of base stats, attachments: 5–10%). UF guns fuse with UF guns. A-UF attachments fuse with A-UF attachments.
- **Pre-Fused (PF / A-PF)** --> rarer loot with a larger baked bonus (guns: 6–12%, attachments: 20–35%). PF guns start at level 1/cap 3, always come with attachments, and use dragon heads up to cap 7. A-PF attachments start at level 1, fuse with A-UF or unmarked attachments (never another A-PF), and use a smaller cap track (cap 2→4).
- **Unmarked** --> crafted and older attachments. They fuse with other unmarked attachments.

**Strict donor rules:**

- A PF gun accepts UF or unmarked donors. A UF gun accepts only UF donors while an unmarked gun accepts only unmarked donors.
- PF guns and legacy pre-v2 fused guns cannot be used as donors.
- Attachment pairs: unmarked + unmarked, A-UF + A-UF, A-PF + A-UF/unmarked. **A-PF + A-PF is never allowed**.
- Blocked pairs show a short reason hint over the anvil.

These rules only affect future fusions. Existing guns and attachments keep their stats and history. Tiered attachments have baked bonuses: helpful modifier sides get stronger, harmful penalties become less severe, numeric special effects improve, and boolean specials stay unchanged. A composite keeps the left shell's tier bonus plus a share of the donor's baked bonus.

## Inheritance, floors, and cost

- Fusion XP cost is `baseXpCost (10) + outputCount × xpPerFusion (2)`, capped at 39 levels normally, or 300 with Easy Anvils / Apothic Enchanting.
- Welding costs 10 levels per transferred part plus 1 per composite donor unit (a composite counts as its donors + 1).
- Composite fusion costs 15 levels plus a compounding premium based on donor count and stat terms.
- A high-level donor (default 75% level inheritance) gives the result a head start. A donor with weaker base stats still passes on half of its earned bonus.
- At fusion **10** (on the donor, the base, or once unlocked on the gun), all compatible donor attachments transfer. Below that, only the first compatible part transfers and the rest are used up. High-cap guns below 10 can partially transfer a weighted selection.
- Extra donor parts that do not fit or are unsupported are returned to your inventory when you take the result. Returned Jury-Rigged parts are salvage and cannot be re-welded, though an existing mounted locked/Jury-Rigged part can be upgraded in place.

## What fusion improves

Gun + gun fusion can transfer **damage, armor pierce, headshot damage, pierce, ammo speed, spread, recoil, and chamber return**. Stats grow gradually toward level-based ceilings. Early fusions feel meaningful and later ones taper off. Existing stats above a ceiling are kept until the ceiling rises.

The required **KB Helper companion mod** adds extra rewards on top of normal fusion:

- Extra magazine capacity from gun fusion (`Capacity:` line).
- Permanent reload, bolt, sprint, and draw/holster speed-ups (`Handling:` line).
- Hybrid magazine upgrades for fused extended magazines, using the higher tier's capacity and reload behavior.
- Anvil preview hints when a combination is blocked.
- Dynamic wildcard loot injection, loot-tier serials/stamping, HUD readability options, slot borders, and settings screens.

The companion is required for the addon to run. Missing or outdated companion versions disable the scripts with a clear log message. Existing companion bonuses on your items are preserved across companion updates.

## Abilities

Fused guns can roll abilities, but they are not guaranteed:

- **Smart Lock** --> from the first fusion. Bullets curve toward a target. It starts in `aim` mode (favors the crosshair). The first time the gun reaches the nearest-mode level (default **2**), its mode is rolled once: a success upgrades it to `nearest` (closest hostile) for good, and a miss keeps it in `aim` for good. Later fusions, welds, reloads, and donor guns never switch a decided mode.
- **Elemental Rounds** --> unlock at fusion level **9**. Adds on-hit effects such as fire, poison, weakness, slowness, or glowing.
- **Explosive Rounds** --> unlock at fusion level **15**. Adds an impact explosion. A natively explosive donor can also grant it once you reach that level.

Each ability is rolled **once** when its unlock level is reached and is permanent. Reloading or rejoining cannot reroll it. Higher fusion levels make abilities stronger (bigger explosions, more elemental effects). Advancing a gun's level by gun fusion or by welding an attachment triggers the same ability progression. Some abilities conflict or share groups; up to three can be active.

## Tooltip

Fused gear shows a compact `[KB]` block by default: serial/identity, a combined bonus summary, build summary, `Fusion: level/cap` (or `Level:` for PF gear), a composite summary when relevant, abilities, and a hint. A pack can switch the tooltip to a detailed breakdown (`loreDetail: 'full'`, best with scrollable tooltips). Hovering the anvil or holding Sneak there prints the paginated build record in chat.

## Practical tips

- Fuse to your current cap first, then use a catalyst --> catalysts do nothing early.
- Use common ammo/parts donors for cheap levels, and save strong donors for a big stat jump.
- Fuse unmarked with unmarked, A-UF with A-UF, and A-PF with A-UF or unmarked. Use dragon heads to raise PF and A-PF caps.
- Enchantments merge on gun fusion. The anvil preview may not show merged enchantments until you take the result.
- Check an old item's build record at an anvil if you are unsure where its stats came from.
- Keep a backup test world: fusion consumes both input items.
