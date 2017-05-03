The LegacyFactions API is always undergoing improvements. Hopefully this documentation will help you understand how it works! 

## Detecting LegacyFactions
Unlike other forks, the name and package has been changed. So you can detect LegacyFactions like so:

```java
if (Bukkit.getPluginManager().isPluginEnabled("LegacyFactions")) {
    // Woo! The plugin class is also net.redstoneore.legacyfactions.LegacyFactions
    // There is a singleton you can grab with Factions.get()
}
```

Make sure you depend or softdepend on LegacyFactions.

## Entity Classes
* [Factions](https://github.com/redstone/LegacyFactions/wiki/API:-Factions)
* FPlayers (coming soon)
* Board (coming soon)

## Events (coming soon)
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