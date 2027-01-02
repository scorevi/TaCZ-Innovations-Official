# Wildcard loot for players

Wildcard Loot adds TaCZ guns, attachments, spare ammo, and rare off-spec parts to normal structure containers. No new blocks or items are required.

**The one-sentence rule:** each matching container roll has a **10%** chance to include a wildcard gun (plus a possible loose attachment and spare magazines). Most containers still hold normal loot.

## Where it works

- Chests, barrels, crates, and shulker boxes in structure loot tables.
- Modded containers that use common chest/barrel/crate/shulker names.
- Container tables referenced by structure templates are auto-detected even if their name does not look like a container.
- Fishing, piglin bartering, archaeology, villager gifts, and similar special tables are skipped by default.

Luck and Looting do **not** change the 10% chance or the amount of ammo found.

## What can drop

- A usable TaCZ gun with zero to six attachments.
- Spare magazines for that gun's caliber.
- Common sidearms and rarer rifles, machine guns, snipers, and launchers.
- Occasionally a **Jury-Rigged** gun with an off-spec locked part.
- **Unfused (UF)** or rare **Pre-Fused (PF)** guns with baked bonuses (companion required).
- A separate **loose attachment** roll (about 5% of eligible containers overall, always alongside a wildcard gun).
- Built-in or uncraftable attachments are much rarer in the loose pool (about 2.5% as likely as craftable ones).

Bare guns are the most common result (50% of passed rolls). Fully kitted six-attachment guns are rare (0.5%).

## Gun tiers

Wildcard guns carry a permanent tier marker (created by the required KB Helper companion):

- **Unfused (`UF-...`)** --> most chest guns. They have a small bonus baked into damage, armor pierce, headshot damage, pierce, and bullet speed (default 2–5% of the gun's own base stats). They fuse normally and keep their UF origin.
- **Pre-Fused (`PF-...`)** --> rare (about 1.5%) guns with stronger baked stats (default 6–12%) and at least one attachment. PF guns start at fusion level 1 with cap 3 and can be raised to cap 7 using dragon heads. They accept UF or unmarked donors, while UF and unmarked guns follow the strict donor rules described in the [Kitbashing guide](kitbashing.md).

The companion mod is required. Existing tiered guns remain recognized after companion updates.

## Attachment tiers (A-UF / A-PF)

Loose attachments from the attachment pool use their own separate tier markers:

- **A-UF (`A-UF-...`)** --> the common tiered attachment. Fuses with other A-UF attachments. Base cap 2, max 7.
- **A-PF (`A-PF-...`)** --> rare (about 1.5%), starts at level 1. Fuses with A-UF or unmarked attachments (never another A-PF). Base cap 2, max 4. Two dragon-head upgrades.
- **Unmarked** --> crafted and older attachments. Fuse with other unmarked attachments.

Tiered attachments have a small baked bonus: A-UF improves helpful modifiers by 5–10% and softens harmful penalties by the same percentage. A-PF does the same at 20–35%. Numeric special effects (explosion, movement speed, recoil push) are also improved. Boolean specials are unchanged. Attachments with no numeric modifiers, untranslated names, or missing slot icons are skipped from wildcard loot by default. Fresh loot shows `A-UF Baked:` / `A-PF Baked:` and a serial badge prefix in the item title.

## Why some sidearms look more "fully kitted"

TaCZ has six attachment slot types, but each gun enables only a subset. The generator rolls a count from 0 to 6 (defaults: 0 `50%`, 1 `20%`, 2 `15%`, 3 `7.5%`, 4 `5%`, 5 `2%`, 6 `0.5%`) and clamps it to the gun's actual editable slots. Rolls above the slot cap fold into the maximum. A 1-slot pistol ends up fully fitted 50% of the time when rolled, while a 6-slot rifle is fully fitted only 0.5% of the time. This is intended.

## ALI and EMI odds

Loot-viewer mods such as ALI/EMI show the chance for **one exact gun model**, which can look tiny (for example `0.03%`). That number is the 10% container chance divided across every installed gun and its variants. Adding gun packs makes each individual model rarer without changing the 10% chance of finding some wildcard gun.

## Jury-Rigged guns

Each filled slot has an independent 20% chance to roll an off-spec locked part (about 74% chance of at least one on a six-slot gun). Off-spec parts stay locked on the gun, are marked in the tooltip, and cannot be re-welded onto another gun once removed. The gun itself still works and can be customized normally in its other slots. Native/integral parts are never used as off-spec parts.

## Container rolls and first launch

- A single container gets one 10% roll. A double chest whose halves generate separately gets two rolls (about 19% for at least one gun). Lootr generates an independent first-open roll per player.
- The loose attachment pool is a second independent roll inside the same 10% gate (default 50% chance, so about 5% of eligible containers overall) and only appears alongside a wildcard gun.
- On first install or after changing gun packs/tier settings, loot tables are generated for the **next** launch. Close the world and restart once after installing. Do not use `/reload` with enchanted guns loaded.
- The required companion mod injects containers live, so new containers in the current session are ready right away without a mid-session reload.

## Practical tips

- Check every chest, but do not expect a gun every time.
- Spare magazines matter — a wildcard gun does not come with unlimited ammo.
- Inspect unusual guns before scrapping: attachments and Jury-Rigged parts can make them valuable.
- On a UF gun, fuse UF donors to build stats while keeping its baked bonus.
- PF guns are strong long-term projects: raise their cap with dragon heads.
- Tiered loot uses the companion mod. Crafted and older attachments remain unmarked.
- Shared loot questions (Luck/Looting, ALI odds) are covered in [Good to Know](../good-to-know.md).
