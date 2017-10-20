As of LegacyFactions v1.2.0 all placeholders are handle through our own system. This means all placeholders are the same across every placeholder plugin! Also - we can easily add more placeholders as they are requested! 

The following placeholder plugins are currently supported:

| Name | Relational? | Bracket Example  |
| -----| ----------- | ---------------- | 
|[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | Yes | %factions_faction_name%  |
|[MVdWPlaceholderAPI](https://www.spigotmc.org/resources/mvdwplaceholderapi.11182/) | No | {factions_faction_name} |

The following plugins support LegacyFactions placeholders:

| Name | Premium? | Relational? | Placeholder Plugin? |
| -----| --------- | ----------- | ------- |
| :star2: **[UChat](https://www.spigotmc.org/resources/uchat.23767/)** | **No** | **[Yes](https://github.com/FabioZumbi12/UltimateChat/issues/42)** | PlaceholderAPI  |
|[DeluxeChat](https://www.spigotmc.org/resources/deluxechat.1277/) | 7.50 USD | **Yes** | PlaceholderAPI  |
|[ChatControl Pro](https://www.spigotmc.org/resources/%E2%99%A3-chatcontrol-pro-massive-update-sale.10258/) | 7.47 EUR | **Yes** | PlaceholderAPI  |
|[ChatFormat](https://www.spigotmc.org/resources/chat-format-placeholderapi-support.11780/) | **No** | No | PlaceholderAPI  |
|[VentureChat](https://www.spigotmc.org/resources/venturechat.771/) | **No** | No | PlaceholderAPI  |
|[HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays) | **No** | No ([only location](#location-specific)) |  No  |
| [ChatEx](https://dev.bukkit.org/projects/chatex) | **No** | No (but requested)  | No | 
| [~HeroChat 5~](https://www.spigotmc.org/resources/herochat.19264/) | **No** | No  | PlaceholderAPI | 
| [HeroChat 6](https://www.spigotmc.org/resources/herochat-minecraft-chat-channels-50-off-for-1-12-release.34305/) | 4.98 USD | No ([requested](https://www.spigotmc.org/threads/herochat-minecraft-chat-channels-50-off-for-1-12-release-paid.207864/page-4#post-2629485))   | PlaceholderAPI | 
| [~Legendchat~](https://www.spigotmc.org/resources/legendchat.6268/) | **No** | No (but requested)  | No | 

We suggest not using the following as they appear not to be maintained. Efforts have been made to contact the developer but they have not responded:
* Essentials Chat - [they refuse to add support](https://github.com/drtshock/Essentials/issues/434) (just use our inbuilt public chat formatter, its more powerful)
* [Legendchat](https://www.spigotmc.org/resources/legendchat.6268/) is not maintained. 
* [HeroChat 5](https://www.spigotmc.org/resources/herochat.19264/) is not properly maintained in favour of HeroChat 6. 

# Relational Placeholder Support
Just because PlaceholderAPI supports relational placeholders, it doesn't mean the plugin you are using supports it.

> The plugin developer needs to pass two players to the set method in PlaceholderAPI. This information is outlined in the 2.8 update post:
> https://www.spigotmc.org/resources/placeholderapi.6245/update?update=167267
> 
> If they don't use placeholder API they need to create an event or method available that allows for this.

Please [link developers to here](https://github.com/redstone/LegacyFactions/wiki/Placeholders#relational-placeholder-support) if their plugin does not support _relational_ placeholders.

# Issues?

## rel_ placeholders not working
The plugin you're trying to use doesn't support PlaceholderAPI relational placeholders - ask the developer to fix this! 

## Not working in Featherboard?
It has been reported that you need to prefix `placeholderapi_` to placeholders in featherboard. E.g. `placeholderapi_factions_faction_name`

# Current Placeholders

## Faction Specific 

**factions_faction_id**<br>
The id of the faction the player is in.

**factions_faction_name**<br>
The name of the faction the player is in.

**factions_faction_name_blankwild**<br>
The name of the faction the player is in. Unless the faction is wilderness, in which it will be blank.

**factions_faction_description**<br>
The description of the faction the player is in.

**factions_faction_description_blankwild**<br>
The description of the faction the player is in. Unless the faction is wilderness, in which it will be blank.

**factions_faction_home_x** (since 1.5.0)<br>
Home X Location

**factions_faction_home_y** (since 1.5.0)<br>
Home Y Location

**factions_faction_home_z** (since 1.5.0)<br>
Home Z Location

**factions_faction_admin**<br>
The admin of the faction the player is in.

**factions_faction_power**<br>
The power of the faction the player is in.

**factions_faction_powermax**<br>
The max power of the faction the player is in.

**factions_faction_powerboost**<br>
The powerboost of the faction the player is in.

**factions_faction_founded**<br>
The founded date of the faction the player is in.

**factions_faction_count_claims** (since 1.4.5)<br>
The amount of claims the faction has.

**factions_faction_count_members** (since 1.4.5)<br>
The amount of members the faction has.

**factions_faction_count_members_coleaders** (since 1.4.5)<br>
The amount of coleader members the faction has.

**factions_faction_count_members_moderator** (since 1.4.5)<br>
The amount of moderator members the faction has.

**factions_faction_count_members_normal** (since 1.4.5)<br>
The amount of normal members the faction has.


## Player Specific
**factions_player_name**<br>
The name of the player.

**factions_player_role**<br>
The role of the player.

**factions_player_role_prefix**<br>
The players role as a prefix. 

**factions_player_kills**<br>
The kills recorded by LegacyFactions that the player has.

**factions_player_deaths**<br>
The deaths recorded by LegacyFactions that the player has.

**factions_player_deaths**<br>
The deaths recorded by LegacyFactions that the player has.

**factions_player_title**<br>
Get the players title.

**factions_player_chattag**<br>
Get the players chat tag.

**factions_player_power**<br>
Get the players power.

## Location Specific
**factions_location_relation**<br>
Get the relation of the faction at the current players location.

**factions_location_relation_colour**<br>
Get the colour relation of the faction at the current players location.

**factions_location_faction_name**<br>
Get the name of the faction at the current players location.

**factions_location_faction_description**<br>
Get the description of the faction at the current players location.

**factions_location_faction_founded**<br>
Get the founded date of the faction at the current players location.

## Relation
Relational placeholders are only supported in Placeholder API 2.8 by plugins which implement the new method.

**rel_factions_relation**<br>
The relationship to the player (returns nice name).

**rel_factions_relation_colour** ('color' works too)<br>
The colour relation of the above.

**rel_factions_is_enemy**<br>
Returns "true" if the relationship is enemy.

**rel_factions_is_ally**<br>
Returns "true" if the relationship is ally.

**rel_factions_is_truce**<br>
Returns "true" if the relationship is truce.

**rel_factions_is_neutral**<br>
Returns "true" if the relationship is neutral.

**rel_factions_is_member**<br>
Returns "true" if the relationship is member.

**rel_factions_player_chattag**<br>
Get the players chat tag with relation colour.

## Global Counts
**factions_count_factions**<br>
Count of all factions on the server.

**factions_count_fplayers**<br>
Count of all fplayers on the server.

**factions_count_claims**<br>
Global count of claims on the server.
