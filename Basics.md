In Pico, there are two things you can edit through code, the output (what gets spit out at the end) and the tape. (it's worth looking into [turing machines](http://en.wikipedia.org/wiki/Turing_machine) and [brainfuck](http://en.wikipedia.org/wiki/Brainfuck) to get a good grasp of this concept) The tape is a infinetly long (kinda) list of cells, which contain a number. Initially, all cells contain the number zero, but you can change these programmatically, and create some rudimentary programs. For example, the following Pico program will out put "A":

```
+6
[/0]~main
@>
+10
@<
-1
[END]~main
@>
+5
!ASCII
HALT
```

Well, how the hell does that work!? Simple, first we set the #0 cell to 6 (6 plus 0 = 6) then we have an if statement/loop, if the current cell (#0 = 6) does NOT contain a 0, then move on to the next instruction, other wise jump down to the `[END]` tag. #0 is set to 6 so we can keep moving. `@>` moves the tap one cell to the right, then we add 10 to that new cell, then jump back to the cell we started with and subtract one. Now we're at the `[END]` tag, we run the test again, is the current cell 0? if not, we jump back up to the `[/0]` statement and do the loop again, otherwise we continue though our program, in this case the loop would loop 6 times, then exit with the 2nd cell being 60, we multiplied! Next, we move to that 2nd cell, and add 5, then print it to the screen as a ASCII character, 65 = A in ASCII, so we get:

```
$ pico extra/sample.pco
A
$
```

Now make it do something useful!