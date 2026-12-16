# Good to Know

Short answers to the questions that come up most often. These apply to both players and pack creators.

## No Luck or Looting scaling

The wildcard **10% chest gate**, the **0.5% non-gun equipment bonus** (5% inside that gate), and the **20% mob ammo check** are fixed numbers. Luck potions/attributes and Looting swords do not multiply them.

A final hit with a Looting sword cannot multiply a mob ammo drop.

## Container rolls

- A single container loot-table generation is **one 10% gate**.
- A double chest whose two halves generate separately gets **two gates**: `1 − 0.9² = 19%` chance of at least one wildcard gun.
- Lootr generates an independent first-open roll **per player**, so each player gets their own 10% gate.
- These are independent rolls, not added percentages. Opening more chests gives more chances, but the per-container gate stays 10%.

## ALI/EMI odds vs the README tables

ALI and EMI show the chance for **one specific bare weapon model**, e.g. `0.03%`. That is the 10% gate divided across every loaded gun entry, then across that gun's attachment variants.

The README tables answer a different question: "How often does **any** wildcard gun or **any** gun with N attachments appear?" Those odds are much higher than a single model's odds.

Adding gun packs lowers each individual model's chance without lowering the **10% chance that a gun appears at all**.

## Why sidearms look more "fully kitted"

The generator rolls an attachment count from 0 to 6 and clamps it to the gun's actual editable slots. Rolls above the slot cap fold into the maximum:

- A **1-slot** gun is fully fitted **28.5%** of the time when rolled.
- A **2-slot** gun is fully fitted **16.0%** of the time.
- A **6-slot** rifle is bare **71.5%** of the time and fully fitted only **0.5%** of the time.

This is intended, not a bug. A sidearm has fewer places to put parts, so its high-count rolls collapse into its maximum.

## Jury-Rigged parts

Each filled slot has an independent **20%** chance to roll an off-spec part. That compounds to **36%** for 2 slots, **48.8%** for 3, **59.0%** for 4, **67.2%** for 5, and **73.8%** for 6.

Off-spec parts are locked on the gun. The wildcard loot generator adds the gold **`(Jury-Rigged)`** suffix once to the generated gun name. It is not added to individual attachments or welded parts. Welded parts stay identified by the `[KB]` `Welded:` lore line. They are an early unusual setup so full customization comes from crafted frames or Anvil kitbashing.

## Mob ammo needs a carried gun, not a hotbar slot

Guns **anywhere in your inventory** count. Hotbar calibers are weighted **8×** while not overstocked (`heldGunWeightMultiplier 4×` × `hotbarPriority 2×`, **3×** when stocked) because they are the active loadout. A Looting sword on the final hit does not multiply the drop, and a caliber can stop dropping if every carried gun of it is self-sustaining or has AMR Projection Magic.

A drop is **10%–50% of the drop ceiling** (the smaller of the ammo's stack limit and `maxAmmo × maxDropMags`, with a per-magazine floor). Recipe cost changes how often expensive calibers are chosen, not the stack size.

## Gunsmith Lib vs AMR (Apotheosis: Modern Ragnarok)

**AMR** means **Apotheosis: Modern Ragnarok**, an Apotheosis addon that makes TaCZ guns enchantable and adds gun-specific enchantments such as Projection Magic and Perfect Block.

Fusion abilities (Smart Lock, Explosive Rounds, Elemental Rounds) require **Gunsmith Lib 7.x**. They do **not** require AMR. Without Gunsmith Lib, anvil fusion, welding, composites, catalysts, and stat progression still work, but the colored `Ability:` lines never appear.

AMR is only relevant to gun enchantability, enchantment stability, and Projection Magic ammo-drop behavior. A pack with Gunsmith Lib but no AMR still gets every fusion ability.

## Optional integrations: GunsmithLib, Curios, Sophisticated Backpacks

| Integration | What it enables | Without it |
|---|---|---|
| **Gunsmith Lib 7.x** | Fusion abilities: Smart Lock, Explosive Rounds, Elemental Rounds | Fusion, welding, composites, catalysts, and stats still work while ability lines never appear |
| **Curios** | Mob ammo drops scan worn Curios for carried guns and reserves | Mob drops scan only the main inventory and carried containers. Ammo fusion never counts Curios ammo either way |
| **Sophisticated Backpacks/Storage** (or another supported carried container) | Mob ammo drops and ammo fusion scan and draw from carried backpacks and shulkers | Only the main inventory and vanilla shulkers are available |

AMR is a separate compatibility module, not an inventory integration, and is not required for fusion abilities.

## Are the modules independent?

Yes. The four main gameplay modules are separate and can be installed individually:

- `tacz_wildcard_loot.js` -> independent wildcard loot.
- `tacz_mob_ammo_drops.js` -> independent mob ammo drops.
- `tacz_ammo_fusion.js` -> independent Fletching Table ammo fusion.
- `tacz_kitbash_fusion.js` -> Anvil fusion, welding, composites, catalysts, and abilities.
- `tacz_compats/*` -> optional compatibility modules. Install only what your pack needs.

Each module has its own config. Changing one module's balance values does not silently change another module's behavior. Configure each module separately.

## First launch and `kubejs/data`

On a fresh install or after the cache becomes stale, the addon writes generated loot tables into `kubejs/data` so the next launch loads the complete pool natively. `writeDataPackToDisk: 'auto'` also mirrors them during data generation when Advanced Loot Info is installed.

A one-time reload can refresh the current session. Normal startup reloads wait until no player is connected, or until the next launch/world reload.

## Fletching Table sneak-clicking

Confluence: Otherworld gives the Fletching Table its own interface and returns early while crouching. Ammo Fusion therefore leaves the plain right-click to Confluence and uses **sneak + right-click** for conversions: the **top face** converts a full batch and the **sides** convert one step at a time. Without a GUI mod, plain right-click is single and sneak + right-click is bulk.

## Third-party ammo labels

Custom explosive or special rounds are recognized from their own data, even if a pack author tagged them under a standard pistol or rifle group.
