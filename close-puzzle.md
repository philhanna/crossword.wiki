## Close puzzle

1. The user clicks "Close puzzle" on the menu.  This invokes the `do_close_puzzle()` Javascript function in `do-close-puzzle.js`
2. `do_close_puzzle()` does the following:
    - Sends an AJAX request to `webapp.puzzle_changed()`
    - The `puzzle_changed()` function compares the current puzzle to the one from the last time it was saved.
    - This boolean value is returned to the Javascript function
    - If the puzzle has changed:
        - Displays `puzzle-close-dialog.html` to prompt for whether to close without saving.
        - If the user clicks "OK", redirects to the main screen
        - Otherwise, returns to the puzzle editing screen
