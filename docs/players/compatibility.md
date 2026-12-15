# Compatibility Modules for Players

TaCZ Innovations ships a few small compatibility modules next to the main scripts. They change nothing on their own; each one only smooths over a specific interaction with another mod, and each is fully optional. You can install all of them, some of them, or none.

**The one-sentence rule:** these modules prevent enchantment/reload disconnects and keep ALI's loot view accurate; they do not add or change gameplay.

## What each module does

| Module | What it fixes |
|---|---|
| `tacz_enchant_compat.js` | Keeps enchanted items from crashing the game when the game reloads. Works for any enchantment. |
| `tacz_amr_compat.js` | Keeps **Apotheosis Modern Ragnarok (AMR)** enchantments on guns from disconnecting you. |
| `tacz_ali_compat.js` | Verifies the wildcard loot modifier and addon table are present for **Advanced Loot Info (ALI)** and logs drift. It is diagnostic only; ALI itself does the display. |

You do not need to configure anything. The ALI and AMR modules check whether their mod is installed and quietly do nothing if it is not; the enchantment module has no mod dependency and runs whenever an enchanted item needs repairing.

> **AMR is not required for fusion abilities.** Smart Lock, Explosive Rounds, and Elemental Rounds require **Gunsmith Lib 7.x**. AMR (**Apotheosis: Modern Ragnarok**) is an Apotheosis addon that makes TaCZ guns enchantable and adds gun enchantments such as Projection Magic; it only affects enchantability, enchantment stability, and Projection Magic ammo behavior.

## Enchanted guns should not crash you anymore

Enchantments in modern Minecraft are stored by reference. When the game reloads its data (a `/reload`, or a script change while playing), an item that was already loaded can end up pointing at an enchantment reference the game can no longer find. The next time the game sends your inventory to the client, it fails and disconnects with a message like `Failed to encode packet` or `Can't find id for 'Reference{...}'`.

- `tacz_enchant_compat.js` repairs any affected enchanted item automatically — on login, after a reload, and on a short timer.
- `tacz_amr_compat.js` is the specialized layer for AMR. It repairs the instant a gun's stack changes (an enchant applied, a gun taken from an enchanting table, a pickup), which closes the window almost entirely for enchanted guns. AMR is the mod that lets TaCZ guns receive enchantments at all, so its enchantments are the ones players actually run into here.

You do not need to do anything special. Enchanted and fused guns will save, sync, and survive reloads normally.

## Fused guns keep and merge enchantments

When you fuse two guns, the donor's enchantments carry over:

- Enchantments only the donor has are added.
- Enchantments both guns share **stack** (a Looting III chassis fused with a Looting II donor becomes Looting V).
- Stacking stops at each enchantment's maximum level. With Apothic Enchanting installed that maximum is Apotheosis's configured value (for example Looting VIII); otherwise it is the vanilla cap.

## AMR gun enchantments and ammo drops

AMR's **Projection Magic** makes a gun recycle its own bullets, so it does not need dropped ammo. Mob ammo drops account for this: a caliber stops dropping when **every** gun you carry of that caliber has Projection Magic. Carry a second gun of the same caliber without Projection Magic and the caliber will drop again.

## Fletching-table overhaul mods

If a mod gives the fletching table its own GUI, plain right-click opens that menu. Ammo Fusion detects known mods automatically (`confluence` by default) and moves its conversion gesture to **sneak + right-click**, which those mods leave free: the **top** face converts a full batch and the **sides** convert one step at a time. Nothing to configure.

## Installing them

Keep the modules in the `tacz_compats/` subfolder of the `[TaCZ Innovations]` pack folder, alongside the main scripts. They load independently; removing one never breaks the others or the main gameplay scripts.

For more ecosystem answers, see [Good to Know](../good-to-know.md).
