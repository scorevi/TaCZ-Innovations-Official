# Wildcard Loot for Players

Wildcard Loot adds TaCZ guns and attachments to normal structure containers. No new blocks, items, or loot tables are required.

**The one-sentence rule:** each matching container loot-table generation has a **10%** chance to include a wildcard gun; if it does, the gun is picked from every installed gun pack, then an attachment count is rolled.

## Where it works

- Chests, barrels, crates, and shulker boxes in structure loot tables
- Modded container tables using common chest/barrel/crate/shulker path names
- Fishing, piglin bartering, archaeology, villager gifts, and similar special tables are excluded by default

The default chance is `10%` per matching container, so most containers are still normal loot. The chance is kept low on purpose so gunsmith crafting (guns, attachments, and ammo) stays the main way to gear up.

## What can drop

- A usable TaCZ gun with zero to six attachments
- Spare magazines for that gun
- A mix of common sidearms and rarer rifles, machine guns, snipers, and launchers
- Occasionally a **Jury-Rigged** attachment build with an off-spec part locked to the gun

A bare gun is by far the most common result; roughly seven in ten gun finds have no attachments at all, and a fully kitted six-attachment gun is a rare trophy.

## Why some sidearms look more "fully kitted"

TaCZ has six attachment slot types, but each gun only enables a subset. The generator rolls a count from `0–6` and clamps it to the gun's editable slots. Rolls above the cap fold into the maximum:

| Gun's editable slots | Bare | 1 attachment | Fully fitted |
|---|---:|---:|---:|
| 1 | 71.5% | 28.5% | 28.5% (1/1) |
| 2 | 71.5% | 12.5% | 16.0% (2/2) |
| 6 | 71.5% | 12.5% | 0.5% (6/6) |

So a 2-slot pistol is more likely to be fully fitted than a 6-slot rifle. That is intended, not a bug.

For the full slot-cap table and pack-creator details, see [Wildcard Loot odds](../pack-creators/wildcard-loot.md#odds).

## ALI and EMI odds

ALI/EMI shows the chance for **one specific bare model**, such as `0.03%`. That is the 10% gate divided across every installed gun and its attachment variants. The tables above answer "any gun" and "any pre-knitted gun"; ALI answers "this exact model." Installing more gun packs makes individual models rarer without changing the 10% chance of finding a gun.

## Jury-Rigged guns

Each filled slot has an independent **20%** chance to be off-spec, compounding to **36%** for 2 slots, **48.8%** for 3, **59.0%** for 4, **67.2%** for 5, and **73.8%** for 6.

Jury-Rigged parts are off-whitelist attachments that stay attached to their parent gun. The part is marked in the tooltip and stays locked through reloads. The rest of the gun remains yours to customize.

Off-spec parts only roll into slots the gun can actually mount (the same slots the refit screen shows as usable), and native/integral attachments are never used as jury-rig parts — so a Jury-Rigged gun always has a part you can see.

## Good to know

- **No Luck or Looting scaling.** The 10% gate and the 5% equipment bonus inside it are fixed.
- **Container rolls:** a single container is one 10% gate; a double chest whose halves generate separately gets two (about 19% for at least one); Lootr rolls independently per player on first open.
- **First launch:** generated loot may need a reload on first install; normal launches reuse the generated loot without extra steps.
- Loot is generated when a container is opened, so previously opened containers are not retroactively changed.

## Practical tips

- Check every chest, but do not expect a gun every time.
- Heavier and rarer gun types are intentionally less common.
- Spare magazines matter; guns do not arrive with infinite ammo.
- If a gun looks unusual, check its attachments before scrapping it.
- With Advanced Loot Info installed, wildcard loot is shown against the container's loot phase (chests, barrels, crates, shulkers). ALI shows which phase a container belongs to and which loot injections apply to it, not a per-structure chest breakdown.
