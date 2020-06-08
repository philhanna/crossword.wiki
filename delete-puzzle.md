## Delete puzzle

1. User clicks "Delete puzzle" in menu. `menu.html` calls `do_delete_puzzle()` in `do-delete-puzzle.js`
2. `do_delete_puzzle()` opens the modal dialog `puzzle-delete-dialog.html`
3. `puzzle-delete-dialog.html` asks "Are you sure you want to delete this puzzle?"
and has "OK" and "Cancel" buttons.
    - The "OK" button has a link to `grid_delete_puzzle()` in `webapp.py', which deletes
the puzzle and redirects back to `main_screen()`
    - The "Cancel" button just closes the modal dialog