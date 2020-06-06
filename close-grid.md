## Close grid

1. The user clicks "Close grid" on the menu.  This invokes the `do_close_grid()` Javascript function in `do-close-grid.js`
2. `do_close_grid()` does the following:
    - Sends an AJAX request to `webapp.grid_changed()`
    - The `grid_changed()` function compares the current grid to the one from the last time it was saved.
    - This boolean value is returned to the Javascript function
    - If the grid has changed:
        - Displays `grid-close-dialog.html` to prompt for whether to close without saving.
        - If the user clicks "OK", redirects to the main screen
        - Otherwise, returns to the grid editing screen
