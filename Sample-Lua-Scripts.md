# Sample Lua Scripts

RanseiConsole supports scripting using Lua. You can run a lua script by:

`dotnet RanseiConsole.dll lua "C:\Path\To\Script.lua"`

You can view help for using lua scripts with

`dotnet RanseiConsole.dll lua help`

But as a brief rundown, you have access to the following globals:

- service (an IDataService, with the ability to retrieve and save data)
- enums (provides you with the ids pokemon, moves, etc. These refer to the things that are in that position in the original game, not necessarily what you have put there through edits)
- luanet (useful to allow iteration of C# types)

To start with scripting you need to first load a rom into appdata. This can be done via the console, 

`dotnet RanseiConsole.dll loadrom "C:\Path\To\Rom.nds"`

or within the script itself

`service:LoadRom([[C:\Path\To\Rom.nds]])`

Then once you're done, you can commit those changes using 

`dotnet RanseiConsole.dll commitrom "C:\Path\To\Rom.nds"`

or in a script

`service:CommitToRom([[C:\Path\To\Rom.nds]])`

## Change Ability

The following script will change umbreon's ability to blaze

```
local id = PokemonId.Umbreon
local umbreon = service:Retrieve(id)
umbreon.Ability1 = AbilityId.Blaze
service:Save(id, umbreon)
```

## Swap Atk with Def for all pokemon

Note two things in the following script

1. `luanet.each` to iterate through the pairs in a C# `Dictionary`
1. `kvp` is a C# `KeyValuePair`, the id is the `Key`, and the pokemon is the `Value`

```
for kvp in luanet.each(service:AllPokemon()) do
    local poke = kvp.Value
    local atk = poke.Atk
    poke.Atk = poke.Def
    poke.Def = atk
    service:Save(kvp.Key, poke)
end
```

