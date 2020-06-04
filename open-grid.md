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