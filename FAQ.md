# **Frequently Asked Questions**

Q: Loading takes so much time after install (on larger packs like ATM 10, TNP LL8, etc.)

A: On a fresh install or after gun packs, loot settings, or tier settings change, the addon may briefly generate/refresh the wildcard loot cache and write generated tables for the next launch. The required KB Helper companion injects containers live so the current session is ready without needing `/reload`. Certain scripts from the pack may prioritize their scripts first before everything else.

Check `latest.log` and if it keeps on reloading, causes the game to freeze for an unusually long time, or the companion contract guard reports a missing/outdated companion, report it to the Issues tracker and include the relevant debug lines.

---------------------------------
Q: Do I need the **KB Helper companion mod**? Why did the addon disable itself?

A: Yes, KB Helper (`tacz_innovations_kbhelper`) is **required** for v2.0.0+. Every shipped script checks for the companion and its contract API at startup; if it is missing or outdated, the main script logs one `REQUIRED DEPENDENCY` error and all addon scripts disable themselves cleanly instead of running with partial/unsafe behavior. Install the matching companion jar (`0.2.33` or newer with contract API v1) in `mods/` and restart. GitHub bundles include the matching companion jar and `INSTALL.txt`. On CurseForge it is a separate download marked as a required dependency. The companion itself can be used standalone (its client/HUD settings remain available and script-only sections hide automatically).

---------------------------------
Q: Will you upload this addon to **CurseForge** or Modrinth?

A: Already available on CurseForge. Meanwhile for Modrinth, I'll upload it when the time is right.

---------------------------------
Q: Can you **port** this as a Java mod or do a backport?

A: The stability/settings support layer already ships as the required Java companion mod (KB Helper), while the gameplay systems remain KubeJS scripts to preserve the addon's **KubeJS modularity**. A full Java port is not planned and backports are not supported. Only current and future TaCZ 1.2.x / Minecraft 1.21.1 versions are supported. Multiplayer is not supported at the moment.

---------------------------------
Q: Do you have discord server? Where do I send bug reports, compats or feature ideas?

A: None at the moment, I will never have one as I'm not a customer agent representative or a consultant for free. I'm strictly on forums, this repo and YouTube. And I don't want to deal with so much personal messages. Let's be professional. 

If you have issues (including performance) and bug reports about the addon, raise them up in the GitHub Issues tracker **only** after you read this FAQ section and the documentation thoroughly (if it wasn't covered). For feature ideas and compats, check out the answer below.

---------------------------------
Q: Can you add 'x' feature or add a compat?

A: NO, unless it is viable and innovative, and of course in-demand. For compats, goes the same thing. And of course it really depends on how busy I am in the real world.

---------------------------------
Q: World bugged out, item isn't outputting, or gun UI/models are glitching

A: Check the welding and kitbashing documentation before opening an issue, unless your logs show KubeJS errors.

Glitching attachment models are normal and expected when you weld a non-native or unsupported attachment onto a gun.

Issues caused by gunpacks themselves (errors that still occur without this addon) are outside the scope of this project. Report those to the respective gunpack authors. This addon only provides the foundation.

---

Q: Will it conflict with 'x' mod?

A: Generally no, since the gameplay is implemented as KubeJS scripts and the required KB Helper companion is intentionally narrow/read-only for world data. However, conflicts can still happen with a pack's KubeJS scripts, other TaCZ addons, Java mods that rewrite the same item data/mechanics, or untested third-party extensions (such as extra *Apotheosis* addons). Support is not provided for those conflicts.

---

Q: When will you update this addon?

A: Check the pinned thread for roadmap and update announcements:
https://github.com/scorevi/TaCZ-Innovations-Official/discussions

