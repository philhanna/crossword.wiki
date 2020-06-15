## Publish in Across Lite format

This page describes how to publish a completed puzzle in [AcrossLite](https://litsoft.com/)
format, which is accepted by a number of newspapers, notably the **Wall Street Journal**
and the **Los Angeles Times**.  AcrossLite is also a convenient tool for viewing and printing
a puzzle.

1. User clicks menu option "Publish - Across Lite format" in `menu.html`
2. Menu option onclick calls `do_publish_acrosslite()`
3. `do_publish_acrosslite`
    - Creates the URL for `webapp.publish_acrosslite_screen`
    - Calls `puzzle_chooser_ajax()`
    - The AJAX call:
        - Invokes `webapp.puzzles` to get the list of puzzles
        - Builds the HTML list of puzzle links
        - Fills in the `puzzle-list` element in `puzzle-chooser-dialog.html`
        - Turns on the modal dialog `puzzle-chooser-dialog.html`
4. In `webapp.publish_acrosslite_screen`:
    - Retrieves the selected puzzle name from the query args in `puzzle-chooser-dialog.html`
    - Loads the `json` version of the puzzle from the file
    - From the `json`, recreates the puzzle object
    - Gets the directory for the output file(s) (i.e., `/tmp`)
    - Flashes messages with the file names
    - Renders template `main.html`

### Post-processing

This action creates a `acrosslite_<name>.zip` file in the `Downloads` directory.
It contains:

- The `.json` source for the puzzle
- A `.txt` file that must be imported into AcrossLite and then saved as a binary `.puz` file.

See [Across text format](https://www.litsoft.com/across/docs/AcrossTextFormat.pdf) for the layout
of the `.txt` file.