# Frontend-Server Contact Points

All JSON API interactions go through `apiFetch(method, path, body?)` in `frontend/static/js/ui.js`.
It JSON-encodes request bodies, calls `fetch()`, and parses the JSON response body.
Export downloads use raw `fetch()` because they return blobs rather than JSON.
There is no authentication layer; the app is effectively single-user.

---

## Bootstrap

On `DOMContentLoaded`, the frontend:

1. calls `GET /api/config` with raw `fetch()` to read UI config such as `message_line_timeout_ms`
2. positions the message line
3. renders `showView('home')`

---

## Puzzles - lifecycle

### Opening a puzzle

**Puzzle > Open** -> `do_puzzle_open()`:

1. `GET /api/puzzles` lists puzzle names
2. names starting with `__wc__` are filtered out
3. `showPreviewChooser()` requests `GET /api/puzzles/{name}/preview` for each candidate
4. user picks a name -> `_openPuzzleInEditor(name)`
5. `POST /api/puzzles/{name}/open` returns `{working_name}`
6. `GET /api/puzzles/{working_name}` loads full puzzle data into `AppState.puzzleData`

### Creating a new puzzle

**Puzzle > New** -> `do_puzzle_new()`:

1. prompts for odd puzzle size
2. optionally prompts for a palindromic comma-separated theme spec such as `7,5,5,7`
3. generates an internal name `__new__<random8>`
4. `POST /api/puzzles` body `{name: "__new__...", size}`
5. opens the new puzzle through `_openPuzzleInEditor("__new__...")`
6. leaves `AppState.puzzleName` as `null`
7. stores the optional theme lengths in `AppState.puzzleThemeSpec`

### Saving

**Puzzle > Save** -> `do_puzzle_save()`:

- settles any in-flight word edit first
- `POST /api/puzzles/{wn}/copy` body `{new_name: name}`
- if `AppState.puzzleName` is still `null`, delegates to Save As

**Puzzle > Save As** -> `do_puzzle_save_as()`:

- prompts for name
- rejects the reserved `__wc__` prefix
- checks for duplicate saved names
- `POST /api/puzzles/{wn}/copy` body `{new_name}`
- if this is the first save of a `__new__` puzzle, the old internal record is deleted

### Setting the title

**Puzzle > Edit title** -> `do_puzzle_title()`:

1. `PUT /api/puzzles/{wn}/title` body `{title}`
2. `GET /api/puzzles/{wn}` refreshes `AppState.puzzleData`

### Renaming

**Puzzle > Rename** -> `do_puzzle_rename()`:

1. prompts for new name
2. rejects the reserved `__wc__` prefix
3. checks saved-name conflicts
4. `POST /api/puzzles/{name}/rename` body `{new_name}`

### Closing

**Puzzle > Close** -> `do_puzzle_close()`:

- detects unsaved changes with `_hash(puzzleData.puzzle) !== puzzleSavedHash`
- on confirmation, `_doPuzzleCloseConfirmed()` deletes the working copy with `DELETE /api/puzzles/{wn}`
- if the puzzle was never saved, it also deletes the original `__new__...` record

### Deleting

**Puzzle > Delete** -> `do_puzzle_delete()`:

1. `GET /api/puzzles`
2. filters internal names
3. opens `showPreviewChooser()`
4. confirms
5. `DELETE /api/puzzles/{name}`

### Importing

Each import flow uses a hidden file input, proposes a puzzle name from the filename, POSTs the parsed content, then opens the imported puzzle.

| Menu item | Function | File | Endpoint | Body |
|---|---|---|---|---|
| Import > AcrossLite text | `do_puzzle_import()` | `.txt` | `POST /api/import/acrosslite` | `{name, content}` |
| Import > AcrossLite binary | `do_puzzle_import_puz()` | `.puz` | `POST /api/import/puz` | `{name, content_b64}` |
| Import > xword xd… | `do_puzzle_import_xd()` | `.xd` | `POST /api/import/xd` | `{name, content}` |

---

## Puzzle - words

### Selecting and typing

Clicking a white cell in Puzzle mode ultimately calls `selectWord(...)`, which hydrates `AppState.selectedWord` with:

- word identity
- cells
- original answer/clue
- draft answer/clue
- cursor position
- `editorMode`

