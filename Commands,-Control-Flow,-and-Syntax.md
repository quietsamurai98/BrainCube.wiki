## Pointer declaration
 * Pointers are implicitly declared by referencing them for the first time.  
   * Pointers that have not been declared may not be referenced in a CFB's conditional.  
 * Any time a pointer is referenced outside of a CFB's conditional, it must be followed by a pair of command parentheses.  
   * Referencing a new pointer with an empty set of command parentheses can be thought of as an explicit declaration of the pointer.
 * Pointers are initialized to position [0][0][0].
 * Pointer scope is limited to...
   * All code that comes after the declaration, if implicitly declared *outside* a CFB.
   * All code that comes after the declaration that is contained within the CFB that the pointer was declared in, or any CFB within it.  
 * Pointer names may not...
   * Only contain numbers.
   * Be a system command.
   * Contain any white space characters.
   * Contain any non-angle brackets: `(){}[]`  

## Pointer instructions
 * To instruct a pointer to execute a command or series of commands, write the name of the pointer, immediately followed by a pair of parentheses containing zero or more commands. These parentheses are called *command parentheses* in this documentation.  
   * Example: `my_ptr(+>+>+)` will set increment cells [S][T][C], [S][T][C+1], and [S][T][C+2] by one.
<table>

  <tr>
    <th colspan="2">Pointer Movement Commands</th>
  </tr>
  <tr>
    <td>&gt;</td>
    <td>Move from [S][T][C] to [S][T][C+1]</td>
  </tr>
  <tr>
    <td>&lt;</td>
    <td>Move from [S][T][C] to [S][T][C-1]</td>
  </tr>
  <tr>
    <td>^</td>
    <td>Move from [S][T][C] to [S][T+1][C]</td>
  </tr>
  <tr>
    <td>v</td>
    <td>Move from [S][T][C] to [S][T-1][C]</td>
  </tr>
  <tr>
    <td>*</td>
    <td>Move from [S][T][C] to [S+1][T][C]</td>
  </tr>
  <tr>
    <td>@</td>
    <td>Move from [S][T][C] to [S-1][T][C]</td>
  </tr>
  <tr>
    <th colspan="2">Data Modification Commands</th>
  </tr>
  <tr>
    <td>+</td>
    <td>Increment the value of the target cell by 1</td>
  </tr>
  <tr>
    <td>-</td>
    <td>Decrement the value of the target cell by 1</td>
  </tr>
  <tr>
    <th colspan="2">Console IO Commands</th>
  </tr>
  <tr>
    <td>.</td>
    <td>Output the value of the target cell as a character with an ASCII code of (value mod 256), *not* followed by a newline</td>
  </tr>
  <tr>
    <td>`</td>
    <td>Output the value of the target cell in binary, followed by a newline</td>
  </tr>
  <tr>
    <td>:</td>
    <td>Output the value of the target cell as a base&lt;sub&gt;10&lt;/sub&gt; numeral followed by  a newline</td>
  </tr>
  <tr>
    <td>,</td>
    <td>Get a byte of data from the console as an ASCII character *without* requiring a newline, and set the target cell's value to the ASCII value mod 2&lt;sup&gt;2&lt;sup&gt;S&lt;/sup&gt;&lt;/sup&gt;</td>
  </tr>
  <tr>
    <td>'</td>
    <td>Get data from the console as a binary number, requiring a newline, and set the target cell's value to the binary value mod 2&lt;sup&gt;2&lt;sup&gt;S&lt;/sup&gt;&lt;/sup&gt;</td>
  </tr>
  <tr>
    <td>;</td>
    <td>Get data from the console as a base&lt;sub&gt;10&lt;/sub&gt; number, requiring a newline, and set the target cell's value to the base&lt;sub&gt;10&lt;/sub&gt; value mod 2&lt;sup&gt;2&lt;sup&gt;S&lt;/sub&gt;&lt;/sub&gt;</td>
  </tr>
</table>

## System Commands
 * There are two system commands that are used to communicate with the interpreter directly, rather than to manipulate pointers.  
 * System commands must appear outside command parentheses and FCS conditionals.  
 * The two system commands are:  
    `!`: Stop program execution  
    `?`: Perform a garbage collection

## Control Flow Blocks (CFBs)
 * Control flow blocks have two components: the conditional, and the instruction block.
   * The conditional must contain a pointer.  
     *If the value of the pointer's target cell is zero, the CFS will either not execute, or will stop executing.
 * While loops
   * Format: `(conditional)[instruction block]`  
   * Example: `(myptr)[myptr(-)]` will decrement the value of myptr's target cell *while* myptr's target cell is not equal to zero.  
 * If statements
   * Format: `(conditional){instruction block}`  
   * Example: `(myptr){myptr(-)}` will decrement the value of myptr's target cell *if* myptr's target cell is not equal to zero.