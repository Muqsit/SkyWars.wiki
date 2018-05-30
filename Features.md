SkyWars comes with many features, feel free to update this page in case we miss things out.

- **Scoring system**<br>
A scoring system allows you to give/take players points for kills, deaths and wins. Values for scores can be configured in the config.
  - **Scoreboards**<br>
    Scoreboards are floating texts that display a list of top players. Scoreboards generally update every 5 seconds. You can customize the scoreboard's title, line format and number of players to display in the config. For scoreboards to work, `scoring` must be enabled in the config.

- **Join signs**<br>
Join signs let players join SkyWars games without the need to execute commands. All they need to do is tap a join sign you created. You can create join signs by creating a signpost as such:
  > sw<br>
  game _<-- insert skywars game name here._

- **Waiting queue**<br>
A waiting queue is where players wait for the game to get enough players/countdown to end. You can configure the waiting queue to disable player movements and trap players in a block-cage. A block cage is literally a cage created from blocks.

- **Automatic rejoining**<br>
Automatic rejoining rejoins players when a game ends. By default, this option is disabled in the config.

- **Configurable LootTables**<br>
Loot tables are a list of items that chests may include at the time of a refill. You can modify this list in `loottables.yml`.


- **Other features**
  - Players are set to spectator mode when they die in the game.
  - Economy plugins integration to reward players when they win a game.
  - Cached backup-chunks rather than world-backups.
  - PlayerStates - Stores player's location, inventory, effects, gamemode and health before they join a game so they don't lose it after they quit a game.