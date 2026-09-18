## Welcome to the UncompromisingMode wiki!

This wiki covers technical aspects for creating mods and addons, for the actual wiki, see [here](https://uncompromisingmode.wiki.gg).

***
## Checking if Uncompromising Mode is enabled.

Uncompromising Mode provides the `UNCOMPROMISING_MODE` global variable, a string, with 2 possible values: `"LIVE"` or `"BETA"` 
To check this variable without running into crashes, use `rawget` 

```lua
local um_version = GLOBAL.rawget(GLOBAL, "UNCOMPROMISING_MODE")  
local um_beta_enabled = um_version == "BETA" --check if beta UM is enabled
local any_version_enabled = um_version ~= nil --check if any UM is enabled

--if you wish to simply check if any UM version is enabled:
if GLOBAL.rawget(GLOBAL, "UNCOMPROMISING_MODE") ~= nil then
    print("Any um enabled")
end
```

Do keep in mind that, depending on where you are accessing this variable, you may need to have a *lower* priority than Uncompromising Mode's, which is `-10` .



***
## Adding Custom modded character veteran's curses

NOTE: FOR "ON THE ROCKS" v1.5+

Uncompromising Mode provides support for easily adding custom Veteran's Curse effects for modded characters though the `UMToggleUniqueVetCurse` in your character's instance, with 2 arguments, `inst` , the character entity, and `toggle` , a boolean value, which is `true` when enabling the curse, and `false` when disabling it.

Without a custom curse, it will default to Wilson's (increased damage taken and hunger drain)

Additionally, every character recieves the `vetcurse` tag when cursed.

```lua
local function ToggleUniqueVetCurse(inst, toggle)
    if toggle then
        inst.components.combat.damagemultiplier = 0.5
    else
        inst.components.combat.damagemultiplier = 1
    end
end

local function master_postinit(inst)
    --[other character stuff here]
    inst.UMToggleUniqueVetCurse = ToggleUniqueVetCurse
end
```



***
## Adding custom Webbed Creature loot.

NOTE: FOR "ON THE ROCKS" v1.5+

Uncompromising Mode provides support for easily adding custom Webbed Creature cocoons.

Webbed Creatures are defined in the table `UMWebbedCreatureUtil`, returned by `scripts/webbedcreatureloot.lua` , which has the follow table values: `CHARACTER` - for shrouded (character) cocoons, `DEFAULT` - for standard cocoons, and `SHIPWRECKED` - for IA Shipwrecked integration.

The key of these tables are the uppercase prefab of the entity inside the cocoon, and has 3 fields:

`size` (int): a number of 0 to 2 - we recommend using `UMWebbedCreatureUtil.COCOON_SIZE` for readability. it has 3 values: `SMALL` (0), `MEDIUM` (1), `LARGE` (2) (NOTE: `CHARACTER` defaults this to `1` )

`name` (str): the prefix name of the cocoon. We recommend re-using exising prefixes. (NOTE: `CHARACTER` defaults this to `"Shrouded"` )

`loot` (table): A array table containing the loot entries

    prefab (str|fn): The prefab name of the item. Or a function, with no arguments, that returns a string.
    amount (int): The amount of items to drop. (Must be greater than 0.)
    chance (float): The chance of the item dropping, as a float (0 - 1) 
    use_durability (bool): For items with durability (finiteuses, fueled, perishable, armor), randomly sets the durability between 25%-100%
    lootfn (fn): A function that runs when the item is dropped, with 2 arguments `inst` - the newly spawned item & `cocoon` - the cocoon that dropped the item.



Additionally, `UMWebbedCreatureUtil` also has some helper functions:
`Item(prefab, count?, chance?, use_durability?, lootfn?): table` (str|fn, int, float, bool, fn): returns a loot entry table with default values for `count` (1), `chance` (1), `use_durability` (false) and `lootfn` (nil)

`RandomItem(...): fn` : (str...): Returns a function that returns a random string from the provided strings, for example: `Item(RandomItem("redgem", "bluegem"))` 

`AddCompatCharacterCocoon(modid, character, loot_pool)` : (str, str, table): Adds a cocoon for character `character` with loot `loot_pool` if mod of ID 
`modid` is enabled. `moid` being the mod's Workshop id. (e.g. 3484995444)

`AddCocoon(creature, size, prefix, sw?)` : (str, int, str, bool): Adds a basic cocoon for creature `creature` with size `size` and prefix `prefix` . If `sw` then it adds it to SW cocoons instead. 

`AddCharacterCocoon(character, loot_pool)` : (str, table): Adds a cocoon for character `character` with loot `loot_pool` .

```lua
--UNCOMPROMISING_MODE may not exist yet, but it will exist at AddSimPostInit
AddSimPostInit(function()
    --check if UM is enabled.
    if rawget(GLOBAL, UNCOMPROMISING_MODE) ~= nil then
        local UMWebbedCreatureUtil =require "webbedcreatureloot"
        local Item = UMWebbedCreatureUtil.Item
        local COCOON_SIZE = UMWebbedCreatureUtil.COCOON_SIZE
        
        --add a new cocoon
        UMWebbedCreatureUtil.AddCocoon("straw_beefalo", COCOON_SIZE.LARGE, "Hairy", {
            Item("cutgrass", 6),
            Item("cutgrass", 6, .5),
            Item("twigs", 6),
            Item("twigs", 6, .5),
        })

        --add a new character cocoon
        UMWebbedCreatureUtil.AddCharacterCocoon("wanana", {
            Item("cave_banana", 6),
            Item(RandomItem("bananapop", "frozenbananadaiquiri"), 1, .75),
            Item("twigs", 6),
            Item("cutgrass", 6, .5),
        })
    end
end)
```



***
## Gemology: The Mineral Logbook

The Mineral Logbook is the **client-side** persistent discovery system for Gemology. It is accessible though the global `TheMineralLogbook` 
Gem data is saved in the KEY: VALUE field `known_gems` , with the key being the gem prefab, a string, and the value being the discovered tier, a number.

Tiers in the mineral logbook range from 0 to 3, by default. These values are stored as the globals `MIN_GEM_TIER` and `MAX_GEM_TIER` , respectively.
For the actual enchanting levels on equipment, however, the minimum is `MIN_GEM_ENCHANT_TIER` (1)

Players automatically discover gems at tier `0` by simply observing them, and at `1` by using the gem on the Gem Forge. Any higher tiers must be discovered by using Gem Magnifiers

Aside from the data management methods, there are a few useful ones:
`AddNewGem(gem, tier)` : (str, int): Adds a gem `gem` with tier `tier` to `known_gems` if the previous tier is less than `tier` or nil.

`SetGem(gem, tier)` : (str, int): Sets gem `gem` with tier `tier` to `known_gems` .

`IsGemKnown(gem): boolean, int` : (str): Returns whether the gem is known, and the current known tier.

`DebugClearKnownGems()` : Clears all known gem data.

`DebugDumpKnownGems()` : Prints all known gem data.

`DebugUnlockAllGems()` : Unlocks all gem data.

Since the logbook is client-side, to access it from the server side, you will need to send clients an [RPC](https://kleiforums.com/forums/topic/122473-new-modding-rpcs-api/)
Uncompromising Mode provides with an RPC to unlock gems.

```lua
--we encode the info as json because RPCs only take 1 argument to send and it cannot be a table, json encoding turns it into a string.
SendModRPCToClient(GetClientModRPC("UncompromisingSurvival", "LearnGemologyGem"), sender_list, json.encode({ gem = gem_name, tier = 1 }))
```

***
## Gemology: Gem Definition

Gemology Gems are defined in `GEM_DEFS` , with the key being the prefab name and the value being its definition values.
`fns` (table): A table of all common gemology functions.

    onattack (function(item, owner, target, tier)): A function that runs when a target is attacked with a weapon using this enchantment
    onadjustdamage (function(item, damage, owner, target, tier, calncum)): A function that runs when the weapon component's `GetDamage` method on the item is called, getting the item's weapon function and doing stuff directly with it - `calcnum` ranges from `1` to `3`, each number being useful for avoiding specific damage multipliers: `1` - Before weapon damagetype bonus. `2` - After weapon damagetypebonus. `3` - After combat CalcDamage.
    onupdate (function(item, tier)): A function that runs every second.
    onapply (function(item, tier)): A function that runs when the enchantment is added. Also runs on load.
    onremove (function(item, tier)): A function that runs when the enchantment is removed.
    onwork (function(item, owner, target, tier)): A function that runs when the item enchanted works (chopping, mining, etc)
    onequip (function(item, owner, tier)): A function that runs when the item is equipped.
    onunequip (function(item, owner, tier)): A function that runs when the item is unequipped.
    
`color` (table): RGB value of the gem's color in the UI. (Text/Durability border)

`desc` (table): A table of strings for the description of each tier in the Scrapbook and Insight. Each index corresponds to the respective tier. Reminder that lua tables start at idx 1.

`createprefab` (boolean): If true, will create a prefab.

`build` (string): The prefab's anim build name. As well as being in the Scrapbook, it will be used as the anim build of the prefab if `createprefab` is true.

`bank` (string): The prefab's anim bank name.   ^

`anim` (string): The prefab's anim name.        ^

`img` (string): The prefab's texture name WITH the file extension (.tex). Only for Scrapbook.

`atlas` (string): The prefab's atlas name WITH the file extension (.xml). Only for Scrapbook.

`post_fn` (function(inst)): A function that after the prefab is created if `createprefab` is true.

Every Gem enchantable item has two fields called `volatile_gemology_data` and `persistent_gemology_data` , which holds any relevant data for gems. For example:

```lua
item.persistent_gemology_data["gem_name"].foo = true
item.volatile_gemology_data["gem_name"].bar = {thing = 1}
```

These tables are automatically removed and added when the enchantment is removed/added.

Persistent, as the name implies, is saved and loaded, volatile is not. This is so we can save some gem-specific data so it can properly revert when removed.

To add a new gem, simply add it to the `GEM_DEFS` table. For prefab creation, however, your mod's priority probably needs be lower than UM's.*

*Needs testing.

Example:
```lua
if rawget(GLOBAL, UNCOMPROMISING_MODE) ~= nil then
    --gemology-related defs and fns are under the UMGemologyFns global.
    --GEM_DEFS: the defs table
    --DamageGem: Helper function to damage a gem's durability, with necessary safeguards.
    --GEM_LOOKUP: A Key-Value table where the key a numerical representation of the index of a gem in GEM_DEFS, and the value is the key in GEM_DEFS.
    local GEM_DEFS = UMGemologyFns.GEM_DEFS
    local DamageGem = UMGemologyFns.DamageGem

    GEM_DEFS["awesome_gem"] = {
        fns = {
            onattack = function(item, owner, target, tier)
                target.components.health:Kill()
                DamageGem("awesome_gem", 1/tier)
            end
        },
        color = RGB(1,1,0),
        desc = {
            "Instantly kills targets. 1 Use",
            "Instantly kills targets. 2 Uses",
            "Instantly kills targets. 3 Uses"
        },
        createprefab = true,
        build = "gemology_awesome_gem",
        bank = "gemology_awesome_gem",
        anim = "idle",
        img = "gemology_awesome_gem.tex",
        atlas = "gemology_awesome_gem.xml",
        post_fn = function(inst)
            local x,y,z = inst.Transform:GetWorldPosition()
            SpawnPrefab("cutgrass").Transform:SetPosition()
        end
    }
end
```