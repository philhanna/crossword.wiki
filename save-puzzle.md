## Save puzzle

1. User clicks on "Save puzzle" in [menu.html](../../crossword/blob/master/templates/menu.html#L69)
2. The menu invokes `/puzzle-save` which is routed to [webapp.puzzle_save()](../../crossword/blob/master/webapp.py#L180)
3. `webapp.puzzle_save()` gets the puzzle name from the session and calls
[webapp.puzzle_common_save()](../../crossword/blob/master/webapp.py#L394),
which does the following:
    - Creates the Puzzle object from the JSON representation stored in the session as 'puzzle'.
    - Saves the puzzle json in the puzzles root directory as _&lt;puzzlename&gt;.json_
    - Stores this version of the puzzle json in the session under "puzzle.initial" so that the system can determine later whether the puzzle has been changed.
    - Recreates the puzzle SVG
    - Enables the appropriate menu options
    - Renders template [puzzle.html](../../crossword/blob/master/templates/puzzle.html)
to allow user to edit the puzzle.