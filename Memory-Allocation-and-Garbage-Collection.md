Memory allocation is handled by the interpreter automatically, and is deallocated by issuing a garbage collection command. 
 * The Memory Cube will expand to hold S<sub>max</sub>+1 sheets, with S<sub>max</sub> being the largest S coordinate of any non-zero cell. 
 * Sheets will expand to hold T<sub>max</sub>+1 tapes, with T<sub>max</sub> being the greatest T coordinate of any non-zero cell in that sheet.
 * Tapes will expand to hold C<sub>max</sub>+1 cells, with C<sub>max</sub> being the greatest C coordinate of any non-zero cell in the tape.

To better illustrate the way the memory cube grows, imagine a sheet *S* that has cells with values of 1 at the following locations:  
>[S][0][3]  
[S][2][6]  
[S][5][2]

Under these conditions, the sheet's allocated memory can be visualized like this, with [S][0][0] in the lower left corner:  

    0 0 1  
    0  
    0  
    0 0 0 0 0 0 1  
    0  
    0 0 0 1  

As you can see, memory for a structure (a sheet, tape, or cell) is only allocated when it directly precedes a structure of the same dimension (Cell is 0D, tape is 1D, sheet is 2D) that holds non-zero data.
