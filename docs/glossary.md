# Glossary

Short definitions for the terms that show up in TaCZ Innovations tooltips, guides, and support threads.

## Anvil and fusion

- **Anvil kitbashing** -> using the anvil to fuse guns, weld attachments onto a gun, upgrade a locked/welded part in place, or fuse two attachments. The left item is the base while the right item is the donor. Both are consumed.
- **Origin serial** -> a permanent identity code assigned to a fused item.
- **Build history** -> a saved log of fusions, welds, upgrades, and catalysts shown in the anvil build record (hold Sneak at an anvil or inspect via chat).
- **Mode A / Mode B / Mode C / Mode D** -> the anvil fusion operations: gun+gun, gun+attachment, attachment+attachment, and catalyst cap increases.
- **Chassis** -> the left-hand gun in gun+gun fusion. It is the gun that survives.
- **Donor** -> the right-hand input. It is consumed.
- **Fusion count** -> the gun's current level, shown as `Fusion: x/y`.
- **Fusion cap** -> the maximum current fusion count (`y` in `Fusion: x/y`).
- **Catalyst** -> netherite scrap/end crystal/netherite block/beacon for guns, or netherite scrap/ingot for attachments, applied at the anvil to raise a fusion cap. It is not an attachment.
- **Late-game multi-transfer gate** -> donor or chassis Fusion `10`, or a gun that has already earned the persistent multi-transfer unlock.
- **Persistent multi-transfer unlock** -> once a gun reaches the multi-transfer gate, the unlock stays through later fusion even if the current count drops.
- **Partial transfer** -> a high-cap gun below 10 can transfer a weighted subset of eligible donor attachments instead of only one.
- **Weighted selection** -> partial transfer picks by slot priority plus composite donor count (a composite counts as its donors + 1); ties use slot order.

## Attachment terms

