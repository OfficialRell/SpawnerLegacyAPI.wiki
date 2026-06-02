spawnerlegacy.command.main:
> description: Allow players to manipulate with this plugin<br>
> default: op

spawnerlegacy.command.shop:
> description: Allow to open spawners shop<br>
> default: true

spawnerlegacy.command.drops:
> description: Allow to get spawner drops<br>
> default: true

spawnerlegacy.command.locations:
> description: Allow to view spawner locations<br>
> default: true

spawnerlegacy.command.trust:
> description: Allow to manipulate with spawner trusted players<br>
> default: true
     
spawnerlegacy.change:
> description: Allow players to change spawner type with a spawn egg<br>
> default: true

spawnerlegacy.stack:
> description: Allow players to stack spawners<br>
> default: true

spawnerlegacy.place:
> description: Allow players to place spawners<br>
> default: true

spawnerlegacy.break:
> description: Allow players to break spawners<br>
> default: true
     
spawnerlegacy.breaking.bypass.requirements:<br>
> description: Allow players to bypass all breaking requirements<br>
> default: false

spawnerlegacy.unbreakable.bypass:
> description: Allow players to bypass unbreakable spawners<br>
> default: false

spawnerlegacy.upgrades.open:
> description: Allow players to open spawner upgrades<br>
> default: true

spawnerlegacy.upgrades.buy:
> description: Allow players to upgrade spawners<br>
> default: true

spawnerlegacy.shop.buy.open:
> description: Allow players to open spawner buy shop<br>
> default: true

spawnerlegacy.shop.buy.purchase:
> description: Allow players to purchase spawners<br>
> default: true

spawnerlegacy.shop.sell.open:
> description: Allow players to open spawner sell shop<br>
> default: true

spawnerlegacy.shop.selection.open:
> description: Allow players to open spawner shop selector<br>
> default: true

spawnerlegacy.ownership.bypass.limit:
> description: Allow players to bypass spawner owning limit<br>
> default: false

spawnerlegacy.ownership.bypass.breaking:
> description: Allow players to bypass owned spawner breaking cancelation<br>
> default: false

spawnerlegacy.ownership.bypass.stacking:
> description: Allow players to bypass owned spawner stacking cancelation<br>
> default: false

spawnerlegacy.ownership.bypass.changing:
> description: Allow players to bypass owned spawner changing with an egg cancelation<br>
> default: false

spawnerlegacy.ownership.bypass.interact:
> description: Allow players to bypass owned spawner upgrade opening cancelation<br>
> default: false

spawnerlegacy.ownership.bypass.upgrading:
> description: Allow players to bypass owned spawner upgrading cancelation<br>
> default: false

spawnerlegacy.natural.bypass.breaking:
> description: Allow players to bypass natural spawner breaking cancelation<br>
> default: false

spawnerlegacy.natural.bypass.stacking:
> description: Allow players to bypass natural spawner stacking cancelation<br>
> default: false

spawnerlegacy.natural.bypass.changing:
> description: Allow players to bypass natural spawner changing with an egg cancelation<br>
> default: false

spawnerlegacy.natural.bypass.interact:
> description: Allow players to bypass natural spawner upgrade opening cancelation<br>
> default: false

spawnerlegacy.natural.bypass.upgrading:
> description: Allow players to bypass natural spawner upgrading cancelation<br>
> default: false

spawnerlegacy.allow.*:
> description: Allow players to manipulate a specific spawner type<br>
> default: true<br>
     
spawnerlegacy.breaking.allow.*:
> description: Allow players to break a specific spawner type<br>
> default: true<br>
> requires option: `Breaking -> allow-permissions -> true`

spawnerlegacy.placing.allow.*:
> description: Allow players to place a specific spawner type<br>
> default: true<br>
> requires option: `Placing -> allow-permissions -> true`

spawnerlegacy.stacking.allow.*:
> description: Allow players to stack a specific spawner type<br>
> default: true<br>
> requires option: `Stacking -> allow-permissions -> true`