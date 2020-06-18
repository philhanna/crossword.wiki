## New grid

1. User clicks on `New grid...` in the menu
2. The system prompts for the grid size (an odd positive integer)
3. The system displays the grid editor screen

2. Menu invokes `do_new_grid()` in
[do-new-grid.js](../../crossword/blob/master/templates/do-new-grid.js)
3. `do_new_grid()` opens the modal dialog
[new-grid-dialog.html](../../crossword/blob/master/templates/new-grid-dialog.html)
4. The form in `new-grid-dialog.html` prompts for an odd integer _n_
5. When the user clicks OK, the `validateNewGridForm()` in `do-new-grid`
verifies that
    - _n_ was specified
    - It is an integer
    - It is odd
6. The form action issues a POST to
[webapp.new_grid_screen()](../../crossword/blob/master/webapp.py#L46)
7. `webapp.new_grid_screen()`
    - Constructs an _n_x_n_ grid
    - Assigns a default grid name
    - Stores the grid JSON and grid name in the session
    - Creates the SVG for the grid
    - Enables the appropriate menu options
    - Renders the `grid.html` template
8. [grid.html](../../crossword/blob/master/templates/grid.html) displays the grid and allows the user to start setting up
the black cells.