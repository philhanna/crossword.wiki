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
requires a **grid** object.  The constructor does the following:
1. Initializes the _n x n_ matrix (`self.cells`) as all empty.
2. Marks all the black cells
3. Creates the two sets `self.across_words` and `self.down_words`

### Load and save

Program supports loading from a file and saving to a file.
This includes `to_json as`.  The file is in `JSON` format.
The saved version
needs to include the puzzle and clues. Here is
what needs to be stored in the file:

- The size of the puzzle (n)
- The grid (for a quick visual comparison)
- The black cell coordinates
- The list of cells that start an across and/or a down word
- The list of across words and their clues
- The list of down words and their clues

The `from_json` function operates by creating an empty puzzle
of the correct dimensions and then "replaying" the operations
that created the puzzle to begin with.

The `to_json` and `from_json` functions can be explicitly called
at any time.  This will allow a version control system
like `git` to keep track of changes to a saved file.
There could also be an `autosave` feature that saves the
current version at a configurable frequency.  This "autosave"
file, however, should not be allowed to overlay files the
user has explicitly saved.

### Export and import clues

The `export_clues` method creates a `.csv` file with the following:

Column headings:
    - Sequence (the clue number)
    - Direction ("across" or "down")
    - Word (the text of the word)
    - Clue (the clue for the word)
    
then a list of all the across words, then all the down words.
The first three columns are just to identify the word.
Only the `clue` column is intended to be updated.

The `import_clues` method reads a `.csv` file and updates
the puzzle with the updated clue text.  
