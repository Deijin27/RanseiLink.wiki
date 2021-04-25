# Saihai (Warrior Skill) Data Structure

The data on warrior skills is stored at `/data/Saihai.dat`.

It is a list of fixed length (0x1C bytes) blocks, each containing the data of a particular skill. The data is compressed into what seems to be UInt32 segments (inferred from start positions of values).

Figuring out what everything means is work in progress.

Relevant enums:

- [Saihai](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/SaihaiId.cs)
- [Effect](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/SaihaiEffectId.cs)
- [Target](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/SaihaiTargetId.cs)

The following is the bits of each segment in reversed order, with known values color coded. 

![](https://i.imgur.com/ZxXi9ZC.png)