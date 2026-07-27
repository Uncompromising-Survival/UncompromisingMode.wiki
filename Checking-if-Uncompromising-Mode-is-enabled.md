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
