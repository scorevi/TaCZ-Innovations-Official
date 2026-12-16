# Wildcard Loot for Players

Wildcard Loot adds TaCZ guns and attachments to normal structure containers. No new blocks, items, or loot tables are required.

## Where it works

- Chests, barrels, crates, and shulker boxes in structure loot tables
- Modded container tables using common chest/barrel/crate/shulker path names
- Fishing, piglin bartering, archaeology, villager gifts, and similar special tables are excluded by default

The default chance is `10%` per matching container, so most containers are still normal loot. The chance is kept low on purpose so gunsmith crafting (guns, attachments, and ammo) stays the main way to gear up.

## What can drop

- A usable TaCZ gun with zero to six attachments
- Spare magazines for that gun
- A mix of common sidearms and rarer rifles, machine guns, snipers, and launchers
- Occasionally a **Jury-Rigged** build with an off-spec part locked to the gun

A bare gun is by far the most common result. Roughly seven in ten gun finds have no attachments at all, and a fully kitted six-attachment gun is a rare trophy.

## Why some sidearms look more "fully kitted"

TaCZ has six attachment slot types, but each gun enables only a subset. The generator rolls a count from `0-6` and clamps it to the gun's editable slots. Rolls above the cap fold into the maximum:

| Gun's editable slots | Bare | 1 attachment | Fully fitted |
|---|---:|---:|---:|
| 1 | 71.5% | 28.5% | 28.5% (1/1) |
| 2 | 71.5% | 12.5% | 16.0% (2/2) |
| 6 | 71.5% | 12.5% | 0.5% (6/6) |

So a 2-slot pistol is more likely to be fully fitted than a 6-slot rifle. That is intended: a sidearm has fewer places for parts to go, so high-count rolls collapse into its maximum. For the full slot-cap table, see [Wildcard Loot odds](../pack-creators/wildcard-loot.md#odds).

## ALI and EMI odds

ALI/EMI shows the chance for **one specific bare model**, such as `0.03%`. That is the 10% gate divided across every installed gun and its attachment variants. The table above answers "any gun" and "any pre-knitted gun" while ALI answers "this exact model." Installing more gun packs makes individual models rarer without changing the 10% chance of finding a gun.

## Jury-Rigged guns

Each filled slot has an independent **20%** chance to be off-spec, compounding to **36%** for 2 slots, **48.8%** for 3, **59.0%** for 4, **67.2%** for 5, and **73.8%** for 6.

Jury-Rigged parts are off-whitelist attachments that stay attached to their parent gun. The part is marked in the tooltip and stays locked through reloads. The rest of the gun remains yours to customize. Off-spec parts only roll into slots the gun can actually mount, and native/integral attachments are never used as Jury-Rigged parts, so a Jury-Rigged gun always has a part you can see.

## Practical tips

- On a fresh install, generated loot may need a reload once; normal launches reuse it.
- Check every chest, but do not expect a gun every time.
- Heavier and rarer gun types are intentionally less common.
- Spare magazines matter; guns do not arrive with infinite ammo.
- If a gun looks unusual, check its attachments before scrapping it.
- With Advanced Loot Info installed, wildcard loot is shown against the container's loot phase (chests, barrels, crates, shulkers).