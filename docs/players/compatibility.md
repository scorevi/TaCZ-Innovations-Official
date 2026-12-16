# Compatibility Modules for Players

TaCZ Innovations ships a few small compatibility modules next to the main scripts. They are optional, change nothing on their own, and smooth over specific interactions with other mods. They prevent enchantment/reload disconnects and keep ALI's loot view accurate; none of them add or change gameplay. You can install all, some, or none.

## Compat Module Functionalities

| Module | What it fixes |
|---|---|
| `tacz_enchant_compat.js` | Keeps enchanted items from crashing the game when the game reloads. Works for any enchantment. |
| `tacz_amr_compat.js` | Keeps **Apotheosis: Modern Ragnarok (AMR)** enchantments on guns from disconnecting you. |
| `tacz_ali_compat.js` | Verifies the wildcard loot modifier and addon table are present for **Advanced Loot Info (ALI)** and logs drift. Diagnostic only; ALI itself does the display. |

You do not need to configure anything. The ALI and AMR modules quietly do nothing when their mod is not installed; the enchantment module has no mod dependency and runs whenever an enchanted item needs repairing.

> **AMR is not required for fusion abilities.** Smart Lock, Explosive Rounds, and Elemental Rounds require **Gunsmith Lib 7.x**. AMR (**Apotheosis: Modern Ragnarok**) is an Apotheosis addon that makes TaCZ guns enchantable and adds gun enchantments such as Projection Magic. It only affects enchantability, enchantment stability, and Projection Magic ammo behavior.

## Enchanted guns should not crash you anymore

Enchantments in modern Minecraft are stored by reference. When the game reloads its data (a `/reload`, or a script change while playing), an item that was already loaded can end up pointing at an enchantment reference the game can no longer find. The next time your inventory is sent to the client, it fails and disconnects with a message like `Failed to encode packet` or `Can't find id for 'Reference{...}'`.

- `tacz_enchant_compat.js` repairs any affected enchanted item automatically on login, after a reload, and on a short timer.
- `tacz_amr_compat.js` is the specialized AMR layer. It repairs as soon as a gun's stack changes (an enchant applied, a gun taken from an enchanting table, a pickup), closing the window almost entirely for enchanted guns.

You do not need to do anything special; enchanted and fused guns save, sync, and survive reloads normally.

## Fused guns keep and merge enchantments

When you fuse two guns, the donor's enchantments carry over: donor-only enchantments are added, shared enchantments stack up to the configured maximum (for example Looting III + Looting II = Looting V, capped at Looting VIII with Apotheosis). See [Kitbashing](kitbashing.md#what-fusion-improves) for the fusion overview.

## AMR gun enchantments and ammo drops

AMR's **Projection Magic** makes a gun recycle its own bullets, so it does not need dropped ammo. Mob ammo drops account for this: a caliber stops dropping when **every** gun you carry of that caliber has Projection Magic. Carry a second gun of the same caliber without Projection Magic and the caliber drops again.

## Fletching-table overhaul mods

If a mod gives the Fletching Table its own GUI, Ammo Fusion automatically switches to **sneak + right-click** for conversions. See [Ammo Fusion](ammo-fusion.md) for the controls.

## Installing them

Keep the modules in the `tacz_compats/` subfolder of the `[TaCZ Innovations]` pack folder, alongside the main scripts. They load independently, so removing one never breaks the others or the main gameplay scripts.

For more ecosystem answers, see [Good to Know](../good-to-know.md).