Creating a SkyWars game is simple as fuck. All you need to do is execute `/sw create <game>` where `<game>` is the name you'd like to give to this game/arena/map. In the next step, the plugin will tell you to select two vertexes/points/blocks. 

> ## Why do I need to select two vertexes?
> The chunks that fall under the area under these vertexes will be cached before the game starts, and restored once the game ends. Ofcourse, this means the Y-coordinate of the vertex is unneeded/unused. This is a much harddrive-friendly way to restore "world". This also means you can have MULTIPLE skywars games in the same world, just make sure they are distant enough from each so players cannot see other players' nametags.

> **How much should I care about not having MULTIPLE worlds over having MULTIPLE skywars games hosted in one world?**<br>
Very much. I've seen numerous SkyWars servers have a dedicated world per game. That would be 15 loaded worlds for creating 15 different games. Uh, that sounds bad. To make it worse, some servers tend to UNLOAD the world after every game ends. Maybe ask your CPU sometime, _"How are the 150 million worlds going 😏?"_. Your CPU will hate you from then onwards.

Once that's done, you'll be asked to set the player spawn points for your game. This will be where the players will spawn when they join the game. You can set spawnpoints using `/sw addspawn <game>`. There is **NO LIMIT** to how many spawns you can add, so keep adding until you are satisfied.

After doing the spawns, you will need to execute `/sw finalize <game>` to publish the game. Optionally, you can execute `/sw save` after publishing the game, considering you are one of those people who don't to lose data to random segmentation faults from other plugins.

That's it, congratulations and a pat on the back from me. Use `/sw join <game>` to join your very first game.