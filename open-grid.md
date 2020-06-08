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
In webapp.open_puzzle_screen:
Retrieves the selected puzzle name from the query args in puzzle-chooser-dialog.html
Loads the json version of the puzzle from the file
Stores the puzzle json and the puzzle name in the session as 'puzzle'
Also stores puzzle json as 'puzzle.initial'
Redirects to webapp.puzzle_screen
In webapp.puzzle_screen:
Generates the SVG for the puzzle
Renders the puzzle.html template