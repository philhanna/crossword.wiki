## Save grid

1. User clicks on "Save grid" in [menu.html](../../crossword/blob/master/templates/menu.html#L31)
2. The menu invokes `/grid-save` which is routed to [webapp.grid_save()](../../crossword/blob/master/webapp.py#L121)
3. `webapp.grid_save()` gets the grid name from the session and calls
[webapp.grid_common_save()](../../crossword/blob/master/webapp.py#L357)