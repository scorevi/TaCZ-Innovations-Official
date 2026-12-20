# **Frequently Asked Questions**

Q: Loading takes so much time after install (on larger packs like ATM 10, TNP LL8, etc.)

A: The addon is performing a cache update via reload to make sure the global loot table loaded properly and prevent race conditions or missing intended loot. Certain scripts from the pack may prioritize their scripts first before everything else. 

Check `latest.log` and if it keeps on reloading, causes game to freeze for unusually long time, report it to the Issues tracker and give the debug lines out there.

---------------------------------
Q: Will you upload this addon to **CurseForge** or Modrinth?

A: Already available on CurseForge. Meanwhile for Modrinth, I'll upload it when the time is right.

---------------------------------
Q: Can you **port** this as a Java mod or do a backport?

A: Eventually but no guarantee for a port since it might break the addon's **KubeJS modularity**. And for backports, no. Only recent and later versions are strictly supported. For multiplayer though, not at the moment.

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

Issues caused by gunpacks themselves (errors that still occur without this addon) are outside the scope of this project—report those to the respective gunpack authors. This addon only provides the foundation.

---

Q: Will it conflict with 'x' mod?

A: Generally no, since this is a KubeJS addon rather than a Java mod. However, conflicts can still happen with a pack's KubeJS scripts, other TaCZ addons, or untested third-party extensions (such as extra *Apotheosis* addons) that modify the same item data or mechanics. Support is not provided for those conflicts.

---

Q: When will you update this addon?

A: Check the pinned thread for roadmap and update announcements:
https://github.com/scorevi/TaCZ-Innovations-Official/discussions

