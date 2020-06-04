## Puzzles

A puzzle is an _n x n_ grid of cells, each of which can be either:

1. Empty
2. Black
3. Filled with a letter A-Z

***n*** must be odd. The black spaces in the puzzle are symmetrical
along the _(1,n)--(n,1)_ axis.

There is a design phase, where a new puzzle is
set up with a specific size and set of black
cells (see [[Grids|grids]]).
Following this, the user adds letters
to the puzzle. At the same time (or at the end),
clue are entered for the across and down words.

The [puzzle object](../../crossword/blob/master/puzzle.py) constructor
requires a **grid** object.