# Sample Lua Scripts

RanseiConsole supports scripting using Lua. You can run a lua script by:

`dotnet RanseiLink.Console.dll lua "C:\path\to\script.lua"`

As a brief rundown, you have access to the following:

- service (an [IDataService](https://github.com/Deijin27/RanseiLink/blob/master/Core/Services/IDataService.cs), a collection of services with the ability to retrieve and save data)
- [enums](https://github.com/Deijin27/RanseiLink/tree/master/Core/Enums) (provides you with the ids pokemon, moves, etc.)
- lists of all enum items (under then name: \<name\>s e.g. PokemonId -> PokemonIds)

To start with scripting you need to first select or create a mod via the console. You can view your currently selected mod with

`dotnet RanseiLink.Console.dll current mod`

create a mod with

`dotnet RanseiLink.Console.dll create mod "C:\path\to\rom.nds" --name MyMod --author Mia`

when you're done you can write to the rom file with

`dotnet RanseiLink.Console.dll commit mod "C:\path\to\rom.nds"`

## Change Ability

The following script will change umbreon's ability to blaze

```lua
local id = PokemonId.Umbreon
local umbreon = service.Pokemon:Retrieve(id)
umbreon.Ability1 = AbilityId.Blaze
service.Pokemon:Save(id, umbreon)
```

all the services follow a similar pattern of `Retrieve` and `Save`

## Swap Atk with Def for all pokemon

```lua
local pokemonService = using(service.Pokemon:Disposable())

for index, id in ipairs(PokemonIds) do
    local poke = pokemonService:Retrieve(id)
    local atk = poke.Atk
    poke.Atk = poke.Def
    poke.Def = atk
    pokemonService:Save(id, poke)
end
```
First we get a disposable pokemon service. This is useful if you find your scripts are running a little slow when doing lots of things. The usual Retrieve and Save methods open the file, get the data, then close the file. The disposable service keeps the file handle open until you call `pokemonService:Dispose()`. The example makes use of the utility function `using` which automatically calls `Dispose` at the end of the script so you don't have to worry about it.

The PokemonIds are just a lua table of all the ids, thus you can enumerate it with standard lua methods - in the example `ipairs`.

## Randomize the type of moves

To randomize the type of all moves, we first need a random choice function

```lua
function randomChoice(items)
    return items[math.random(#items)]
end
```

then we can go through each move and set it to a random type

```lua
local moveService = using(service.Move:Disposable())

for index, id in ipairs(MoveIds) do
    local move = moveService:Retrieve(id)
    move.Type = randomChoice(TypeIds)
    moveService:Save(id, move)
end
```

## Output what pokemon are currently encounterable in each location

This produces a reverse grouping of the IsEncounterable property of a pokemon.

```lua
local pokemonService = using(service.Pokemon:Disposable())

local encounterableTable = {}

-- iterator for values of an array table so we don't have to use ipairs every time
function values(tbl)
    local i = 0
    return function()
        i = i + 1
        return tbl[i]
    end
end

for kingdom_id in values(KingdomIds) do
    encounterableTable[kingdom_id] = {default={}, lv2={}}
end

for pokemon_id in values(PokemonIds) do
    local pokemon = pokemonService:Retrieve(pokemon_id)
    for kingdom_id in values(KingdomIds) do
        if (pokemon:GetEncounterable(kingdom_id, false)) then
            table.insert(encounterableTable[kingdom_id].default, pokemon_id:ToString())
        end
        if (pokemon:GetEncounterable(kingdom_id, true)) then
            table.insert(encounterableTable[kingdom_id].lv2, pokemon_id:ToString())
        end
    end
end

-- do values(KingdomIds) plus the first line rather than pairs(encounterableTable) to preserve KingdomId order
for kingdom_id in values(KingdomIds) do
    local encounterableForKingdom = encounterableTable[kingdom_id]
    print(kingdom_id:ToString() .. ":")
    print("    Default Area : " .. table.concat(encounterableForKingdom.default, ", "))
    print("    Lv2 Area     : " .. table.concat(encounterableForKingdom.lv2, ", "))
end
```