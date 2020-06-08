## Open grid

1. User clicks `Open grid...` in `menu.html`
2. Menu invokes `do_open_grid()`
3. `do_open_grid()` includes `grid-chooser-ajax.js`
4. `grid-chooser-ajax.js` sends an AJAX call to `webapp.grids`
5. `webapp.grids` makes a list of all the saved grids and sends it back
as a json array
6. `grid-chooser-ajax.js` populates the `grid-list` element
of `grid_chooser_dialog.html` with links to the specified
grids and makes the modal dialog visible

In `webapp.open_grid_screen`:
1. Retrieves the selected grid name from the query args in grid-chooser-dialog.html
2. Loads the json version of the grid from the file
3. Stores the grid json in the session as 'grid'
4. Stores the grid name in the session as 'gridname'
4. Stores grid json in the session as 'grid.initial'
5. Recreates the grid SVG
6. Enables the appropriate menu options
7. Renders the `grid.html` page