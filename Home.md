## Welcome to the UncompromisingMode wiki!

This wiki covers technical aspects for creating mods and addons, for the actual wiki, see [here](https://uncompromisingmode.wiki.gg).

***
## Adding custom Webbed Creature loot.

NOTE: FOR "ON THE ROCKS" v1.5+

Uncompromising Mode provides support for easily adding custom Webbed Creature cocoons.

Webbed Creatures are defined in the global `COCOON_DEFS` , which has the follow table values: `CHARACTER` - for shrouded cocoons, `DEFAULT` - for standard cocoons, and `SHIPWRECKED` - for IA Shipwrecked integration.

The key of these tables are the uppercase prefab of the entity inside the cocoon, and has 3 fields:
`size` (int): a number of 0 to 2 - we recommend using the `COCOON_SIZE` global for readability. it has 3 values: `SMALL` (0), `MEDIUM` (1), `LARGE` (2) (NOTE: `CHARACTER` defaults this to `1` )
`name` (str): the prefix name of the cocoon. We recommend re-using exising prefixes. (NOTE: `CHARACTER` defaults this to `"Shrouded"` )
`loot` (table): A array table containing the loot entries
    `prefab` (str|fn): The prefab name of the item. Or a function, with no arguments, that returns a string.
    `amount` (int): The amount of items to drop. (Must be greater than 0.)
    `chance` (float): The chance of the item dropping, as a float (0 - 1) 
    `use_durability` (bool): For items with durability (finiteuses, fueled, perishable, armor), randomly sets the durability between 25%-100%
    `lootfn` (fn): A function that runs when the item is dropped, with 2 arguments `inst` - the newly spawned item & `cocoon` - the cocoon that dropped the item.

  
Additionally, we also provide some helper functions:
`Item(prefab, count?, chance?, use_durability?, lootfn?): table` (str|fn, int, float, bool, fn): returns a loot entry table with default values for `count` (1), `chance` (1), `use_durability` (false) and `lootfn` (nil)
`RandomItem(...): fn` : (str...): Returns a function that returns a random string from the provided strings, for example: `Item(RandomItem("redgem", "bluegem"))` 
`AddCompatCharacterCocoon(modid, character, loot_pool)` : (str, str, table): Adds a cocoon for character `character` with loot `loot_pool` if mod of ID `modid` is enabled. `moid` being the mod's Workshop id. (e.g. 3484995444)
`AddCocoon(creature, size, prefix, sw?)` : (str, int, str, bool): Adds a basic cocoon for creature `creature` with size `size` and prefix `prefix` . If `sw` then it adds it to SW cocoons instead. 
`AddCharacterCocoon(character, loot_pool)` : (str, table): Adds a cocoon for character `character` with loot `loot_pool` .

