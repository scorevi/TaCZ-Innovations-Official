# Ammo Fusion for Players

Ammo Fusion turns ammo you no longer use into ammo for the guns you are carrying, using a **Fletching Table** as the workbench.

## Usage Tutorial

1. Hold the ammo you want to spend in your **main hand**.
2. Put the target in your **offhand**, either the exact ammo you want or a gun that uses it.
3. Look at a **Fletching Table** to see a live preview of the trade.
4. **Right-click** the table to convert a small amount and **sneak + right-click** to convert as much as fits.

> If a fletching-table GUI mod (e.g. **Confluence: Otherworld**) is installed, plain right-click opens that mod's menu. Ammo Fusion then uses **sneak + right-click**: the **top** face converts a full batch and the **sides** convert one step at a time (pack creators can swap that).

When your offhand is empty, auto mode picks the caliber you are most short on:

- It chooses the largest missing reserve among your carried guns (roughly six magazines per caliber by default).
- If every carried caliber is already at or above that stock, it tells you to **hold target ammo or a gun in your offhand**.
- That message is expected when your backpack is full; it does not mean the table failed to read your backpack.
- To convert surplus anyway, place the target ammo or a gun that uses it in your offhand.

## The preview

- Aiming at the table shows what it consumes, what it produces, and both the tap and sneak amounts.
- With a fletching-table GUI mod installed, it shows the current face's mode.
- If you do not have enough source ammo, it tells you how much is needed for one round.

## What to expect

- Every conversion is **lossy**: you always get slightly less value than you put in.
- The conversion rate follows the pack's own ammo crafting recipes, so expensive calibers take much more source ammo. Custom/unpriced ammo is blocked unless the pack explicitly sets a value for it.
- It uses your **whole stockpile** of the held caliber: main inventory first, then backpacks and shulkers carried in your inventory. Curios are **not** counted as ammo stock.
- Optional: Sophisticated Backpacks/Storage (or another supported carried container) enables carried-container scanning; without it, only the main inventory and vanilla shulkers are scanned.
- TaCZ ammo boxes count as stock, but ammo is not drawn out of them.
- It stops instead of flooding your inventory with overflow; pack creators can enable `dropOverflow` to drop excess fused ammo on the ground instead.
- Results are posted to **chat** so they are readable after the fact.
- Turning special/explosive ammo into normal rounds is expensive while auto mode skips those calibers, but you can still choose them explicitly in the offhand.
- Only the **main-hand** interaction is consumed; right-clicking with the offhand is ignored.
- Auto mode never targets the caliber you are holding, calibers whose only carried guns are infinite-reload, steep/forbidden groups, or excluded ammo.
- Ammo types with a stack size above 99 are not convertible; produced stacks are capped to stay save-safe.

## Tips

- Melt surplus pistol/SMG ammo into what your current loadout actually uses.
- Hold the target **gun** in your offhand to make ammo for a caliber you have none of.
- A Fletching Table has no other survival use, so one makes a fine dedicated station.
