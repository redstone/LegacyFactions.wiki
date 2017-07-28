The scoreboard is a feature in LegacyFactions that allows you to view information related to Factions in the minecraft scoreboard. 

There are 3 major configuration options for scoreboards, you can find these is conf.json:
* **scoreboardInfoEnabled**: show scoreboard info (this is info about the faction)
* **scoreboardDefaultEnabled**: show scoreboard by default (this is info about the player)
* **scoreboardFactionlessEnabled**: show scoreboard for factionless (no faction) players

You can customise the format in the config. 

## Variables

### Player Variables
These variables require relation to at least a player 

| Tag                | Description                       | Example Value |
| ------------------ |:---------------------------------:| -------------:|
| {player-group}     | Permission group the player is in | admin         |
| {player-lastSeen}  | When the player was last seen     | d/h/m/s       |
| {player-balance}   | Get the players bank balance      | $10.00        |
| {player-power}     | Get the players power             | 11            |
| {player-maxpower}  | Get the players max power         | 20            |
| {player-kills}     | Get the players kills             | 9001          |
| {player-kills}     | Get the players deaths            | 2             |

### Faction Variables
These variables require relation to at least a player 

| Tag                | Description                       | Example Value |
| ------------------ |:---------------------------------:| -------------:|
| {home_x}           | Home X location                   | -1001         |
| {home_y}           | Home Y location                   | -1001         |
| {home_z}           | Home Z location                   | -1001         |
| {chunks}           | Chunks the faction has            | 50            |

_there are more to be listed here_

## Conflicts

If you're using [QuickBoard](https://www.spigotmc.org/resources/quickboard-free-scoreboard-plugin-scroller-changeable-text-placeholderapi-anti-flicker.15057/), [FeatherBoard](https://www.spigotmc.org/resources/featherboard.2691/) or an alternative scoreboard plugin, you can not use the faction scoreboard. You can however [use placeholders](https://github.com/redstone/LegacyFactions/wiki/Placeholders) in their plugin.