# Mob Ammo Drops for Players

Mob Ammo Drops keeps you fighting by making hostile mobs drop ammo for the guns you actually carry and it favors the calibers in your hotbar, not the spares buried in a backpack.

**The one-sentence rule:** each hostile kill credited to you has a **20%** chance to drop ammo for one of your carried calibers while guns on the hotbar are weighted higher, and the amount scales with how empty that caliber is.

## When it triggers

- A hostile mob dies.
- The kill is credited to you (a real player). Mobs that die to fire, falling, lava, thorns with no attacker, or other mobs do not drop ammo for you.
- You are carrying at least one TaCZ gun with a real ammunition type.
- Normal mob loot is enabled (the `doMobLoot` game rule is on).

Each kill rolls the base drop chance of `20%`. That chance is spread across the calibers you carry, so the total amount of ammo you find stays roughly the same no matter how many guns you bring, it just decides *which* caliber you get.

## What influences the drop

- **Carried guns anywhere in the inventory count.** Hotbar calibers are weighted heavily: `heldGunWeightMultiplier 4×` × `hotbarPriority 2×` = **8×** while that caliber is not overstocked, and **3×** when it is stocked. A gun in a backpack still supplies its caliber.
- **What you actually need.** A caliber you are running low on (including what is loaded in the magazine) is prioritized. A caliber you have already stockpiled is deprioritized. A nearly empty gun is the most likely to receive a drop.
- **Magazine counts as supply.** Rounds currently loaded in a gun count as partial reserve, so a gun with a full magazine but no spare ammo is treated as *low*, not *empty*.
- **Backpacks, shulkers, and Curios** count toward your carried guns and reserves when the pack enables scanning. Curios worn-slot scanning requires the Curios mod. Carried-container scanning works with Sophisticated Backpacks/Storage and other supported containers. Without those optional mods, only the main inventory and vanilla shulkers are scanned.
- **Infinite-reload guns** are treated as self-sustaining and do not hog the ammo pool.
- **Special weapons are skipped.** Melee gear, throwables, and device-style weapons (grapple hooks, energy cells, flare/fuel gadgets, and magazine-count curios like the Opti) are not real firearms, so their "ammo" never drops. Only calibers used by at least one real magazine-fed gun are eligible.
- **Projection Magic.** A caliber stops dropping when *every* gun you carry of it has Apotheosis Modern Ragnarok's **Projection Magic** (it recycles its own bullets). A second gun of the same caliber without Projection Magic keeps the caliber in the pool.
- **Expensive calibers are rarer.** Hard-to-craft ammunition (snipers, anti-materiel rounds, explosives, rockets) drops less often than common pistol and rifle rounds. Mob ammo should top you up, not replace your ammo crafting.

## What you receive

- A stack of the correct ammo item for one of your carried guns.
- The amount is **10%-50% of the drop ceiling**. The ceiling is the smaller of the ammo's max stack size and the gun's magazine-based cap (`maxAmmo × maxDropMags`), with a per-magazine floor for tiny guns.
- The amount scales up when you are low and down when you are stocked, and is capped so a single kill never floods your inventory.
- A single kill can occasionally supply **two** different calibers at once, but never more than two.
- Single-shot weapons still receive a small usable drop instead of one round or nothing.

## Killing without a gun

Ammo drops come from the calibers your carried guns use. Killing with a melee weapon, a spell, or your fists does not drop ammo by default. A pack creator can enable a filtered general pool, but even then it never drops placeholder or device "ammo."

## Good to know

- **No Looting or Luck scaling.** A final hit with a Looting sword does not multiply the ammo drop. The 20% check and the size range are fixed.
- **Hotbar is a weight, not a requirement.** A gun in any inventory slot supplies its caliber while the hotbar calibers get the combined 8× preference (3× when stocked).
- **Recipe cost changes rarity, not stack size.** Expensive calibers are chosen less often. The 10%-50% range is a share of the drop ceiling.
- Backpack and Curios scanning depends on `scanBackpacksAndCurios` (on by default).

## Practical tips

- Carry the gun whose ammo you want to find and keep it in your hotbar for the weighting bonus.
- If a caliber is already well stocked, expect other calibers to drop instead.
- Keep an eye on your reserve: the emptiest gun is the one that gets helped first.
- Fused guns count as normal carried guns. Their ammo type is read from the chassis.
- Sniper, anti-materiel, and explosive ammo is intentionally rarer from mobs. Craft these for reliable supply.