- **Composite attachment** -> an attachment made by fusing two attachments of the same type. It keeps the left shell and stores one combined stat block. The tooltip shows `Composite: <n> donors` separately from `Fusion: x/y`.
- **Composite donors** -> the number of attachments merged into a composite (own donors + 1 + the donor's donors). It is not the fusion level or cap.
- **Legacy layers** -> older composites before v2.1.0 stored modifiers as a list and showed `Layers: <count>`. Existing old items keep working and convert to the combined block on their next fusion, weld, or upgrade. New composites have no layer bar or layer cap; they are limited by the fusion cap.
- **Hybrid magazine** -> a fused extended magazine that can gain capacity percent and/or use a higher capacity tier (requires the companion mod). Capacity uses TaCZ's native tier table plus companion bonuses.
- **Loot tier markers** -> **UF / PF** for wildcard guns and **A-UF / A-PF** for loose attachments; see Loot tiers below.
- **Strict donor rules** -> tier compatibility rules for fusion: PF accepts UF or unmarked donors; UF accepts UF only; unmarked accepts unmarked only; PF and legacy pre-v2 donors are never accepted. Attachment pairs: unmarked+unmarked, A-UF+A-UF, A-PF+A-UF/unmarked; never A-PF+A-PF.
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
- **Extended magazine fusion:** extended magazines can now be welded/fused into composites; hybrid capacity percent/tier is applied through the required companion mod. A normal extended magazine can weld if the target has native extended-mag capacity; a composite extended magazine is accepted as a donor under normal composite rules.

## Loot tiers

- **Unfused (UF / A-UF)** -> the common tiered loot item with a small baked bonus. UF guns use `UF-...` serials; A-UF attachments use `A-UF-...` serials.
- **Pre-Fused (PF / A-PF)** -> rarer tiered loot with a larger baked bonus and its own progression track (`PF-...` / `A-PF-...`). PF guns start at fusion level 1/cap 3 and can reach cap 7 with dragon heads; A-PF attachments start at level 1, max cap 4, and two dragon-head upgrades.
- **Unmarked** -> a crafted or older attachment with no tier marker.
- **Baked bonus** -> a small permanent bonus rolled at tier stamping. For attachments, helpful modifier sides are boosted and harmful penalty sides are reduced toward neutral by the same percentage; numeric special effects are enhanced and boolean specials stay unchanged. Shown as `A-UF Baked:` / `A-PF Baked:`.

## Multi-transfer and returns

- **Overflow** -> donor attachments that did not fit, were unsupported, or were blocked by an occupied/locked slot.
- **`Ejected: +N`** -> the lore count of overflow parts returned by that fusion.
- **Returned on take** -> overflow parts are delivered to your inventory when you take the anvil result. You do not need to manage them.
- **Consumed vs returned** -> below the gate without partial eligibility, unpicked parts are consumed. At a full or partial gate, overflow parts are returned when you take the result.
- **Six standard slots** -> `SCOPE`, `MUZZLE`, `GRIP`, `STOCK`, `LASER`, `EXTENDED_MAG`.
- **Extra/modded slot** -> a slot added by another mod (for example a Charm slot). It is not part of the six-slot transfer and is ignored by default.

## Abilities

- **One-shot ability roll** -> the ability chance is checked once at its level gate. A miss is permanent for that item. Gun fusion and attachment welds both advance ability progression.
- **Smart Lock** -> a level 1 fire-control ability: fired bullets curve toward a target. Requires Gunsmith Lib. Guns start in `aim` mode (favors the crosshair). The first time a gun reaches the nearest-mode level (`smartLock.modeRoll.nearestMinFusion`, default 2), its mode is rolled once: a success upgrades it to `nearest` (closest hostile) for good, and a miss keeps it in `aim` for good. Later fusions, welds, reloads, and donor guns never change a decided mode.
- **Elemental Rounds** -> a level 9 on-hit ability: bullets apply elemental status effects such as fire, poison, weakness, slowness, or glowing. Requires Gunsmith Lib.
- **Explosive Rounds** -> a level 15 impact ability: bullets detonate for area damage and knockback. Requires Gunsmith Lib. Emergent chance and the natively-explosive donor chance are separate paths.
- **Emergent ability** -> the one-shot identity roll. Its chance comes from the config option `emergent.baseChance`, adjusted by category multipliers. This is not a typo in the tooltip.
- **Donor ability path** -> fusing a natively explosive donor can roll Explosive Rounds independently of the emergent roll.

## Compatibility and safety

- **KB Helper companion mod (`tacz_innovations_kbhelper`)** -> required Java companion for the addon (contract API v1, latest `0.2.33`). Provides capacity/handling upgrades, hybrid magazines, anvil hints, tiered loot, dynamic wildcard injection, enchantment save/sync stability, HUD options, and responsive settings screens. It can run standalone with script-only sections hidden.
- **Gunsmith Lib** -> optional library required for fusion abilities.
- **AMR / Apotheosis: Modern Ragnarok** -> optional enchantment ecosystem compatibility. Not required for abilities.
- **Apothic Enchanting** -> Apotheosis-family module that also removes the vanilla anvil cost cap.
- **Easy Anvils** -> optional anvil uncapper, with this it raises the allowed cost cap to 300.
- **TaczCharm** -> adds a `CHARM` slot. It is not part of this addon's six-slot transfer.
- **TaCZ Fixes** -> an extension library for TaCZ.
- **Safety bound** -> a per-module guard that prevents extreme or unsafe config values.
- **Clamp / revert / refuse** -> the three config-safety actions: bound a number, restore a baseline, or disable only the unsafe feature/module.

## Migration and data

- **Legacy item** -> an item from an older addon version that predates the current tooltip or data format; it restyles automatically.
- **Cache rebuild** -> wildcard loot tables regenerate automatically when your gun packs, tier settings, or the addon update. No manual cache editing is needed.
- **Required companion guard** -> every shipped script checks the companion contract at startup; missing/outdated companion logs one `REQUIRED DEPENDENCY` error and disables addon behavior cleanly.
