## Grid

A **grid** provides information about the size of the puzzle
and the location of all the black cells, which are
automatically arranged symmetrically.

The [grid](../../crossword/blob/master/grid.py) object constructor
requires an odd positive integer, _n_.  There are two methods
that affect the contents of the grid:

* `add_black_cell(r, c)` - Marks the cell at the specified
row and column as a black cell
* `remove_black_cell(r, c)` - Marks the cell at the specified
row and column as an empty cell

### Numbered cells

For a given configuration of black cells, the grid determines
the starting cell of every across and down word.  Here is
the algorithm:

**Across** - a cell starts an "across" word if:

- It starts in column 1, or
- Immediately to the left is a black cell
    
To exclude one-letter words, there is an
additional requirement that:

- The cell is not in the n<sup>th</sup> column, and
- The cell to its right is not a black cell
    
**Down** - a cell starts an "down" word if:

- It starts in row 1, or
- Immediately above it is a black cell
    
To exclude one-letter words, there is an
additional requirement that:

- The cell is not in the n<sup>th</sup> row, and
- The cell below it is not a black cell

Then, after all cells in the grid
have been examined and the word starting cells
have been identified, they are numbered
from right to left, top to bottom.

### Numbered cell object

The [NumberedCell](../../crossword/blob/master/numbered_cell.py)
object represents the beginning of:
- An across word
- A down word
- Both

It is a simple data structure containing the following:
- `seq`: The number of the across or down word
- `r`: The starting row
- `c`: The starting column
- `across_length`: The length of the across word, which can be zero.
- `down_length`: The length of the down word, which can be zero.