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
