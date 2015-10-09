# Cheat Sheet
**!** → Print cell to stdout
* !ASII (Outputs ASCII equivalent)
* !INT (Outputs integer equivalent)
* !HEX (Outputs hexadecimal equivalent)
* !BIN (Outputs binary equivalent)
* !NEWLINE (Prints a newline)

***

**@** → Move tape head
* @> (Move right 1 cell)
* @< (Move left 1 cell)
* @>n (Move left n cells)
* @<n (Move right n cells)

***

**"** → Print string
* "string here" (Outputs string to stdout)

***

**[** → Create loop/if statement
* [/0]~loop (Create a loop named loop, that works when cell is NOT equal to zero)
* [=0]~loop (Create a loop named loop, that works when cell is equal to zero)
* [>0]~loop (Create a loop named loop, that works when cell is greater than zero)
* [<0]~loop (Create a loop named loop, that works when cell is less than zero)

***

**\+** → Add to the current cell
* +5 (Add 5 to the current cell)

***

**\-** → Subtract from the current cell
* -5 (Subtract 5 from the current cell)

***

**^** → Load in a module
* ^libpico.math (Loads in the LibPico Math module)
* ^libpico.cellman (Loads in the LibPico Cell Management module)

***

**$** → Execute a loaded function
* $add (Runs the LibPico Math module "add" function, if loaded)

***

**%** → Start a new function
* %myFunction (All code below, until closing tag, will be inside the function)

***

**/** → End a function
* /myFunction (All code above, until starting tag, will be inside function)