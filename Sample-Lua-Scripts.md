# Sample Lua Scripts

RanseiConsole supports scripting using Lua. You can run a lua script by:

`dotnet RanseiConsole.dll lua "C:\path\to\script.lua"`

As a brief rundown, you have access to the following:

- service (an [IDataService](https://github.com/Deijin27/RanseiLink/blob/master/Core/Services/IDataService.cs), a collection of services with the ability to retrieve and save data)
- [enums](https://github.com/Deijin27/RanseiLink/tree/master/Core/Enums) (provides you with the ids pokemon, moves, etc.)
- lists of all enum items (under then name: \<name\>s e.g. PokemonId -> PokemonIds)

To start with scripting you need to first select or create a mod via the console. You can view your currently selected mod with

`dotnet RanseiConsole.dll current mod`

create a mod with

`dotnet RanseiConsole.dll create mod "C:\path\to\rom.nds" --name MyMod --author Mia`

when you're done you can write to the rom file with

`dotnet RanseiConsole.dll commit mod "C:\path\to\rom.nds"`

## Change Ability

The following script will change umbreon's ability to blaze

```
local id = PokemonId.Umbreon
local umbreon = service.Pokemon:Retrieve(id)
umbreon.Ability1 = AbilityId.Blaze
service.Pokemon:Save(id, umbreon)
```

all the services follow a similar pattern of `Retrieve` and `Save`

## Swap Atk with Def for all pokemon

```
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

```
function randomChoice(items)
    return items[math.random(#items)]
end
```

then we can go through each move and set it to a random type

```
local moveService = using(service.Move:Disposable())

for index, id in ipairs(MoveIds) do
    local move = moveService:Retrieve(id)
    move.Type = randomChoice(TypeIds)
    moveService:Save(id, move)
end
```