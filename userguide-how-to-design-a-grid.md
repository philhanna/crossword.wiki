## How to design a grid

Switch to Grid mode using the mode-toggle buttons in the action bar or **Puzzle > Switch to Grid mode**.

![grid editor](images/GridEditor.png)

In Grid mode, you are not adding words to a puzzle you are building, but rather setting up the structure of the puzzle grid.
In particular, you are able to:

**Toggle cells** — click any white cell to make it black; click a black cell to make it white. Sequence numbers update automatically.

**Rotate** — click **Rotate** in the action bar to rotate the entire black-cell pattern 90° clockwise. Useful for exploring symmetric variations.

**Generate** — click **Generate** to fill in a random legal symmetric pattern. Only available for grids with an odd size of 9 or larger.

**Undo / Redo** — step through cell changes with the Undo and Redo buttons. They are disabled when there is nothing to undo or redo.

## Grid statistics

The right-hand side of the screen has a Grid tab (shown above) and a Stats tab.  The Stats tab contains much
useful information about the grid:
- Whether it is valid according to the rules:
  - No words shorter than three letters
  - Every cell is part of both an across word and a down word
  - Overall interlock: you can reach any white cell from any other white cell.  No "islands" of white cells surrounded by black ones.
  - No duplicate words (applicable only in Puzzle mode)
- The grid size (n x n)
- The number of words
- The number of black cells
- A table of all the across and down words, organized by length

![stats tab](images/GridStats.png)


When you are happy with the grid, switch back to Puzzle mode to start filling answers.

