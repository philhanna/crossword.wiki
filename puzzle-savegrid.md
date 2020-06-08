### Puzzle Save Grid

If the puzzle's grid needs to be changed after the puzzle has already been worked on,
the grid needs to be extracted, saved as a grid, edited by the user, then overlaid
on the puzzle.

The first part of this is extracting the grid and saving it.

1. With a puzzle open, the user clicks the Save puzzle grid menu option in `menu.html`
1. The menu calls the javascript function `do_save_puzzle_grid()`
in `do-save-puzzle_grid.js`
1. `do_save_puzzle_grid()` opens the puzzle save grid modal dialog
1. `puzzle-save-grid-dialog.html` prompts for the name under which to save the grid.
This dialog has two buttons:
    - OK: submits the form with the grid name to `puzzle_save_grid_screen`
    - Cancel: just closes the modal dialog

