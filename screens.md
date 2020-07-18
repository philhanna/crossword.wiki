## Screens and dialogs

The screens in the application are almost entirely
[Jinja](https://jinja.palletsprojects.com/en/2.11.x/) templates,
with the exception of a few modal dialogs.
Here is the template hierarchy.

### base.html
The base template is `base.html`, which has
- The application heading
- The menu bar
- The **body** block
- The footer with messages

### main.html
The main template is `main.html`, which extends `base.html` and has
- A **heading** block
- A **LHS** block for the left side of the screen
- A **RHS** block for the right side of the screen

### puzzle.html
`puzzle.html` is the main screen for puzzles.  It extends `main.html`,
using its **heading** block for
- The puzzle heading
- The toolbar, which uses a Jinja macro for each of the toolbar items.

It uses the **LHS** block for the puzzle SVG image, and
the **RHS** block for the across and down clue lists.
These two lists are themselves rendered with a Jinja
macro to avoid duplicate code and to ensure consistency
in future changes.

### puzzle-choose.html
`puzzle-choose.html` displays a list of puzzles to select for
preview or open.  It extends `main.html`, using its **LHS** block for
the list.

### word-edit.html
`word-edit.html` is the top-level template for the word editing functions.
It extends `main.html`, using its **RHS** block for the word editor.