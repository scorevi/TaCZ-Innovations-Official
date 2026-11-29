# Ammo Fusion for Players

Ammo Fusion turns ammo you no longer use into ammo for the guns you are carrying, using a **fletching table** as the workbench.

## How to use it

1. Hold the ammo you want to spend in your **main hand**.
2. Put the target in your **offhand** --> either the exact ammo you want, or a gun that uses it.
3. Look at a **fletching table** to see a live preview of the trade.
4. **Right-click** the table to convert a small amount. **Sneak + right-click** to convert as much as fits.

If your offhand is empty, the table picks the caliber you are most short on — the one with the biggest missing reserve among the guns you carry (roughly six magazines per caliber by default).

## The preview

Aiming at the table shows what will happen before you commit: what it consumes, what it produces, and both the tap and sneak amounts. If you do not have enough source ammo, it tells you how much is needed for one round.

## "Hold target ammo or a gun in your offhand"

This message means auto mode found nothing to fill: every carried caliber is already at or above its comfortable stock. It does **not** mean the table failed to read your backpack. If your backpack is already loaded with ammo, this is the intended result.

To convert surplus anyway, choose the target explicitly then put the target ammo, or a gun that uses it, in your offhand.

## What to expect

- Every conversion is **lossy**. You always get slightly less value than you put in.
- It uses your **whole stockpile** of the held caliber: main inventory first, then backpacks and shulkers carried in your inventory. Ammo worn in Curios slots does not count as stock.
- It stops instead of flooding your inventory with overflow (pack creators can enable `dropOverflow` to drop excess fused ammo on the ground instead).
- Results are posted to **chat** so they are readable after the fact.
- Backpack and shulker ammo counts as stock, so a full backpack can make auto mode report "no target".
- Turning special/explosive ammo into normal rounds is expensive. Auto mode skips those calibers, but you can still choose them explicitly in the offhand.

## Tips

- Melt surplus pistol/SMG ammo into what your current loadout actually uses.
- Hold the target **gun** in your offhand to make ammo for a caliber you have none of.
- A fletching table has no other survival use, so one makes a fine dedicated station.
- The rate follows the pack's own ammo recipes: expensive ammo takes much more source ammo to make.

## Limits

- Only the main-hand interaction works. Right-clicking with the offhand is ignored.
- TaCZ ammo boxes count as stock but are not drawn from. Loose and stored ammo is.
- Auto mode only picks a caliber that is **below** its comfortable stock. A backpack full of ammo is supposed to produce "no target". Choose the target in the offhand instead.
- Auto mode ignores calibers whose only carried guns are infinite-reload, and it never targets the caliber you are holding.
