## Save grid as ...

1. User clicks on "Save grid as..." in [menu.html](../../crossword/blob/master/templates/menu.html#L31)
2. The menu invokes `/grid-save-as` which is routed to [webapp.grid_save-as()](../../crossword/blob/master/webapp.py#L121)
3. `webapp.grid_save_as()` changes the grid name in the session and calls
[webapp.grid_common_save()](../../crossword/blob/master/webapp.py#L357),
which does the following:
    - Creates the Grid object from the JSON representation stored in the session as 'grid'.
    - Runs the [[grid structure validations]]
    - Saves the grid json in the grids root directory as _&lt;gridname&gt;.json_
    - Recreates the grid SVG
    - Enables the appropriate menu options
    - Renders template [grid.html](../../crossword/blob/master/templates/grid.html)
to allow user to add or remove black cells.