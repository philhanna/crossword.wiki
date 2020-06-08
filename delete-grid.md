## Delete grid

1. User clicks "Delete grid" in menu. `menu.html` calls `do_delete_grid()` in `do-delete-grid.js`
2. `do_delete_grid()` opens the modal dialog `grid-delete-dialog.html`
3. `grid-delete-dialog.html` asks "Are you sure you want to delete this grid?"
and has "OK" and "Cancel" buttons.
    - The "OK" button has a link to `grid_delete_screen()` in `webapp.py`, which deletes
the grid and redirects back to `main_screen()`
    - The "Cancel" button just closes the modal dialog