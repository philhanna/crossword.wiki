## Publish in New York Times format

1. Click menu option "Publish - New York Times format" in `menu.html`
2. Menu option onclick calls `do_publish_nytimes()` in `do_publish.js`
3. `do_publish_nytimes`
    - Creates the URL for `webapp.open_puzzle_screen`
    - Calls `puzzle-chooser-ajax.js.`
    - The AJAX call:
        - Invokes `webapp.puzzles` to get the list of puzzles
        - Builds the HTML list of puzzle links
        - Fills in the `puzzle-list` element in `puzzle-chooser-dialog.html`
        - Turns on the modal dialog `puzzle-chooser-dialog.html`