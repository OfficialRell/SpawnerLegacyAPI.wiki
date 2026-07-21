# Spawner filters

* Spawner filters let you target specific spawners and apply different configuration values to them.
* They are useful when you want one setup for one group of spawners and a different setup for another group.
* Filters are defined in `settings.yml` file under the `Filters` section.
* A filter only matches when all of its enabled conditions are true.

# How matching works

* Each filter has a priority value, higher priority is checked first.
* If multiple filters could match, the one with the highest priority is used.
* If no custom filter matches, the plugin falls back to `DEFAULT` value.
* Filters with no valid conditions are ignored.

# settings

* `priority` - filter priority (0 if unset).

* `worlds` - list of world names the filter will apply to.
* `worlds-exclude` - list of world names the filter will not apply to.
* `natural`:
* * `true` to apply only to natural spawners.
* * `false` to apply only to player owned spawners.
* `types` - list of spawner types the filter will apply to.
* `types-exclude` - list of spawner types the filter will not apply to.
* `stack`:
* * checks the spawner stack size.
* * supported operators: `=`, `!=`, `>`, `<`, `>=`, `<=`.
* * example: `stack: '>15'` (only apply to spawners with stack size greater than 15).
* `tags`:
* * list of spawner tags the filter will apply to.
* * `#any` means any tagged spawner.
* `tags-exclude`:
* * list of spawner tags the filter will not apply to.
* * `#any` means exclude all tagged spawners.
* `metadata`:
* * list of metadata keys the filter will apply to.
* * `#any` means any spawner that has metadata.
* `metadata-exclude`:
* * list of metadata keys the filter will not apply to.
* * `#any` means exclude all spawners that have metadata.
* `upgrade-level`:
* * checks total upgrade level with a comparison.
* * supported operators: `=`, `!=`, `>`, `<`, `>=`, `<=`.
* * example: `upgrade-level: '>=5'` (only apply to spawners with total upgrade level greater than or equal to 5).
* upgrades.<upgrade>:
* * checks individual upgrade levels with comparisons.
* * upgrades: `range`, `delay`, `amount`, 'nearby', `xp` and `drops`.
* * supported operators: `=`, `!=`, `>`, `<`, `>=`, `<=`.
* * example:
```yaml
upgrades:
  delay: '<3' # less than 3
  amount: '!=2' # not 2
```
* `sub-filters`:
* * list of spawner filters.
* * applies the filter only if any of the sub-filters match.
* * this mostly should be used to group other filters for easier use.
* * example:
```yaml
Filters:
  FRIENDLY:
    sub-filters: [COW, PIG, SHEEP, ...]
  HOSTILE:
    sub-filters: [ZOMBIE, SKELETON, CREEPER, ...]
```

# Built-in filters

Plugin already has all the spawner types as built-in filters:
|||||||
|---|---|---|---|---|---|
|EMPTY|ALLAY|ARMADILLO|ARMOR_STAND|AXOLOTL|BAT|
|BEE|BLAZE|BOAT|BOGGED|BREEZE|CAMEL|
|CAMEL_HUSK|CAT|CAVE_SPIDER|CHEST_BOAT|CHICKEN|COD|
|COPPER_GOLEM|COW|CREAKING|CREEPER|DOLPHIN|DONKEY|
|DROWNED|ELDER_GUARDIAN|ENDERMAN|ENDERMITE|ENDER_DRAGON|EVOKER|
|EXPERIENCE_BOTTLE|EXPERIENCE_ORB|FOX|FROG|GHAST|GIANT|
|GLOW_SQUID|GOAT|GUARDIAN|HAPPY_GHAST|HOGLIN|HORSE|
|HUSK|ILLUSIONER|IRON_GOLEM|LLAMA|MAGMA_CUBE|MINECART|
|MINECART_CHEST|MINECART_COMMAND|MINECART_FURNACE|MINECART_HOPPER|MINECART_SPAWNER|MINECART_TNT|
|MULE|MUSHROOM_COW|NAUTILUS|OCELOT|PANDA|PARCHED|
|PARROT|PHANTOM|PIG|PIGLIN|PIGLIN_BRUTE|PIG_ZOMBIE|
|PILLAGER|POLAR_BEAR|PUFFERFISH|RABBIT|RAVAGER|SALMON|
|SHEEP|SHULKER|SILVERFISH|SKELETON|SKELETON_HORSE|SLIME|
|SNIFFER|SNOWMAN|SPIDER|SQUID|STRAY|STRIDER|
|TADPOLE|TRADER_LLAMA|TROPICAL_FISH|TURTLE|VEX|VILLAGER|
|VINDICATOR|WANDERING_TRADER|WARDEN|WITCH|WITHER|WITHER_SKELETON|
|WOLF|ZOGLIN|ZOMBIE|ZOMBIE_HORSE|ZOMBIE_NAUTILUS|ZOMBIE_VILLAGER|
|ZOMBIFIED_PIGLIN|ITEM|||||

# Important usage notes

* Use either include or exclude for the same category (`types` vs `types-exclude`, etc.), not both together.
* Names and keys should match exactly (world names, type names, metadata keys, tag names).
* Keep filter names clear and unique so they are easier to manage.
* Start with broader filters and give very specific filters a higher priority.
* If a filter is not working, first check spelling, operator format, and whether the condition values exist in your server setup.