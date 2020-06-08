### Replace puzzle grid

If the puzzle's grid needs to be changed after the puzzle has already been worked on, the grid needs to be extracted, saved as a grid, edited by the user, then overlaid on the puzzle.

The first part of that is described in [[Save puzzle grid|puzzle savegrid]].  Here is how the
grid is overlaid on the puzzle.

1. With a puzzle open, the user clicks on "Replace puzzle grid..." in `menu.html`
2. The menu calls the Javascript function `do_replace_puzzle_grid()`
in `do-replace-puzzle-grid.js`
3. This function sends an AJAX request to `grids()` in `webapp.py`, which
returns a list of all saved grids.
4. `grid-chooser-ajax.js` builds a list of the names as links to
`puzzle_replace_grid_screen()` in webapp.py, with the grid name
as a parameter in the link.
5. `puzzle_replace_grid_screen()` does the following:
    - Gets the grid name the user chose
    - Loads the JSON for that grid
    - Gets the current puzzle from the session
    - Calls `puzzle.replace_grid(grid)`.  If this raises an exception:
        - A flash message is sent saying the puzzle grid could not be replaced
        - A flash message is sent with the text of the exception
        - Redirects back to `puzzle_screen`
    - Otherwise:
        - The puzzle's new JSON is stored in the session
        - A flash message is sent saying the puzzle grid was replaced
        - Redirects back to `puzzle_screen`

