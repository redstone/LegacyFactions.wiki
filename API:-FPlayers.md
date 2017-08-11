You can work with players extremely easily with the LegacyFactions API.

# Getting FPlayers
Use the FPlayers Collection Class (FPlayerColl) to get a list of all FPlayers:

```java
List<FPlayer> fplayers = FPlayerColl.all();
```

You can use this in a for loop like this:

```java
for (FPlayer fplayer : FPlayerColl.all()) {
	String name = fplayer.getName();
	Faction faction = fplayer.getFaction();
	Role role = fplayer.getRole();
}

```

You can see all the methods for the FPlayer class [right here on GitHub](https://github.com/redstone/LegacyFactions/blob/master/src/main/java/net/redstoneore/legacyfactions/entity/FPlayer.java).

Want to take advantage of lambdas? The FPlayerColl in LegacyFactions provides this to you:

```java
FPlayerColl.all(fplayer -> {
	fplayer.sendMessage("hey!");
});
```

You can also get a FPlayer by Player, OfflinePlayer, UUID, String id, or String name all from the one .get() method:

```java
FPlayer fplayer = FPlayerColl.get(player);
FPlayer fplayer = FPlayerColl.get("name");
// ... etc
```

The `.get()` method will work it out for you. Easy, right?


