# Tokusei (Pokemon Ability) Data Structure

The data on pokemon abilities is stored at `/data/Tokusei.dat`.

It is a list of fixed length (0x14 bytes) blocks, each containing the data of a particular move. The data is maybe compressed into be UInt32 segments (inferred from start positions of values).

See ability ids [here](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/AbilityId.cs) and ability effects [here](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/AbilityEffectId.cs)

The following is the bits of each segment in reversed order, with known values color coded. 

![](https://i.imgur.com/TvRvBXk.png)