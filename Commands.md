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

Server operators with **/spawnerlegacy** command (**/sl** for short) can manipulate with the plugin.

### /sl give

* /sl give [entity^][:metadata?] [amount*] [player?] [values?]
> entity - spawner type<br>
> metadata - spawner metadata<br>
> amount - amount to give<br>
> player - player to give (empty to give yourself)<br>
> values - custom spawner values<br>
> > {range,delay,amount,nearby,xp,drops},&lt;charges&gt;,&lt;spawnable&gt;<br>
> > Use '-' to use the default value.<br>
> > Example: {5,5,5,3,-,-},100,5000<br>

### Command arguments

* ? - optional argument
* ^ - provided argument
* * - custom argument