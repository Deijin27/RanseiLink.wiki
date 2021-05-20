# Waza (Move/Attack) Data Structure

The data on pokemon moves is stored at `/data/Waza.dat`.

It is a list of fixed length (0x24 bytes) blocks, each containing the data of a particular move. The data is compressed into what seems to be UInt32 segments (inferred from start positions of values).

Figuring out what everything means is work in progress.

Relevant enums:

- [Move](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/MoveId.cs)
- [Movement Flags](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/MoveMovementFlags.cs)
- [Effect](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/MoveEffectId.cs)
- [Range](https://github.com/Deijin27/RanseiLink/blob/master/Core/Enums/MoveRangeId.cs)

The following is the bits of each segment in reversed order, with known values color coded. 

(Movement Flags wrong for one move: quick attack; also, they are confirmed to not work through in-game testing. Is it unused data and the movement information is somewhere else?)

![](https://i.imgur.com/g2ypsA3.png)