Keystrokes update `draftText` locally. There is no API call on each keystroke.

When the user navigates away or triggers an action that must settle changes, `completeSelectedWordEdit()` sends:

- `PUT /api/puzzles/{wn}/words/{seq}/{dir}` body `{text, clue}`

and replaces `AppState.puzzleData` with the response.

### Word editor

Clicking an already-selected word, using the toolbar button, or opening from fill order calls `openWordEditor(seq, dir)`.
This does not fetch separate word data anymore; it reuses the current `selectedWord` model and switches `editorMode` to `word`.

**Apply** / Enter key -> `doWordEditOK()`:

- delegates to `completeSelectedWordEdit({ editorMode: 'puzzle' })`
- closes the editor on success

### Word suggestions

The pattern comes from the live answer field, with blanks mapped to `.`.

- constrained suggestions: `GET /api/puzzles/{wn}/words/{seq}/{dir}/suggestions?pattern=...`
- unconstrained suggestions: `GET /api/words/suggestions?pattern=...`

Constrained results may include scores and are shown with score bars.

### Constraints popup

`doWordConstraints()`:

- `GET /api/puzzles/{wn}/words/{seq}/{dir}/constraints`

### Definitions popup

`doWordDefinitions()`:

- `GET /api/words/{word}/definitions`

---

## Puzzle - grid mode

**Puzzle > Switch to Grid mode** confirms, then:

- settles pending word edits
- `POST /api/puzzles/{wn}/mode/grid`

While in grid mode:

| User action | Call |
|---|---|
| Click a cell | `PUT /api/puzzles/{wn}/grid/cells/{r}/{c}` |
| Rotate | `POST /api/puzzles/{wn}/grid/rotate` |
| Generate | `POST /api/puzzles/{wn}/grid/generate` |
| Undo | `POST /api/puzzles/{wn}/grid/undo` |
| Redo | `POST /api/puzzles/{wn}/grid/redo` |

If `AppState.puzzleThemeSpec` is set, Generate appends `?spec=` with the comma-joined theme lengths.

After any grid-structure mutation:

- `AppState.gridStructureChanged = true`
- stats refresh if visible
- fill order refreshes or reuses cache based on current filled letters

**Puzzle > Switch to Puzzle mode** -> `do_switch_to_puzzle_mode()`:

- `POST /api/puzzles/{wn}/mode/puzzle`
- may show a notice about recomputed entries and cleared clues

Puzzle-mode undo/redo uses:

- `POST /api/puzzles/{wn}/undo`
- `POST /api/puzzles/{wn}/redo`

---

## Puzzle - stats and fill order

**Stats** -> `do_puzzle_stats()`:

- settles pending edits
- `GET /api/puzzles/{wn}/stats`
- caches the result in `AppState._statsData`

**Fill order** -> `do_puzzle_fill_order()`:

- settles pending edits
- `GET /api/puzzles/{wn}/fill-order`
- caches by current cell-letter snapshot in `AppState._fillOrderCache`
- clicking a row opens the word editor for that slot

---

## Export

**Export > ...** -> `do_export(format)`:

- exports the currently open named puzzle directly, or
- uses `GET /api/puzzles` plus `showPreviewChooser()` to pick one

`_downloadExport(name, format)` uses raw `fetch()` to download a blob.

| Menu item | format arg | API path | Downloaded as |
|---|---|---|---|
| Export > AcrossLite text | `puz` | `GET /api/export/puzzles/{name}/acrosslite` | `{name}.txt` |
| Export > AcrossLite binary | `puzbin` | `GET /api/export/puzzles/{name}/puz` | `{name}.puz` |
| Export > xword xd | `xd` | `GET /api/export/puzzles/{name}/xd` | `{name}.xd` |
| Export > Crossword Compiler | `xml` | `GET /api/export/puzzles/{name}/xml` | `{name}.xml` |
| Export > New York Times | `nyt` | `GET /api/export/puzzles/{name}/nytimes` | `nytimes-{name}.pdf` |
| Export > Solver PDF | `solver` | `GET /api/export/puzzles/{name}/solver-pdf` | `{name}-solver.pdf` |
| Export > Solution PDF | `solved` | `GET /api/export/puzzles/{name}/solved-pdf` | `{name}-solution.pdf` |

