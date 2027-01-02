# Good to Know

Short answers to the questions that come up most often. These apply to both players and pack creators.

## No Luck or Looting scaling

- Fixed numbers: the wildcard **10% chest gate**, the **0.5% non-gun equipment bonus** (5% inside that gate), the **5% loose attachment pool** (50% inside that gate), and the **20% mob ammo check**.
- Luck potions, Luck attributes, and Looting swords do not multiply them.

## Container rolls

- A single container loot-table generation is **one 10% gate**.
- A double chest whose two halves generate separately gets **two gates**: `1 − 0.9² = 19%` chance of at least one wildcard gun.
- Lootr generates an independent first-open roll **per player**, so each player gets their own 10% gate.
- These are independent rolls, not added percentages. Opening more chests gives more chances, but the per-container gate stays 10%.

## ALI/EMI odds vs the README tables

- ALI and EMI show the chance for **one specific bare weapon model**, e.g. `0.03%`.
- That figure is the 10% gate divided across every loaded gun entry, then across that gun's attachment variants.
- The README tables answer a different question: "How often does **any** wildcard gun or **any** gun with N attachments appear?"
- Adding gun packs lowers each individual model's chance without lowering the **10% chance that a gun appears at all**.

## Why sidearms look more "fully kitted"

- TaCZ has six attachment slot types, but each gun enables only a subset.
- The generator rolls a count from 0 to 6 (defaults: 0 `50%`, 1 `20%`, 2 `15%`, 3 `7.5%`, 4 `5%`, 5 `2%`, 6 `0.5%`) and clamps it to the gun's actual editable slots; rolls above the slot cap fold into the maximum.
- A **1-slot** gun is fully fitted **50%** of the time when rolled.
- A **2-slot** gun is fully fitted **30%** of the time.
- A **6-slot** rifle is bare **50%** of the time and fully fitted only **0.5%** of the time.
- This is intended, not a bug: a sidearm has fewer places to put parts, so its high-count rolls collapse into its maximum.

## Loot tiers (UF/PF and A-UF/A-PF)

- New wildcard guns and loose attachments are tiered by the **required companion mod**: most are **Unfused (UF / A-UF)** with a small baked bonus; rare rolls become **Pre-Fused (PF / A-PF)** with a larger bonus and their own dragon-head upgrade track.
- **Strict donor rules:** PF guns accept UF or unmarked donors; UF guns accept UF only; unmarked guns accept unmarked only; PF/legacy pre-v2 donors are blocked. Attachment pairs: unmarked+unmarked, A-UF+A-UF, A-PF+A-UF/unmarked; never A-PF+A-PF.
- Existing items from older versions are untouched and behave as unmarked; tier rules only affect future fusions.

## Jury-Rigged parts

- Each filled slot has an independent **20%** chance to roll an off-spec part, compounding to **36%** for 2 slots, **48.8%** for 3, **59.0%** for 4, **67.2%** for 5, and **73.8%** for 6.
- Off-spec parts are locked on the gun.
- The wildcard loot generator adds the gold **`(Jury-Rigged)`** suffix once to the generated gun name; it is not added to individual attachments or welded parts.
- Welded parts stay identified by the `[KB]` `Welded:` lore line.
- They are an early unusual setup; full customization comes from crafted frames or Anvil kitbashing.

## Mob ammo needs a carried gun, not a hotbar slot

- Guns **anywhere in your inventory** count.
- Hotbar calibers are weighted **8×** while not overstocked (`heldGunWeightMultiplier 4×` × `hotbarPriority 2×`), **3×** when stocked.
- A Looting sword on the final hit does not multiply the drop.
- A caliber stops dropping when every carried gun of it is self-sustaining or has AMR Projection Magic.
- A drop is **10%–50% of the drop ceiling** (the smaller of the ammo's stack limit and `maxAmmo × maxDropMags`, with a per-magazine floor).
- Recipe cost changes how often expensive calibers are chosen, not the stack size.

## Gunsmith Lib vs AMR (Apotheosis: Modern Ragnarok)

- **AMR** means **Apotheosis: Modern Ragnarok**, an Apotheosis addon that makes TaCZ guns enchantable and adds gun-specific enchantments such as Projection Magic and Perfect Block.
- Fusion abilities (Smart Lock, Explosive Rounds, Elemental Rounds) require **Gunsmith Lib 7.x**, not AMR.
- A pack with Gunsmith Lib but no AMR still gets every fusion ability.

## Optional integrations: Companion, Gunsmith Lib, Curios, Sophisticated Backpacks

| Integration | What it enables | Without it |
|---|---|---|
| **KB Helper companion mod** | Capacity/handling/hybrid magazines, anvil hints, tiered loot, live wildcard injection, enchantment stability, HUD/settings screens | **Required for the addon** — missing/outdated companion disables the scripts with one clear log error (companion can still run standalone with script-only sections hidden) |
| **Gunsmith Lib 7.x** | Fusion abilities: Smart Lock, Explosive Rounds, Elemental Rounds | Fusion, welding, composites, catalysts, and stats still work, but ability lines never appear |
| **Curios** | Mob ammo drops scan worn Curios for carried guns and reserves | Mob drops scan only the main inventory and carried containers. Ammo fusion never counts Curios ammo either way |
| **Sophisticated Backpacks/Storage** (or another supported carried container) | Mob ammo drops and ammo fusion scan and draw from carried backpacks and shulkers | Only the main inventory and vanilla shulkers are available |

## Are the modules independent?

Each shipped script is its own module and can be installed individually as a subset, but **all shipped scripts require the companion mod** and verify its contract at startup:

- `tacz_core.js` -> compiled runtime for kitbashing, wildcard loot, loot tiers, and abilities (replaces the old kitbash/wildcard scripts).
- `tacz_mob_ammo_drops.js` -> independent mob ammo drops.
- `tacz_ammo_fusion.js` -> independent Fletching Table ammo fusion.
- `tacz_compats/tacz_ali_compat.js` -> optional ALI diagnostic module. Install only if your pack needs it.

Each module has its own config (the kitbash/wildcard/tiers settings live in `tacz_core.js`):

- Changing one module's balance values does not change another module's behavior.
- Configure each module separately.

## First launch and `kubejs/data`

- On a fresh install or after the cache becomes stale, the addon generates loot tables; restart once after installing so the tables are ready for the next launch.
- `writeDataPackToDisk: 'auto'` also mirrors them during data generation when Advanced Loot Info is installed.
- The required companion mod injects containers live, so new containers in the current session are ready without needing `/reload`.
- Legacy startup reload settings remain only as offline/fallback safeguards. Do not run `/reload` with enchanted guns loaded; use a full restart.

## Fletching Table sneak-clicking

- Confluence: Otherworld gives the Fletching Table its own interface and returns early while crouching.
- Ammo Fusion leaves plain right-click to Confluence and uses **sneak + right-click** for conversions.
- The **top face** converts a full batch and the **sides** convert one step at a time.
- Without a GUI mod, plain right-click is single and sneak + right-click is bulk.

## Third-party ammo labels

Custom explosive or special rounds are recognized from their own data, even if a pack author tagged them under a standard pistol or rifle group.
