The LegacyFactions API is always undergoing improvements. Hopefully this documentation will help you understand how it works! 

These docs are still "under construction" but is done on a best effort basis. If you need help feel free to open an issue ticket asking for help.

## Detecting LegacyFactions
Unlike other forks, the name and package has been changed. So you can detect LegacyFactions like so:

```java
if (Bukkit.getPluginManager().isPluginEnabled("LegacyFactions")) {
    // Woo! The plugin class is also net.redstoneore.legacyfactions.Factions
    // There is a singleton you can grab with Factions.get()
}
```

Make sure you depend or softdepend on LegacyFactions.

## Entity Classes
* [Factions](https://github.com/redstone/LegacyFactions/wiki/API:-Factions)
* [FPlayers](https://github.com/redstone/LegacyFactions/wiki/API:-FPlayers)
* Board (docs coming soon)

## Events (docs coming soon)
* EventFactionsChange
* EventFactionsCreate
* EventFactionsDisband
* EventFactionsLandChange
* EventFactionsNameChange
* EventFactionsPowerLoss
* EventFactionsRelation
* EventFactionsRelationChange
* EventFactionsWarpCreate
* EventFactionsWarpDelete