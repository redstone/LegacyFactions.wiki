Many people ask the question; _what is difference between Factions 1.6, FactionsUUID 1.6, and LegacyFactions_! This table should give you a good overview of the differences - and why you would want to use LegacyFactions. 

# A quick note
LegacyFactions is a rebuild of the internal code while keeping the same 1.6 experience, with some additional features.

# Side By Side Comparison

|        |LegacyFactions by RedstoneOre|FactionsUUID|Factions 1.6 by MassiveCraft|
|-------|-----------------------------|------------------------|-------------------------|
|**Maintenance** |Highly Maintained|Barely Maintained, Lots of unfixed bugs| Deprecated. Maintaining Factions 2.0|
|**Support** |📣 [Discord](https://discord.gg/p3VjnUd)<br>❓ [GitHub Issues](https://github.com/redstone/LegacyFactions/issues)<br>📝 [Wiki](https://github.com/redstone/LegacyFactions/wiki)|No Support 👎 (most issues/PR ignored?)| No Support for 1.6, only 2.0+|
|**API** |[Enhanced Developer API](https://github.com/redstone/LegacyFactions/wiki/API)|Similar to Factions 1.6, commands restricted to the Lang enum<br>Some Events Broken| Basic API |
|**Commands**|Added Commands:<br>/f warp<br>/f ban<br>/f stuck<br>/f claimline<br>/f debug<br>/fly _(FactionsFly)_|Added Commands:<br>/f warp<br>/f claimline<br>/f stuck<br><br><br> | Regular 1.6 Commands<br><br><br><br> |
|**Compiling**|Using gradle<br>`gradle build`|Using maven. Requires login to ci.drtshock.net.<br>`mvn package `|Manual Java Build|
|**Help Menu**|JSON Button Menu, Custom Help Menu, or default menu|Custom Help Menu or default menu|Default menu|
|**Territory Titles**|Yes|No|No, only in Factions 2|
|**Placeholders**|Yes, a [maintained standard](https://github.com/redstone/LegacyFactions/wiki/Placeholders)|No Standard, different implementations|None|
|**Warps**|Yes, with passwords|Yes, but no passwords|None|
|**Major Features and Expansions**|[FactionsFly](https://github.com/redstone/LegacyFactions/wiki/Expansion:-FactionsFly)<br>[FactionsChat](https://github.com/redstone/LegacyFactions/wiki/Expansion:-FactionsChat)<br>New Dynmap Integration|Broken Factions Chat<br>Broken Dynmap Integration|Broken Factions Chat<br>|
|**Cost**|$0|$15|$0|
