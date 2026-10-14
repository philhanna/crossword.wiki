# Frontend-Server Contact Points

> **Out of date in places.** This page describes the frontend before it was
> reorganised into ES modules in October 2026. For the current
> file layout, how clicks reach the code, and who owns which state, see
> [docs/dev/frontend.md](https://github.com/philhanna/crossword/blob/main/docs/dev/frontend.md).

All JSON API interactions go through `apiFetch(method, path, body?)` in `frontend/static/js/core/api.js`.
It JSON-encodes request bodies, calls `fetch()`, and parses the JSON response body. When the
server answers with an error status it throws an `ApiError` carrying the server's `{"error": ...}` message.
Export downloads use raw `fetch()` because they return blobs rather than JSON.
There is no authentication layer; the app is effectively single-user.

---

## Bootstrap

Before any script runs, the browser fetches the two stylesheets named in the
`<head>` of `index.html`. The second is not a file on disk:

- `GET /static/css/theme.css` returns a `:root` block of custom properties
  derived from the configured `theme_color`, or an empty response when no theme
  color is set

On `DOMContentLoaded`, the frontend:

1. calls `GET /api/config` with raw `fetch()` to read UI config such as `message_line_timeout_ms`
2. positions the message line
3. renders `showView('home')`, which is an alias for the dashboard

---

## Dashboard

The dashboard is the landing view. It loads everything it needs in a single
round-trip and caches the rows in `DashboardState`, so switching tabs and
sorting columns happen client-side with no further calls.

### Loading

`renderDashboard()`:

- `GET /api/dashboard` returns one row per real puzzle (working copies
  excluded), most recently modified first, each carrying `name`, `title`,
  `state`, `publisher`, `date_submitted`, `date_published`, `modified`,
  `size`, `word_count`, `top_lengths` and `fill_pct`

### Opening a puzzle

Clicking a puzzle name or title calls `_dashOpenPuzzle(name)`, which goes
straight to `_openPuzzleInEditor(name)` - the same two calls used by
**Puzzle > Open** (see below). There is no chooser step.

### Changing lifecycle state

Changing a row's state dropdown opens the change-state dialog, and OK calls
`_dashSubmitState()`:

- `PUT /api/puzzles/{name}/state` body `{state}` plus, for `submitted`,
  `{publisher, date_submitted}`, or for `published`, `{publisher?,
  date_published}`

`publisher` is required when moving to `submitted`; the frontend checks this
before sending, matching the backend rule. On success the dashboard reloads.
On failure the dropdown reverts to the stored state.

### Save history and restore

Right-clicking a card row or table row opens a context menu with **Show
history** -> `_dashShowHistory(name)`:

- `GET /api/puzzles/{name}/state/history` returns every row, each with
  `state`, `publisher`, `comment`, `changed_at` and a `has_content` flag

Rows whose `has_content` is true, other than the most recent, offer a
**Restore** button -> `_dashRestorePuzzle()`:

- `POST /api/puzzles/{name}/state/history/{history_id}/restore` returns
  `{working_name}`, which is opened with `_openWorkingCopyInEditor()`

Restoring does not overwrite anything. The current version stays untouched
until the user explicitly saves.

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

Every save writes a comment as well as the puzzle, because the backend records
a full content snapshot in `puzzle_state_history` on each one.

**Puzzle > Save** -> `do_puzzle_save()`:

- if `AppState.puzzleName` is still `null`, delegates to Save As
- compares `_hash(puzzleData.puzzle)` against `AppState.puzzleSavedHash`; if
  nothing changed it returns without prompting and without any API call,
  because `copy_puzzle` rejects an empty comment
- otherwise prompts "What changed?" and then settles any in-flight word edit
- `POST /api/puzzles/{wn}/copy` body `{new_name: name, comment}`

**Puzzle > Save As** -> `do_puzzle_save_as()`:

- prompts once for both the new name and the "What changed?" comment
- rejects the reserved `__wc__` prefix
- settles any in-flight word edit, then checks for duplicate saved names and
  confirms before overwriting
- `POST /api/puzzles/{wn}/copy` body `{new_name, comment}`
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
| Import > ipuz… | `do_puzzle_import_ipuz()` | `.ipuz`, `.json` | `POST /api/import/ipuz` | `{name, content}` |
| Import > xword xd… | `do_puzzle_import_xd()` | `.xd` | `POST /api/import/xd` | `{name, content}` |
| Import > Crossword Compiler | `do_puzzle_import_ccxml()` | `.xml` | `POST /api/import/ccxml` | `{name, content}` |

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

- `PUT /api/puzzles/{wn}/words/{seq}/{dir}` body `{text, clue, locked}`

and replaces `AppState.puzzleData` with the response.

`locked` comes from `selectedWord.draftLocked`, set by the **Lock word**
checkbox in the word editor. A locked word's answer is protected: its input is
disabled, Suggest and Constraints are disabled, **Clear** skips it, and Grid
mode cannot be entered at all until every word is unlocked.

### Word editor

Clicking an already-selected word, using the toolbar button, or opening from fill order calls `openWordEditor(seq, dir)`.
This does not fetch separate word data anymore; it reuses the current `selectedWord` model and switches `editorMode` to `word`.

**Apply** / Enter key -> `doWordEditOK()`:

- delegates to `completeSelectedWordEdit({ editorMode: 'puzzle' })`
- closes the editor on success

### Word suggestions

The pattern comes from the live answer field, with blanks mapped to `.`.

- constrained suggestions: `GET /api/puzzles/{wn}/words/{seq}/{dir}/suggestions?pattern=...`
- unconstrained suggestions: `GET /api/words/suggestions?pattern=...&puzzle={wn}&seq={seq}&direction={dir}`

Constrained results may include scores and are shown with score bars.

The unconstrained call still passes the puzzle, sequence and direction whenever
a word is selected. The server uses that context to scope the search to the
slot's length and to drop candidates that repeat, or nearly repeat, a complete
answer already in the grid. So unchecking **Constrained** drops the
crossing-letter filter and the ranking, not the length limit and not the
duplicate rule.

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

### Clearing the fill

**Clear** in the Puzzle-mode action bar -> `do_puzzle_clear()`:

- counts locked words and warns how many words will actually be cleared
- on confirmation, `POST /api/puzzles/{wn}/clear`
- locked words keep their answers; everything else is emptied

**Delete** in the Puzzle-mode action bar -> `do_puzzle_delete_current()`
deletes the puzzle currently open and returns to the dashboard.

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
| Export > ipuz | `ipuz` | `GET /api/export/puzzles/{name}/ipuz` | `{name}.ipuz` |
| Export > xword xd | `xd` | `GET /api/export/puzzles/{name}/xd` | `{name}.xd` |
| Export > Crossword Compiler | `xml` | `GET /api/export/puzzles/{name}/xml` | `{name}.xml` |
| Export > New York Times | `nyt` | `GET /api/export/puzzles/{name}/nytimes` | `nytimes_{name}.pdf` |
| Export > Solver PDF | `solver` | `GET /api/export/puzzles/{name}/solver-pdf` | `{name}.pdf` |
| Export > Solution PDF | `solved` | `GET /api/export/puzzles/{name}/solved-pdf` | `{name}-solution.pdf` |

The filenames above are fallbacks. `_downloadExport()` prefers the name in the
response's `Content-Disposition` header when the server sends one.

---

## Settings

The **Settings** gear in the app bar opens a persistent panel rather than a
modal dialog. It reads and writes the user's `config.yaml` on the server.

Opening the panel -> `do_settings()`:

- `GET /api/settings` returns every user-editable key as a string, with `''`
  for any key the config file does not set

The keys are `host`, `port`, `dbfile`, `xdfile`, `word_file`, `log_level`,
`message_line_timeout_ms`, `theme_color`, `author_name`, `author_address`,
`author_email` and `definition_provider`.

Saving -> `do_settings_save()`:

- `PUT /api/settings` with a flat object of those same keys, read straight from
  the form controls
- the response is `{restart_required}`

A key submitted with an empty value is removed from the config file rather than
written as a blank. `restart_required` comes back true when any key other than
`message_line_timeout_ms` actually changed, since every other key is read once
while the server starts. The frontend then shows a sticky notice asking the
user to restart.

See [[Configuration]] for what each key means.
