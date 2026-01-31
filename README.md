This is a datapack for making custom blood on the clocktower maps.

It's written in a custom datapack transpiled language - [yaoi](https://github.com/TheDrawingCoder-Gamer/yaoigen).
To compile make sure to use the latest commit of yaoigen and compile.


### Required mods

* Fabric Loader
* Fabric API
* Simple Voice Chat
* Simple Voice Chat Enhanced Groups

Suggested mods:

* Emotecraft
* Tweakeroo (if you want to use invisibility instead of armor for dead players)



### World Setup

A new world will need at least:

A house per player
Up to 6 buildings for voice chat
A townsquare with an "execution spot" and a seat, lamp, and lever for each player.

To make the datapack work, you'll have to tell the datapack where everything is in your world, and configure some things.

First, make sure to set the max player count with
```
/function clocktower:world_setup/set_max_count {max:$max}
```
Where $max is the max count.

For each house...

Stand directly inside the door and face _inside_ the house, then run this command:

```
/function clocktower:world_setup/house_marker {player:$playerNum}
```

Where $playerNum is the player number of the house. Player numbers start from 1 and end with the amount of players
your world supports.

To make role storage display work, you'll need to mark each storage box (in my world these are shulkers inside houses).

Use this command while standing on the box:
```
/function clocktower:world_setup/role_storage_marker {player:$playerNum}
```

For each building, you'll need to mark each exit. Each exit can be a max of 3x3, andany blocks in that area that are replacable will be overriden when the door
locks.

The door id will be a number starting with 1 and increasing, and every 6 increases it will loop around to the same building.
So door 1 is building 1, 2 is 2, 3 is 3 ... 6 is 6, 7 is 1. If your buildings all only have one exit, then the id is the same as
the building number.


Stand directly in the center of the exit, and face _inside_ the building, then run this command:

```
/function clocktower:world_setup/door_marker {door:$doorId}
```
Where door id is the door id.


Now to do town square:

For each seat in town square, do this while standing on it:

```
/function clocktower:world_setup/seat_marker {player:$playerNum}
```

Then place a lever on a gold block in front of the seat, and do this:

```
/function clocktower:world_setup/lever_marker {player:$playerNum}
```


And finally, place a copper lamp sticking up from the ground in front of the seat/lever (it will move down one block while voting, so make sure it starts above ground),
stand on it, and do this:
```
/function clocktower:world_setup/vote_marker {player:$playerNum}
```

Finally, you'll have to setup the execution spot. The datapack will handle preventing players from jumping out, but it won't stop them from moving. I suggest using
a cauldron and standing inside of it while doing this.

Run this command to mark the execution spot:

```
/summon minecraft:marker ~ ~ ~ {Tags:["ExecutionMarker"]}
```

Now, find a place that is below ground/in a spot where no player will see, and run this command:

```
/function clocktower:setup_unplaced
```

### Configuration

Some things can be configured.

By default, dead players will be equipped armor and remain visible. If you'd like to use invisibility instead, you can change the scoreboard variable:

```
/scoreboard players set $use_tweakeroo clocktower.data 1
```

This will expect players to have tweakeroo installed and the renderInvisibleEntities option set to true.

You are also always free to edit the code and recompile. If you host an edited version on a public server, or in some public manner
like for a video, I request that you make the original source available somewhere, like the GPLv3 license requires. Of course if it's a private server for just friends
I don't particularly care as that's personal use.

### Running the game

If the storyteller is the operator, setting up is easy. Have them run this command:

```
/function clocktower:become_storyteller
```

Otherwise an operator will have to give the storyteller their items with this command

```
/execute as Storyteller_Username run function clocktower:become_storyteller
```

Where `Storyteller_Username` is their username.

Because of the terms of use of Blood on the Clocktower, you'll need to import the script yourself. You can use the [botcmc_script_importer](https://github.com/TheDrawingCoder-Gamer/botcmc_script_importer) I wrote to do so.

NOTE: Due to the clocktower script tool updating and no alternate data source available yet, you'll currently be unable to use this tool. The developers of the online app have said they
plan on providing an alternate way to access this information in the future. The terms of use forbid any redistribution of tools that incorporate BotC IP, which I would have to include
while there is no way to download these.

This outputs 3 commands to make a Script book, a night sheet, and a shulker with all the role tokens.

You can then use the storyteller book to setup the game and assign everyone to their seats.
