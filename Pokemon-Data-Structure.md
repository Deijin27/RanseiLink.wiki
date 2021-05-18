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

![](https://i.imgur.com/Jyexa87.png)

## Name Explanation

From testing, name seems to be terminated at the first 0x00 byte. If no 0x00 is encountered, there seems to be a length cap of 17 bytes, which can extend into unrelated data.

## Encounterable Flag Explanation

Bit flag at an offset determined by:

`shift = locationId * 3 + (requiresLevel2 ? 1 : 0)`

requiresLevel2 refers to the fact that they can only be encountered if the initial encounter area at that location is level 2.

First few as example:

```
   -- aurora
0: Igglybuff, Starly, Staravia, Bidoof, Bibarel, Meowth, Persian, Minccino, Cinccino,  
1: Wooper, Igglybuff, Jigglypuff, Starly, Staravia, Bidoof, Bibarel, Meowth, Persian, Minccino, Cinccino, Munchlax, Snorlax, 
2:   --ignis
3: Zubat, Bidoof, Charmander, Charmeleon, Tepig, Pignite, Darumaka, Larvesta,
4: Litwick, Lampent, Charmander, Charmeleon, Chimchar, Monferno, Tepig, Pignite, Darumaka, Larvesta,  
5:  --fontaine
6: Magikarp, Gyarados, Wooper, Bibarel, Spheal, Piplup, Prinplup, 
7: Magikarp, Gyarados, Wooper, Quagsire, Bibarel, Oshawott, Dewott, Piplup, Prinplup,
8: --violight
9: Pichu, Pikachu, Shinx, Mareep, Flaaffy, Joltik, Galvantula, 
10: Pichu, Pikachu, Shinx, Luxio, Mareep, Flaaffy, Blitzle, Zebstrika, Joltik, Galvantula, 
```

