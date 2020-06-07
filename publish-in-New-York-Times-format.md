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

### Post-processing

The puzzle file(s) need to be post-processed in Microsoft Word:
1. Copy puzzle `.html` and `.svg` files to Dropbox
2. On PC, open with Microsoft Word
3. Move the image to be centered on the first page:
    - Insert a page break before the "Across" heading
    - Select the image
    - Click the "layout options" icon to the right of the image
    - Select In Front of Text (under With Text Wrapping), and then select Fix position on page
    - Now drag the image to the middle of the page, centered left/right and top/bottom
4. From the Word menu, select "Save as PDF"



see [Wrap text and move pictures in Word](https://support.office.com/en-us/article/wrap-text-and-move-pictures-in-word-becff26a-d1b9-4b9d-80f8-7e214557ca9f) for details.