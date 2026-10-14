# Frontend

> **Out of date in places.** This page describes the frontend before it was
> reorganised into ES modules in October 2026. For the current
> file layout, how clicks reach the code, and who owns which state, see
> [docs/dev/frontend.md](https://github.com/philhanna/crossword/blob/main/docs/dev/frontend.md).

The frontend is a plain-JavaScript single-page application. There is no framework and no build step. The browser loads a single HTML page plus a small set of global-script files that cooperate through shared state on `AppState`.

## Files

- `frontend/index.html` - single HTML shell, top-level layout, permanent dialogs, hidden file inputs, and script tags
- `frontend/static/js/state.js` - constants plus the global `AppState` object
- `frontend/static/js/ui.js` - generic UI helpers, modal helpers, chooser previews, menu state, and top-level view switching
- `frontend/static/js/svg.js` - client-side SVG rendering for grids and puzzles
- `frontend/static/js/word-editor.js` - selection state, click handling, keyboard editing, and the word-editor sidebar
- `frontend/static/js/dashboard.js` - the dashboard landing view: summary cards, the tabbed puzzle table, the change-state dialog, and the save-history popup
- `frontend/static/js/puzzle-editor.js` - editor rendering, clue/stats/fill-order panels, grid operations, puzzle CRUD, import, and export
- `frontend/static/js/settings.js` - settings panel schema, rendering, save flow, and bootstrap
- `frontend/static/css/style.css` - core styles, and the only stylesheet on disk

`index.html` links a second stylesheet, `/static/css/theme.css`, which is not a
file. The server generates it on each request from the configured
`theme_color`: a `:root` block of five custom properties (`--c-primary`,
`--c-primary-dk`, `--c-appbar-bg`, `--c-appbar-text`, `--c-sidebar-bg`) derived
from that one base color, or an empty response when no color is set. See
`get_theme_css` in `crossword/http_server/static_routes.py`.

The scripts are loaded in dependency order at the bottom of `index.html`:

1. `state.js`
2. `ui.js`
3. `svg.js`
4. `word-editor.js`
5. `dashboard.js`
6. `puzzle-editor.js`
7. `settings.js`

Because these are plain script tags rather than ES modules, functions are shared through the global scope. Ordering matters.

## Page layout

`index.html` defines five persistent UI regions:

- App bar - brand, puzzle info strip, Dashboard link, Puzzle/Import/Export menus, Settings gear, Help link
- Action bar (`#action-bar`) - injected by JS while a puzzle is open
- Message line (`#ml`) - notification strip positioned just below the visible top bar
- Workspace (`#workspace`) - left-hand grid pane `#lhs` and right-hand sidebar pane `#rhs`; it gains the `workspace--full` class on the dashboard, which uses the full width
- Permanent dialogs - constraints popup, definitions popup, message box, input box, chooser, change-state dialog, history popup, settings panel

The application swaps the contents of `#lhs` and `#rhs` on view changes. Dialog shells remain mounted all the time and are shown or hidden with `display`.

## Application state

Runtime state lives in the global `AppState` object from `state.js`:

```js
const AppState = {
    view: 'home',
    puzzleName: null,
    puzzleOriginalName: null,
    puzzleWorkingName: null,
    puzzleData: null,
    puzzleSavedHash: null,
    selectedWord: null,
    showingStats: false,
    showingFillOrder: false,
    sidebarTab: 'clues',
    _statsData: null,
    _fillOrderCache: null,
    fillOrderLoading: false,
    gridStructureChanged: false,
    puzzleThemeSpec: null,
    statsSubTab: 'slots',
};
```

The dashboard keeps its own state separately, in `DashboardState` from
`dashboard.js`: the rows last fetched from `GET /api/dashboard`, the active
tab, and the current sort column and direction.

Important fields:

- `puzzleName` is the user-facing saved name, or `null` for a brand-new unsaved puzzle
- `puzzleOriginalName` is the backend source name, including internal `__new__...` names
- `puzzleWorkingName` is the mutable working-copy name, usually `__wc__...`
- `selectedWord` tracks both grid selection and word-editor draft state
- `_fillOrderCache` is a `Map` keyed by the current filled-cell snapshot so fill-order results can be reused safely
- `puzzleThemeSpec` stores optional theme-word lengths entered during new-puzzle creation and is passed to grid generation
- `statsSubTab` selects which half of the Stats panel is showing, `slots` or `words`

Dirty checking uses `_hash(JSON.stringify(...))`, a djb2-style checksum over `AppState.puzzleData.puzzle`.

## View flow

The app has two top-level views:

- `dashboard`
- `editor`

`showView(view)` in `ui.js` drives transitions. It first normalizes `home` to
`dashboard` - `home` survives only as an alias for callers that predate the
dashboard, including the initial value of `AppState.view` - then updates
`AppState.view`, refreshes menu enablement, toggles `workspace--full`, clears
`#lhs` and `#rhs`, and renders either:

- `renderDashboard()` for the landing screen
- `renderPuzzleEditor()` for the active puzzle

There is no `renderHome()`. The old welcome screen was replaced by the
dashboard; the only surviving trace is the `home-welcome` CSS class, reused for
the dashboard's error message and for the unknown-view fallback.

There is no separate top-level grid-editor view. Grid mode and Puzzle mode are sub-modes inside the `editor` view, derived from `AppState.puzzleData.mode`.

## Menus and top bar

`updateMenu()` in `ui.js` enables and disables menu items by toggling `w3-disabled`, `pointerEvents`, `aria-disabled`, and `tabIndex`.

Current rules:

- `Puzzle > New`, `Open`, and the `Import` entries are enabled only on the dashboard
- `Puzzle > Save`, `Save as` are enabled only in `editor`
- `Puzzle > Close` additionally requires the word editor to be closed
- `Puzzle > Rename` requires an open puzzle with a user-facing name
- `Puzzle > Delete` is always enabled
- `Puzzle > Edit title` and `Switch to Grid mode` require Puzzle mode
- `Puzzle > Switch to Puzzle mode` requires Grid mode
- Export entries are always enabled

Note that `updateMenu()` only toggles the menu entries it names explicitly.
The ipuz and Crossword Compiler import entries and the ipuz and Solution PDF
export entries are not in that list, so they stay enabled in every view.

The app bar center strip is rendered by `updateAppBarPuzzleInfo()`. In the editor it shows:

- puzzle name or `(No name)`
- mode badge: `Puzzle Mode` or `Grid Mode`
- save status: `● Unsaved` or `✓ Saved`

## Action bar

`renderActionBar()` builds a mode-specific toolbar when `AppState.view === 'editor'`.

Always present:

- Save
- Close
- Undo
- Redo
- mode toggle buttons

Grid-mode actions:

- Rotate
- Generate
- Stats

Puzzle-mode actions:

- Edit word
- Fill order
- Stats
- Clear and Delete, in a right-aligned group of their own

Behavior details:

- `Generate` is enabled only for odd grid sizes `>= 9`
- `Close` is disabled while the word editor is open
- `Fill order` is temporarily disabled while a fill-order request is in flight
- `Clear` empties every unlocked answer through `POST /api/puzzles/{wn}/clear`, after confirming and reporting how many locked words it will skip
- `Delete` deletes the open puzzle and returns to the dashboard
- The `Grid Mode` toggle is disabled, with an explanatory tooltip, while any word is locked
- Undo/redo availability comes from server flags on `puzzleData`

## Dashboard and editor layout

Dashboard view:

- `#lhs` holds the whole dashboard: four summary cards above a tabbed,
  sortable table of every puzzle
- `#rhs` is emptied, and `#workspace` gets `workspace--full` so the dashboard
  spans the window
- one `GET /api/dashboard` call supplies everything; tab switches and column
  sorts re-render from `DashboardState` without refetching
- clicking a name or title opens that puzzle directly, with no chooser
- the per-row state dropdown opens the change-state dialog, and right-clicking
  a row opens a context menu with **Show history**

Editor view:

- `renderPuzzleEditorLhs()` renders the title, puzzle SVG, and keyboard hints
- `renderPuzzleEditorRhs()` renders the sidebar tabs plus the active panel

The left pane always shows the same SVG container, but click handling changes by mode:

- Puzzle mode attaches `handlePuzzleClick`
- Grid mode attaches `handleGridModeClick`

## SVG rendering

`svg.js` builds both preview and editor SVGs in the browser.

`buildGridSvg(cells, n)`:

- used for chooser previews
- computes clue numbers with `computeGridNumbers`
- draws black and white cells, numbers, and an outer border

`buildPuzzleSvg(puzzleData, editState)`:

- uses `puzzleData.grid.cells` for the black-cell structure
- uses `puzzleData.puzzle.cells` for numbers and letters
- highlights the selected word and active cursor when `editState` is present

Current color behavior for an active word:

- selected word cells: light blue
- active cursor cell: contrasting highlight

`BOXSIZE` is fixed at `32` pixels.

## Selected-word model

The modern frontend no longer uses a separate `editingWord` object. Instead, `selectedWord` carries both selection state and draft edits:

```js
{
    seq,
    direction,
    cells,
    originalText,
    draftText,
    originalClue,
    draftClue,
    originalLocked,
    draftLocked,
    cursorIdx,
    editorMode, // 'puzzle' or 'word'
}
```

That model lets the app keep one source of truth while switching between direct grid entry and the word-editor sidebar.

## Puzzle mode interaction

### Mouse behavior

`handlePuzzleClick()` uses a 280 ms delay to distinguish:

- single-click -> across selection
- double-click -> down selection

If the word editor is already open, a click first applies pending edits through `_weApplyAndClose()` before continuing.

Selection flow:

1. Convert click coordinates into grid row and column
2. Ignore off-grid or black-cell clicks after settling any pending edits
3. Find the word with `findWordAtCell(r, c, direction)`
4. Call `selectWord(...)`
5. Re-render the left and right panes

### Direct keyboard editing

When Puzzle mode is active and the word editor is closed, `_peKeydown` handles editing directly on the grid.

Supported keys:

- `A-Z` and space write into `draftText`
- `Backspace` and `Delete` clear letters
- arrow keys move within the word or switch to the crossing word
- `Tab` and `Shift+Tab` cycle through words
- `Escape` commits pending changes and clears selection

Draft changes stay client-side until the app decides to settle the edit.

### Settling edits

`completeSelectedWordEdit()` is the central commit helper. When there are changes, it sends:

- `PUT /api/puzzles/{workingName}/words/{seq}/{direction}`

with both:

- `text`
- `clue`

This helper is reused before:

- changing selection
- switching modes
- opening stats
- opening fill order
- saving
- undo/redo

## Word editor sidebar

`openWordEditor(seq, direction)` switches `selectedWord.editorMode` to `word`, installs `_weKeydown`, and puts the sidebar on the `word` tab.

`renderWordEditorPanel()` builds:

- lock checkbox `#we-locked`
- answer input `#we-text`
- clue input `#we-clue`
- constrained/unconstrained suggestion controls
- Constraints button
- Definitions button
- Apply and Cancel buttons

Key points:

- **Lock word** sets `draftLocked`, and the flag rides along with `text` and
  `clue` on the shared commit path. While a word is locked its answer input,
  Suggest button, Constraints button and Definitions button are all disabled,
  a padlock is drawn inside the answer field, and the word's cells render pale
  yellow in the grid SVG
- answer input displays blanks as `.` and has no length cap, so a full regular
  expression can be typed in as a search pattern
- clue changes live in `draftClue`
- `Apply` calls `doWordEditOK()`, which saves through the shared commit path
- `Cancel` calls `closeWordEditor()`, which restores `draftText` and `draftClue` from the original values and returns to clue view

Keyboard behavior in `_weKeydown` mirrors the grid editor closely enough to keep editing fluid:

- `Enter` in answer input fetches suggestions
- `Enter` elsewhere applies edits
- `Escape` closes the editor
- arrows, letters, `Backspace`, and `Delete` update the highlighted word and the left-pane SVG

## Suggestions, constraints, and definitions

Suggestions can come from two endpoints:

- constrained: `GET /api/puzzles/{wn}/words/{seq}/{dir}/suggestions?pattern=...`
- unconstrained: `GET /api/words/suggestions?pattern=...&puzzle={wn}&seq={seq}&direction={dir}`

The constrained endpoint may return scored suggestions; the UI renders score bars and paginates results in pages of 5.

`_fetchPatternSuggestions()` appends the puzzle, sequence and direction whenever
a word is selected, so the unconstrained endpoint still scopes results to the
slot's length and still drops candidates that duplicate a complete answer
elsewhere in the grid. Unchecking **Constrained** turns off the crossing-letter
filter and the ranking, nothing else.

Other word-level tools:

- `doWordConstraints()` -> `GET /api/puzzles/{wn}/words/{seq}/{dir}/constraints`
- `doWordDefinitions()` -> `GET /api/words/{word}/definitions`

Definitions are enabled only when the current answer is fully filled with letters.

## Sidebar panels

### Clues

`renderClues()` shows one direction at a time with an Across/Down toggle rather than two side-by-side lists.

Each clue row includes:

- clue number
- clue text or `No clue`
- missing-clue indicator
- `edit` link

The active list scrolls to the first unclued entry when present.

### Grid info

In Grid mode the default sidebar tab is `grid`, rendered by `renderGridModePanel()`. It shows:

- grid size
- word count
- symmetry note
- whether auto-generate is currently available

### Stats

`do_puzzle_stats()` fetches:

- `GET /api/puzzles/{wn}/stats`

`renderStatsPanel()` displays four summary cards - overall validity, grid size,
word count, black-cell count - plus any validation errors, and then one of two
sub-tabs selected by `AppState.statsSubTab` and switched with
`setStatsSubTab()`:

- **Slots** - the word-length table, across and down
- **Words** - the fully filled answers of three letters or more, grouped by
  length; clicking one opens it in the word editor

### Fill order

`do_puzzle_fill_order()` fetches:

- `GET /api/puzzles/{wn}/fill-order`

Results are cached in `_fillOrderCache` by the current filled-cell snapshot so the panel can be reopened without re-fetching when nothing has changed.

`renderFillOrderPanel()` shows:

- slot label
- current pattern
- candidate count
- reason

Clicking a row calls `_openWordFromFillOrder()` and opens that slot in the word editor.

## Grid mode

Grid mode edits structure rather than letters.

Available operations:

- toggle a cell: `PUT /api/puzzles/{wn}/grid/cells/{row}/{col}`
- rotate grid: `POST /api/puzzles/{wn}/grid/rotate`
- generate grid: `POST /api/puzzles/{wn}/grid/generate`

If `puzzleThemeSpec` is set, generate appends `?spec=...` using the comma-joined theme lengths.

`_applyGridModeUpdate(data)`:

- replaces `AppState.puzzleData`
- clears the selected word
- marks `gridStructureChanged = true`
- re-renders the editor
- refreshes stats and fill-order if those panels are visible

Switching back to Puzzle mode can show a notice reminding the user that entries and clues may have been recomputed.

## Undo and redo

Undo and redo are mode-aware:

- Puzzle mode uses `/api/puzzles/{wn}/undo` and `/redo`
- Grid mode uses `/api/puzzles/{wn}/grid/undo` and `/grid/redo`

Before a Puzzle-mode undo/redo, `_puzzleUndoRedo()` settles pending word edits so the server state stays coherent.

After a successful undo/redo the UI:

- replaces `puzzleData`
- clears the current selection
- resets sidebar state to clues
- drops cached stats for the current view
- re-renders the editor

## Puzzle lifecycle

### Open

`do_puzzle_open()` lists saved puzzles with `GET /api/puzzles`, filters out working copies, and opens a preview chooser.

`_openPuzzleInEditor(name)` then:

1. `POST /api/puzzles/{name}/open`
2. `GET /api/puzzles/{workingName}`
3. populates `AppState`
4. creates an empty fill-order cache
5. switches to `showView('editor')`

### New

`do_puzzle_new()` prompts for:

- odd puzzle size
- optional palindromic comma-separated theme lengths

It creates an internal name like `__new__abcdefgh`, posts:

- `POST /api/puzzles` with `{name, size}`

then opens the working copy in the editor. Unsaved new puzzles keep `puzzleName === null`.

### Save and Save As

Saving uses copy semantics:

- `POST /api/puzzles/{workingName}/copy`

with `{new_name, comment}`. The `comment` is the "What changed?" note and is
**required**: the backend rejects a missing or blank one with a 400, because
every save writes a full content snapshot into `puzzle_state_history` and the
comment is what tells those snapshots apart.

`Save` writes to the current user-facing name, prompting for the comment alone.
`Save as` prompts for the new name and the comment together in one dialog, and
can confirm overwrite. For a never-saved puzzle, the first successful save also
deletes the original internal `__new__...` record.

`Save` first compares `_hash(puzzleData.puzzle)` against
`AppState.puzzleSavedHash`. When nothing has changed it returns immediately,
with no prompt and no API call at all, so an unchanged puzzle never adds a
history row.

### Rename

`do_puzzle_rename()` renames the saved original through:

- `POST /api/puzzles/{currentName}/rename`

and updates the app bar and menu state.

### Close

Closing deletes the working copy:

- `DELETE /api/puzzles/{workingName}`

If the puzzle was never saved under a real name, closing also deletes the internal `__new__...` original.

### Title editing

`do_puzzle_title()` writes:

- `PUT /api/puzzles/{wn}/title`

then fetches the fresh puzzle state and re-renders the left pane.

## Import and export

### Import

Each flow uses a hidden file input, proposes a puzzle name from the filename,
sends the payload, and then opens the imported puzzle.

Endpoints:

- AcrossLite text: `POST /api/import/acrosslite` with `{name, content}`
- `.puz`: `POST /api/import/puz` with `{name, content_b64}`
- ipuz: `POST /api/import/ipuz` with `{name, content}`
- `xd`: `POST /api/import/xd` with `{name, content}`
- Crossword Compiler XML: `POST /api/import/ccxml` with `{name, content}`

`updateMenu()` enables the AcrossLite text, AcrossLite binary and xd entries
only on the dashboard; the ipuz and Crossword Compiler entries are never
disabled.

Binary `.puz` files are read as an `ArrayBuffer` and base64-encoded before upload.

### Export

`do_export(format)` exports the open named puzzle directly, or shows a chooser if no named puzzle is open.

Current format map:

| Format arg | Endpoint suffix | Downloaded filename |
|---|---|---|
| `puz` | `acrosslite` | `{name}.txt` |
| `puzbin` | `puz` | `{name}.puz` |
| `ipuz` | `ipuz` | `{name}.ipuz` |
| `xd` | `xd` | `{name}.xd` |
| `xml` | `xml` | `{name}.xml` |
| `nyt` | `nytimes` | `nytimes_{name}.pdf` |
| `solver` | `solver-pdf` | `{name}.pdf` |
| `solved` | `solved-pdf` | `{name}-solution.pdf` |

Those filenames are only fallbacks: if the response carries a
`Content-Disposition` header, the name in it wins.

Downloads use raw `fetch()`, convert the response to a `Blob`, create a temporary object URL, and trigger a synthetic `<a download>`.

## Generic UI helpers

`ui.js` provides most cross-cutting helpers:

- `apiFetch(method, path, body)` - thin JSON wrapper around `fetch`
- `showMessageLine()` and `clearMessageLine()` - transient notices and errors
- `messageBox()`, `inputBox()`, `multiInputBox()` - generic dialogs
- `showChooser()` and `showPreviewChooser()` - list and preview pickers
- `confirmOverwriteIfExists()`, `rejectIfNameExists()`, `validateUserFacingName()` - name safety helpers

`showPreviewChooser()` fetches preview SVG data for each candidate with:

- `GET /api/puzzles/{name}/preview`

It supports alphabetical and most-recent sorting plus pagination.

## Settings

The settings UI is its own persistent panel rather than a modal dialog.

`settings.js` defines `SETTINGS_SCHEMA`, then renders:

- tab buttons in `#settings-tabs`
- tab panels in `#settings-panels`

Current sections include:

- server host and port
- database files
- word list path
- log level
- message-line timeout
- theme color
- definition provider (`wiktionary` or `dictionaryapi`)
- author metadata

Settings flow:

1. `do_settings()` -> `GET /api/settings`
2. render controls from schema
3. `do_settings_save()` -> `PUT /api/settings`
4. show a restart notice if the response says `restart_required`

## Bootstrap

On `DOMContentLoaded`, `settings.js` performs the startup sequence:

1. fetch `/api/config`
2. override `MESSAGE_LINE_TIMEOUT_MS` when configured
3. position the message line
4. install scroll and resize listeners that keep the message line tucked beneath the visible top bar
5. render `showView('home')`, which resolves to the dashboard

## Typical edit flow

A representative interaction is "select a word, type letters directly on the grid, then move to another slot":

1. User clicks a cell
2. `handlePuzzleClick()` resolves the target word and calls `selectWord()`
3. `_peKeydown` updates `selectedWord.draftText` locally
4. The SVG is re-rendered with the draft letters and cursor highlight
5. User tabs or clicks to another word
6. `completeSelectedWordEdit()` sends the pending `{text, clue}` update if anything changed
7. `AppState.puzzleData` is replaced with the server response
8. The next word becomes selected and the sidebar/grid refresh

That "draft locally, settle centrally" pattern is the key frontend design choice in the current codebase.
