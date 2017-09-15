BrainCube is built upon two core concepts: the memory cube, and the pointers to it.

All the data that a BrainCube program has access to is stored in what is referred to as the Memory Cube. That means you cannot simply create variables or objects by saying `int foo = 5;` like one could in C/C++. Instead, in BrainCube, you can only create pointers that move around the Memory Cube. In documentation, a pointer's location will be written as a set of three bracket pairs, formatted as [S][T][C].  
The Memory Cube has three axes:  
 1. The horizontal axis. 
    * Moving along this axis is functionally identical to moving a pointer over an array in C/C++, or along a traditional memory tape in a language like BF.  
    * The position along this axis is abstractly denoted as **C**, because moving along this axis allows you to change which cell a pointer is targeting. 
    * When writing a pointer's location, the cell position is written last ([S][T][**C**]).  
 2. The vertical axis.
    * Moving along this axis allows you to jump from tape to tape, without changing what cell the pointer is targeting.  
       * Example: If a pointer was targeting the fifth cell on the second tape ([S][1][4]) and you moved it to the third tape, the new position would be [S][2][4], and *not* [S][2][0].
    * The position along this axis is abstractly denoted as **T**, as moving along this axis allows you to change which tape a pointer is targeting.  
    * When writing a pointer's location, the tape position is written second ([S][**T**][C]).  
 3. The normal<sup>[1](#normal-definition)</sup> axis.
    * Moving along this axis allows a pointer to jump from one sheet of tapes to different sheet of tapes, without changing the position along the horizontal or vertical axes.  
      * Example: If a pointer was targeting the fifth cell on the second tape of sheet zero ([0][1][4]) and you moved it to sheet one, the new position would be [1][1][4], and *not* [1][0][0].
    * The position along this axis is abstractly denoted as **S**, as moving along this axis allows you to change which sheet a pointer is targeting.  
    * When writing a pointer's location, the tape position is written first ([**S**][T][C]).  
<sub><sup><a name="normal-definition">1</a>: In this context, normal means "perpendicular to the plane formed by the horizontal and vertical axes"</sub></sup>


Each cell can store 2<sup>S</sup> bits, meaning a cell on sheet 0 can hold a bit of data, a cell on sheet 1 can hold a crumb, a cell on sheet 2 can hold a nibble, a cell on sheet 3 can hold a byte, a cell on sheet 4 can hold a chomp, and so on.

If a cell over or under flows, it will wrap around to either 0 (the minimum value), or 2<sup>2<sup>S</sup></sup> (the maximum value) respectively.

All pointers are initialized with position [0][0][0]. It *is* legal to move to negative positions, but attempting to read or write to any cell at a negative position will cause undefined behavior, most likely a SEGFAULT crash.

For the intents and purposes of BrainCube developers, the Memory Cube can be considered to extend infinitely far in positive directions.  
For the intents and purposes of people writing BrainCube interpreters, see the wiki page on memory allocation and garbage collection.