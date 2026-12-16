# **Frequently Asked Questions**

Q: Loading takes so much time after install (on larger packs like ATM 10, TNP LL8, etc.)

A: The addon is performing a cache update via reload to make sure the global loot table loaded properly and prevent race conditions or missing intended loot. Certain scripts from the pack may prioritize their scripts first before everything else. 

Check `latest.log` and if it keeps on reloading, causes game to freeze for unusually long time, report it to the Issues tracker and give the debug lines out there.

---------------------------------
Q: Will you upload this addon to **CurseForge** or Modrinth?

A: Already available on CurseForge. Meanwhile for Modrinth, I'll upload it when the time is right.

---------------------------------
Q: Can you **port** this as a Java mod or do a backport?

A: Not feasible and will **never** do so as it'll break the addon's **modularity** and for backports, no. Only recent and later versions are strictly supported. For multiplayer though, not at the moment.

---------------------------------
Q: Do you have discord server? Where do I send bug reports, compats or feature ideas?

A: None at the moment, I will never have one as I'm not a customer agent representative or a consultant for free. I'm strictly on forums, this repo and YouTube. And I don't want to deal with so much personal messages. Let's be professional. 

If you have issues (including performance) and bug reports about the addon, raise them up in the GitHub Issues tracker **only** after you read this FAQ section and the documentation thoroughly (if it wasn't covered). For feature ideas and compats, check out the answer below.

---------------------------------
Q: Can you add 'x' feature or add a compat?

A: NO, unless it is viable and innovative, and of course in-demand. For compats, goes the same thing. And of course it really depends on how busy I am in the real world.

---------------------------------
Q: World bugged out or item isn't outputting, glitching or has weird UI bugs on the guns

A: **Refer to the documentation docs about welding and kitbashing docs before opening an issue unless your logs show KubeJS errors.** 

About the guns' attachment models glitching out in the gun/s, that's normal and expected if you welded a non-native, unsupported attachment to the gun. 

And all sorts of issues about gunpacks themselves that causes errors even without this addon, I'm off-limits, report them to their respective author/s. I only provide the foundation.

---------------------------------
Q: Will it **conflict** with 'x' mod?

A: No since it isn't a Java mod. If it conflicts with a pack's KubeJS script or another addon mod/s for TaCZ, be warned I may not provide support for that.

---------------------------------
Q: When will you **update** this addon?

A: Refer to this thread for updates: [https://github.com/scorevi/TaCZ-Innovations-Official/discussions](https://github.com/scorevi/TaCZ-Innovations-Official/discussions/1)
