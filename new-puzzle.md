## New puzzle

1. User clicks on "New puzzle..." in `menu.html`
2. `menu.html` calls the javascript `do_new_puzzle()` function
in `do-new-puzzle.js`.
3. `do_new_puzzle()` includes `grid-chooser-ajax`
4. `grid-chooser-ajax.js` sends an AJAX call to `webapp.grids`
5. `webapp.grids` makes a list of all the saved grids and sends it back
as a JSON array
6. `grid-chooser-ajax.js` populates the `grid-list` element
of `grid_chooser_dialog.html` with links to the specified
grids and makes the modal dialog visible
![New puzzle swimlane diagram](images/swimlane-puzzle-new.svg)