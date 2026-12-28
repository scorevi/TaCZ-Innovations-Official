# Mob Ammo Drops for Players

Mob Ammo Drops keeps you fighting by making hostile mobs drop ammo for the guns you actually carry, favoring the calibers in your hotbar.

## When it triggers

- A hostile mob dies, and the kill is credited to you. Deaths from fire, falling, lava, thorns with no attacker, or other mobs do not drop ammo for you.
- The weapon that lands the kill does not matter. A sword, another mod's gun, a spell, or your fists can still trigger drops for the TaCZ gun you carry.
- You are carrying at least one TaCZ gun with a real ammunition type.
- Normal mob loot is enabled (the `doMobLoot` game rule is on).
- Each kill has a `20%` chance to drop ammo for one of your carried calibers.
- The caliber is chosen by the weights below, so the total chance stays anchored at 20% rather than growing with every gun you carry.

## What influences the drop

- **Carried guns anywhere in the inventory count.** A gun in a backpack still supplies its caliber.
- **Hotbar guns get a big lean.** Hotbar calibers weigh `8×` while not overstocked (`heldGunWeightMultiplier 4×` × `hotbarPriority 2×`) and `3×` when stocked.
- **What you actually need.** A caliber you are running low on (including rounds loaded in the magazine) is prioritized; a stockpiled caliber is deprioritized. A nearly empty gun is the most likely to receive a drop.
- **Magazine counts as supply.** Rounds loaded in a gun count as partial reserve, so a gun with a full magazine and no spare ammo counts as low, not empty.
- **Backpacks, shulkers, and Curios** count toward carried guns and reserves when scanning is enabled. Curios worn-slot scanning requires the Curios mod; carried-container scanning works with Sophisticated Backpacks/Storage and other supported containers. Without those optional mods, only the main inventory and vanilla shulkers are scanned.
- **Infinite-reload guns** are treated as self-sustaining and do not hog the ammo pool.
- **Special weapons are skipped.** Melee gear, throwables, and device-style weapons are not real firearms, so their ammo never drops as loose rounds. This includes grapple hooks, energy cells, flare gadget ammo, and magazine-count curios like the Opti. Fuel-fed blaster ammo drops as a single item per successful drop.
- **Projection Magic.** A caliber stops dropping when every gun you carry of it has **Projection Magic** from **Apotheosis: Modern Ragnarok (AMR)** (it recycles its own bullets). A second gun of the same caliber without Projection Magic keeps the caliber in the pool.
- **Expensive calibers are rarer.** Hard-to-craft ammunition (snipers, anti-materiel rounds, explosives, rockets) drops less often than common pistol and rifle rounds. Mob ammo should top you up, not replace ammo crafting.

## What you receive

- A stack of the correct ammo item for one of your carried guns.
- The amount is **10%-50% of the drop ceiling**.
- The ceiling is the smaller of the ammo's max stack size and the gun's magazine-based cap (`maxAmmo × maxDropMags`), with a per-magazine floor for tiny guns.
- The amount scales up when you are low and down when stocked, capped so a single kill never floods your inventory.
- A single kill can occasionally supply **two** different calibers, but never more than two.
- Single-shot weapons still receive a small usable drop instead of one round or nothing.

## Killing without a gun

- Ammo drops come from the calibers your carried guns use.
- You do not need to hold the gun or land the kill with it — carrying a TaCZ gun anywhere is enough.
- If you carry no TaCZ gun, kills do not drop ammo by default.
- A pack creator can enable a filtered general pool, but even then it never drops placeholder or device ammo.

## Practical tips

- Carry the gun whose ammo you want and keep it in your hotbar for the weighting bonus.
- If a caliber is already well stocked, expect other calibers to drop instead.
- Keep an eye on your reserve: the emptiest gun gets helped first.
- Fused guns count as normal carried guns; their ammo type is read from the chassis.
- Sniper, anti-materiel, and explosive ammo is intentionally rarer from mobs. Craft these for reliable supply.
