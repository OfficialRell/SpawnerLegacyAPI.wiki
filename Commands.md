# All player commands

These commands can be accessed by all players.

* /spawnershop:
* * /spawnershop buy - for players to buy spawners
* * /spawnershop sell - for players to sell spawners
* /spawnerdrops - for players to get back spawner drops that were not given to them due to their inventory being full
* /spawnerlocations - to view all placed spawners
* /spawnertrust - for players to manage their trusted player list for their owned spawner
* /spawnercraft - for players to open the spawner crafting nemu

# Operator commands

Server operators with **/spawnerlegacy** command _(/sl for short)_ can manipulate with the plugin.

### /sl give

Lets you give spawner items to players or yourself.

* /sl give [entity^][:metadata?] [amount*] [player?] [values?]
> entity - spawner type<br>
> metadata - spawner metadata<br>
> amount - amount to give<br>
> player - player to give to<br>
> values - custom spawner values<br>
> > {range,delay,amount,nearby,xp,drops},\<charges\>,\<spawnable\><br>
> > Use '-' to use the default value.<br>
> > Example: {5,5,5,3,-,-},100,5000

### /sl item

Lets you give or remove defined items (from prices.yml file) to players or yourself.

* /sl item <key^> <amount*> <player?>
> key - defined item key<br>
> amount - amount to give or remove (use '-')<br>
> player - player to give to

### /sl modify

Lets you modify the spawner you are looking at.

* /sl modify type [entity^]
> entity - spawner type
* /sl modify stack [value*]
> value - spawner stack size
* /sl modify spawnable [value*]
> value - spawnable entity limit amount
* /sl modify charges [value*]
> value - charge amount
* /sl modify owner [player^/uuid*/#none]
> player - name of a player<br>
> uuid - uuid of a player<br>
> #none - use this to set as natural
* /sl modify metadata [metadata^]
> metadata - spawner metadata value (from metadata.yml file)
* /sl modify tags [add/remove] [tag^] [state?]
> tag - spawner tag<br>
> state - tag state<br>
> > permanent - will persist forever<br>
> > temporary - will be removed after a server reset, when unloaded or broken

### /sl modifier

Lets you give modifiers (from modifiers.yml file) to players.

* /sl modifier [key^] [player^] [parameters*]
> key - modifier key<br>
> player - player to give to<br>
> parameters - list of parameters defined by the modifier type

### /sl location

Lets you view, validate and remove player and natural spawner locations.

* /sl location view [player^/#natural] [world^?/#all?]
> player - spawner owner to view<br>
> #natural - natural spawner to view<br>
> world - world to view<br>
> #all - view in all worlds
* /sl location validate [player^/#natural] [world^?/#all?]
> player - spawner owner to validate<br>
> #natural - natural spawners to validate<br>
> world - world to validate<br>
> #all - validate in all worlds
* /sl location clear [player^/#natural] [world^?/#all?] [limit:interval*?]
> player - spawner owner to clear<br>
> #natural - natural spawners to clear<br>
> world - world to clear<br>
> #all - clear in all worlds<br>
> limit:interval:<br>
> > starts a timer that clears _limit_ amount of spawner every _interval_ ticks, this is useful if you want to remove all spawners in batches to not impact the server performance, as this will force load chunks (note, that it will only remove spawners that were once loaded, any newly generated chunks with spawners after the times has ended will not be cleared)<br>
> > Example: 100:20 - clears 100 spawners every 1 second

### /sl active

Displays information about all currently active spawners.

* /sl active [world^/#all]
> world - world to view<br>
> #all - view in all worlds

### /sl pause

Pauses or unpauses entity spawning from all spawners.

* /sl pause [on/off]
> on - enable spawning<br>
> off - disable spawning

### /sl reload

Reloads plugin settings. Alternative: /sl update.

* /sl reload [#all/configuration/language/shop/spawners/recipes]
> #all - reloads all settings<br>
> configuration - reloads configuration file<br>
> language - reloads language file<br>
> shop - reloads shop file<br>
> spawners - reloads all loaded spawners in all worlds<br>
> recipes - reloads crafting file

### /sl reset

* /sl reset [batches*] [interval*]
> batches - amount of location files to remove at a run (should not be large, less than 5)<br>
> interval - ticks per each run (should be at least 20)

### Command arguments

* ? - optional argument
* ^ - provided argument
* \* - custom argument