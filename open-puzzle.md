## Open puzzle

1. User clicks menu option "Open Puzzle" in `menu.html`
2. Menu option onclick calls `do_open_puzzle()` in `do_open_puzzle.js`
3. `do_open_puzzle`
    - Creates the URL for `webapp.open_puzzle_screen`
    - Calls `puzzle-chooser-ajax.js.`
    - The AJAX call:
        - Invokes `webapp.puzzles` to get the list of puzzles
        - Builds the HTML list of puzzle links
        - Fills in the `puzzle-list` element in `puzzle-chooser-dialog.html`
        - Turns on the modal dialog `puzzle-chooser-dialog.html`
4. In `webapp.open_puzzle_screen`:
    - Retrieves the selected puzzle name from the query args in `puzzle-chooser-dialog.html`
    - Loads the `json` version of the puzzle from the file
    - Stores the puzzle json in the session as 'puzzle'
    - Stores the puzzle name in the session as 'puzzlename'
    - Stores the puzzle json as 'puzzle.initial'
    - Redirects to `webapp.puzzle_screen`
5. In `webapp.puzzle_screen`:
    - Generates the SVG for the puzzle
    - Renders the `puzzle.html` template