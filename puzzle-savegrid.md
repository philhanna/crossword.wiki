### Puzzle Save Grid

If the puzzle's grid needs to be changed after the puzzle has already been worked on,
the grid needs to be extracted, saved as a grid, edited by the user, then overlaid
on the puzzle.

The first part of this is extracting the grid and saving it.

1. With a puzzle open, the user clicks the Save puzzle grid menu option in `menu.html`
2. The menu calls the javascript function `do_save_puzzle_grid()`
in `do-save-puzzle_grid.js`
3. `do_save_puzzle_grid()` opens the puzzle save grid modal dialog
4. `puzzle-save-grid-dialog.html` prompts for the name under which to save the grid.
This dialog has two buttons:
    - OK: submits the form with the grid name to `puzzle_save_grid_screen`
in `webapp.py`
    - Cancel: just closes the modal dialog
5. `puzzle_save_grid_screen()` does the following:
    - Gets the chosen grid name from the request arguments
    - Gets the puzzle's JSON representation from the session
    - Creates a new `Grid` object from it
    - Saves the grid under the chosen grid name
    - Redirects back to `puzzle_screen`

