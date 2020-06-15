## Clues

When the puzzle is first set up, it identifies
the starting cells of the *across* and *down* words
beginning and length. Then, associated with this puzzle,
the list of *across* and *down* clues are created.

Internally, the clues are not numbered consecutively
(i.e., not "13 ACROSS"), but rather, just indexed by
the row and column, so that if the puzzle is later changed
by adding or deleting a black cell, existing clues
will not have to be reentered (except for those
affected by the black cell change).

The clues are saved and loaded with the overall puzzle.

### Export and import clues

[`clue_export`](../../crossword/blob/master/clue_export.py)
is a command-line tool that creates a `.csv` file with the following:

Column headings:
- Sequence (the clue number)
- Direction ("across" or "down")
- Word (the text of the word)
- Clue (the clue for the word)
    
then a list of all the across words, then all the down words.
The first three columns are just to identify the word.
Only the `clue` column is intended to be updated.

The corresponding [`clue_import`](../../crossword/blob/master/clue_import.py) tool reads a `.csv` file and updates
the puzzle with the updated clue text.  
