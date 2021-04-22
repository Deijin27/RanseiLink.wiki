# Pokemon Data Structure

The data on pokemon is stored at `/data/Pokemon.dat`.

It is a list of fixed length (0x30 bytes) blocks, each containing the data of a particular pokemon. The data is compressed into what seems to be UInt32 segments (inferred from start positions of values).

Figuring out what everything means is work in progress.

Relevant enums:

- [Pokemon](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/PokemonId.cs)
- [Type](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/TypeId.cs)
- [Ability](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/AbilityId.cs)
- [Move](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/MoveId.cs)
- [Item](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/ItemId.cs)
- [Warrior Gender](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/GenderId.cs)
- [Location](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/LocationId.cs)

The following is the bits of each segment in reversed order, with known values color coded. 

![](https://i.imgur.com/UYsx8E3.png)