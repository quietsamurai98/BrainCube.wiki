BrainCube is built upon two core concepts: the memory cube, and the pointers to it.

All the data that a BrainCube program has access to is stored in what is referred to as the Memory Cube.  
The Memory Cube has the following three dimensions, which pointers can traverse in the following ways:  

 1. **C**ells: Pointers can iterate over the cells along a single tape, a la pointers in C/C++. 
    * Example movement: [S][T][C-1] <=> [S][T][C] <=> [S][T][C+1]  
 2. **T**apes: Pointers can iterate over the tapes along a single sheet, a la the `v` and `^` commands in Befunge.
    * Example movement: [S][T-1][C] <=> [S][T][C] <=> [S][T+1][C]  
 3. **S**heets: Pointers can iterate over the sheets along the Memory Cube.
    * Example movement: [S-1][T][C] <=> [S][T][C] <=> [S+1][T][C]  

Each cell can store 2<sup>S</sup> bits, meaning a cell on sheet 0 can hold a bit of data, a cell on sheet 1 can hold a crumb, a cell on sheet 2 can hold a nibble, a cell on sheet 3 can hold a byte, a cell on sheet 4 can hold a chomp, and so on.

If a cell over or under flows, it will wrap around to either 0, the minimum value, or 2<sup>2<sup>S</sup></sup>, the maximum value of the cell, respectively.



All pointers are initialized with position [0][0][0]. It *is* legal to move to negative positions, but attempting to read or write to any cell at a negative position will cause undefined behavior, most likely a SEGFAULT crash.

Garbage collection is automatic and immediate. 
 * The Memory Cube will expand and contract to hold S<sub>max</sub>+1 sheets, with S<sub>max</sub> being the greatest S coordinate of any cell that is non-zero. 
 * Sheets will expand and contract to hold T<sub>max</sub>+1 tapes, with T<sub>max</sub> being the greatest T coordinate of any cell in the sheet that is non-zero.
 * Tapes will expand and contract to hold C<sub>max</sub>+1 cells, with C<sub>max</sub> being the greatest C coordinate of any cell in the tape that is non-zero.