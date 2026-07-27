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
