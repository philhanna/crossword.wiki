## Screens and dialogs

### Template hierarchy

#### base.html
The base template is `base.html`, which has
- The application heading
- The menu bar
- The **body** block
- The footer with messages

#### main.html
The main template is `main.html`, which extends `base.html` and has
- A **heading** block
- A **LHS** block for the left side of the screen
- A **RHS** block for the right side of the screen

#### puzzle.html
`puzzle.html` is the main screen for puzzles.  It extends `main.html`,
using its **heading** block for
- The puzzle heading
- The toolbar, which uses a Jinja macro for each of the toolbar items.
- The **LHS** block for the puzzle SVG image
- The **RHS** block for the across and down clue lists.
These two lists are themselves rendered with a Jinja
macro to avoid duplicate code and to ensure consistency
in future changes.

#### puzzle-choose.html