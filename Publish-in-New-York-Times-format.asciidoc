## Publish in New York Times format

1. User clicks menu option "Publish - New York Times format" in `menu.html`
2. Menu option onclick calls `do_publish_nytimes()` in `do_publish.js`
3. `do_publish_nytimes`
    - Creates the URL for `webapp.publish_nytimes_screen`
    - Calls `puzzle-chooser-ajax.js.`
    - The AJAX call:
        - Invokes `webapp.puzzles` to get the list of puzzles
        - Builds the HTML list of puzzle links
        - Fills in the `puzzle-list` element in `puzzle-chooser-dialog.html`
        - Turns on the modal dialog `puzzle-chooser-dialog.html`
4. In `webapp.publish_nytimes_screen`:
    - Retrieves the selected puzzle name from the query args in `puzzle-chooser-dialog.html`
    - Loads the `json` version of the puzzle from the file
    - From the `json`, recreates the puzzle object
    - Gets the directory for the output file(s) (i.e., `/tmp`)
```Python
app = NYTimesOutput(filename, puzzle)
svg_filename = app.generate_svg()
html_filename = app.generate_html()
```
    - Flashes messages with the file names
    - Renders template `main.html`
