# Glossary

Short definitions for the terms that show up in TaCZ Innovations tooltips, guides, and support threads.

## Anvil and fusion

- **Anvil kitbashing** -> using the anvil to fuse guns, weld attachments onto a gun, or fuse two attachments. The left item is the base while the right item is the donor.
- **Mode A / Mode B / Mode C / Mode D** -> the anvil fusion operations: gun+gun, gun+attachment, attachment+attachment, and catalyst cap increases.
- **Chassis** -> the left-hand gun in gun+gun fusion. It is the gun that survives.
- **Donor** -> the right-hand input. It is consumed.
- **Fusion count** -> the gun's current level, shown as `Fusion: x/y`.
- **Fusion cap** -> the maximum current fusion count (`y` in `Fusion: x/y`).
- **Catalyst** -> netherite scrap/end crystal/netherite block/beacon for guns, or netherite scrap/ingot for attachments, applied at the anvil to raise a fusion cap. It is not an attachment.
- **Late-game multi-transfer gate** -> donor or chassis Fusion `10`, or a gun that has already earned the persistent multi-transfer unlock.
- **Persistent multi-transfer unlock** -> once a gun reaches the multi-transfer gate, the unlock stays through later fusion even if the current count drops.
- **Partial transfer** -> a high-cap gun below 10 can transfer a weighted subset of eligible donor attachments instead of only one.
- **Weighted selection** -> partial transfer picks by slot priority plus stored composite layers; ties use slot order.

## Attachment terms

- **Composite attachment** -> an attachment made by fusing two attachments of the same type. It stores inherited layers.
- **Layer** -> one stored modifier/stat entry inside a composite. `Layers: x/y` is a count of layers, not fusion levels.
- **Layer cap** -> a safety/performance limit on stored composite layers, separate from the fusion cap.
- **Supported slot/type** -> the gun accepts that attachment **type** in its refit slots. Transfer respects this.
- **Item support list** -> the attachment's own "supported guns" list. Gun+gun donor transfer intentionally allows off-whitelist items when the **type** is supported.
- **Off-whitelist weld** -> welding an attachment whose item is not on the gun's normal allow-list. Mode B intentionally permits this.
- **Occupied slot** -> the gun already has an attachment in that slot.
- **Locked slot** -> the slot is marked locked and cannot receive a weld.
- **Native/integral part** -> a built-in gun part that is not a normal removable attachment item.
- **OEM/default part** -> a factory part such as the AK-74M stock. It can be replaceable; it is not automatically treated as integral.

## Welded and Jury-Rigged parts

- **Welded part** -> an attachment welded directly onto a gun. It is tracked as a locked/welded part, not a normal loose attachment.
- **Jury-Rigged** -> an off-spec part installed on a wildcard gun or attachment. It is marked as locked/one-way.
- **Ejected part** -> an overflow donor attachment returned to the inventory.
- **Important Jury-Rigged rule:** a Jury-Rigged part can be returned as salvage, but once it is a loose ejected item it **cannot be re-welded** onto another gun with Mode B, even if the target gun supports the type and has a free slot. The red X is intentional. A normal attachment is different.
- **Normal vs composite extended mag:** a normal extended magazine can weld only if the target has native extended-mag capacity. A composite extended magazine is rejected.

## Multi-transfer and returns

- **Overflow** -> donor attachments that did not fit, were unsupported, or were blocked by an occupied/locked slot.
- **`Ejected: +N`** -> the lore count of overflow parts returned by that fusion.
- **Returned on take** -> overflow parts are delivered to your inventory when you take the anvil result. You do not need to manage them.
- **Consumed vs returned** -> below the gate without partial eligibility, unpicked parts are consumed. At a full or partial gate, overflow parts are returned when you take the result.
- **Six standard slots** -> `SCOPE`, `MUZZLE`, `GRIP`, `STOCK`, `LASER`, `EXTENDED_MAG`.
- **Extra/modded slot** -> a slot added by another mod (for example a Charm slot). It is not part of the six-slot transfer and is ignored by default.

## Abilities

- **One-shot ability roll** -> the ability chance is checked once at its level gate. A miss is permanent for that item.
- **Smart Lock** -> a level 1 fire-control ability: fired bullets curve toward a target. Requires Gunsmith Lib. Its `aim` mode favors the crosshair while `nearest` favors the closest hostile.
- **Elemental Rounds** -> a level 9 on-hit ability: bullets apply elemental status effects such as fire, poison, weakness, slowness, or glowing. Requires Gunsmith Lib.
- **Explosive Rounds** -> a level 15 impact ability: bullets detonate for area damage and knockback. Requires Gunsmith Lib. Emergent chance and the natively-explosive donor chance are separate paths.
- **Emergent ability** -> the one-shot identity roll. Its chance comes from the config option `emergent.baseChance`, adjusted by category multipliers. This is not a typo in the tooltip.
- **Donor ability path** -> fusing a natively explosive donor can roll Explosive Rounds independently of the emergent roll.

## Compatibility and safety

- **Gunsmith Lib** -> optional library required for fusion abilities.
- **AMR / Apotheosis: Modern Ragnarok** -> optional enchantment ecosystem compatibility. Not required for abilities.
- **Apothic Enchanting** -> Apotheosis-family module that also removes the vanilla anvil cost cap.
- **Easy Anvils** -> optional anvil uncapper, with this it raises the allowed cost cap to 300.
- **TaczCharm** -> adds a `CHARM` slot. It is not part of this addon's six-slot transfer.
- **TaCZ Fixes** -> a separate mod in its GitHub repo that requires `tacz_charms`. TaczCharm is not that dependency.
- **Safety bound** -> a per-module guard that prevents extreme or unsafe config values.
- **Clamp / revert / refuse** -> the three config-safety actions: bound a number, restore a baseline, or disable only the unsafe feature/module.

## Migration and data

- **Legacy item** -> an item from an older addon version that predates the current tooltip or data format; it restyles automatically.
- **Cache rebuild** -> wildcard loot tables regenerate automatically when your gun packs change or the addon updates. No manual cache editing is needed.
