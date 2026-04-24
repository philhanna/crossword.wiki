# Frontend

The frontend is a plain-JavaScript single-page application (SPA). There is no framework — no React, Vue, or Angular.

## Files

- `frontend/index.html` — single HTML page; all markup is here
- `frontend/static/js/app.js` — all application logic (~2325 lines)
- `frontend/static/css/style.css` — base styles
- `frontend/static/css/theme.css` — design-token overrides (colors, fonts)
- `frontend/static/images/mozart-crossword.png` — header logo

The server serves these files directly. `app.js` is loaded at the bottom of `index.html` as a plain `<script>` tag.

## Layout

The page has four stacked regions:

- **App bar** — logo + title (left), puzzle info strip (center), navigation (right: Puzzle / Import / Export menus + Help link)
- **Action bar** (`#action-bar`) — toolbar rendered by JS when a puzzle is open; hidden on the home view
- **Message line** (`#ml`) — fixed-position notification strip; positioned just below whichever bar is lowest
- **Main workspace** (`#workspace`) — two side-by-side panes:
  - `#lhs` — puzzle SVG
  - `#rhs` — tabbed sidebar (clue lists, word editor, stats, fill order)

The app bar center area (`#app-bar-puzzle-info`) shows the puzzle name, a mode badge (Grid Mode / Puzzle Mode), and a save indicator (● Unsaved / ✓ Saved) whenever a puzzle is open.

Everything in `#lhs` and `#rhs` is replaced via `innerHTML` on every view transition.

In the `home` view, `#lhs` shows a brief prompt to use the Puzzle menu and `#rhs` is empty.

## Application State

A single global object `AppState` holds all runtime state:

```js
const AppState = {
    view: 'home',              // 'home' | 'editor'
    puzzleName: null,          // user-facing name (null until first Save)
    puzzleOriginalName: null,  // backend name of the original (may be '__new__…' for unnamed)
    puzzleWorkingName: null,   // working copy name (e.g. '__wc__a1b2c3d4')
    puzzleData: null,          // response from GET /api/puzzles/{workingName}
    puzzleSavedHash: null,     // checksum of puzzle at last open/save
    editingWord: null,         // null | {seq, direction, cells, answer, clue}
    selectedWord: null,        // null | {seq, direction, cells, initialText, currentText}
    showingStats: false,       // true = sidebar shows stats tab
    showingFillOrder: false,   // true = sidebar shows fill-order tab
    sidebarTab: 'clues',       // 'clues'|'word'|'stats'|'fill-order'|'grid'
    _statsData: null,          // cached puzzle stats response
    _fillOrderData: null,      // cached fill-order response
    gridStructureChanged: false, // true after Grid-mode edits until user returns to Puzzle mode
};
```

`puzzleName` is what the user sees and chooses. `puzzleOriginalName` is the backend name of the saved original; for a brand-new unsaved puzzle it is an internal `__new__…` name. When the puzzle is closed without ever being named, the `__new__` original is also deleted.

Dirty-checking uses a djb2 hash (`_hash()`) over `JSON.stringify` of the relevant data.

## Two-State View Machine

`showView(view)` drives the entire UI. It sets `AppState.view`, calls `updateMenu()`, clears both panels, then calls the appropriate render function:

| State | LHS | RHS |
|---|---|---|
| `home` | "Use the Puzzle menu…" prompt | empty |
| `editor` | Puzzle SVG | tabbed sidebar |

The editor is a single unified view for both Grid mode and Puzzle mode (there is no separate grid-editor state).

## Menu Enable/Disable

`updateMenu()` is called on every view transition. Rules:

| Menu item | Enabled when |
|---|---|
| Puzzle > New | `home` |
| Puzzle > Open | `home` |
| Puzzle > Save | `editor` |
| Puzzle > Save As | `editor` |
| Puzzle > Rename | `editor` + puzzle has a user name |
| Puzzle > Close | `editor` |
| Puzzle > Delete | always |
| Puzzle > Edit title | `editor` + Puzzle mode |
| Puzzle > Switch to Grid mode | `editor` + currently in Puzzle mode |
| Puzzle > Switch to Puzzle mode | `editor` + currently in Grid mode |
| Import > AcrossLite text | `home` |
| Import > AcrossLite binary (.puz) | `home` |
| Import > Xword xd | `home` |
| Export > all six formats | always |

Items are toggled with `w3-disabled` CSS class.

## Action Bar

When the editor is open, `renderActionBar()` builds and injects a horizontal toolbar into `#action-bar`. The bar is hidden on the home view. Buttons are grouped with `ab-group` / `ab-divider` elements and use Material Icons.

**Common buttons (both modes):** Save, Undo, Redo, and two mode-toggle buttons (one active, one clickable).

**Grid mode extras:** Rotate (`POST …/grid/rotate`), Generate (`POST …/grid/generate`), Stats. Generate is disabled unless the grid has an odd size ≥ 9.

**Puzzle mode extras:** Edit word, Fill order (`do_puzzle_fill_order()`), Stats.

## Notifications And Dialogs

A permanent message line and five permanent modals are declared in `index.html`.

- **`#ml` — Message line** (`showMessageLine(text, level, timeoutMs)` / `clearMessageLine()`) — fixed-position strip shown below the action bar (or app bar if no action bar). `level` is `notice` (green) or `error` (red). Auto-dismisses after `MESSAGE_LINE_TIMEOUT_MS` (default 3 s, overridable via `/api/config`). Has a manual close button.

Three standard modals shown/hidden via `display:block/none`:

- **`#mb` — Message box** (`messageBox(title, prompt, ok, okCallback, okLabel)`) — shows a message with OK/Cancel. OK can be a URL link or a callback.
- **`#ib` — Input box** (`inputBox(title, label, value, onSubmit)`) — prompts for a text string; submits via form `onsubmit`.
- **`#ch` — Chooser** (`showChooser` / `showPreviewChooser`) — scrollable list of items to pick from. `showPreviewChooser` fetches `GET /api/puzzles/{name}/preview` for each item, renders SVG thumbnails alongside each name.

Two popup modals opened from the word editor:

- **`#constraints-popup`** — opened by `doWordConstraints()`; shows a constraints table for the selected word (fetched from `GET …/words/{seq}/{dir}/constraints`).
- **`#defs-popup`** — opened by `doWordDefinitions()`; shows dictionary definitions for the current answer text (fetched from `GET /api/words/{word}/definitions`). Only enabled when the answer field is fully filled.

## SVG Rendering

Both grid-only and puzzle SVGs are built client-side from API data.

**Grid SVG** (`buildGridSvg(cells, n)`) — used in the preview chooser path:
- `cells` is a flat bool array (`true` = black cell), row-major, 0-indexed
- Calls `computeGridNumbers(cells, n)` to assign sequence numbers (standard crossword numbering rules)
- Draws one `<rect>` per cell, small `<text>` for sequence numbers, bold outer border

**Puzzle SVG** (`buildPuzzleSvg(puzzleData, editState = null)`):
- `puzzleData.grid.cells` — flat bool array for black cells
- `puzzleData.puzzle.cells` — object keyed by flat index, each entry has optional `number` and `letter`
- Optional `editState` — `{cells, cursorIdx, text}` used to highlight the selected/editing word and draw a cursor indicator
  - Word cells are tinted `#c8e6fa` (light blue)
  - Cursor cell gets a bold blue inner border
  - Letters from `editState.text` override `puzzleData` letters for word cells

Both SVGs use `BOXSIZE = 32` pixels per cell.

## Puzzle Editor

Rendered by `renderPuzzleEditor()`, which calls `renderActionBar()` + `renderPuzzleEditorLhs()` + `renderPuzzleEditorRhs()`. The editor supports two sub-modes tracked via `puzzleData.mode`:

- **Puzzle mode** — editing answers and clues; keyboard entry active
- **Grid mode** — editing black cells; keyboard entry inactive

### LHS content

The LHS always shows the puzzle SVG inside `#puzzle-svg-container`, followed by a keyboard-hint strip (`kb-hints`). The hint text changes based on the current mode and whether a word or the word editor is active.

### Grid-mode click handling

- Converts click coordinates to `(row, col)` using `BOXSIZE`
- Calls `PUT /api/puzzles/{wn}/grid/cells/{r}/{c}` to toggle the cell
- Re-renders the shared puzzle SVG in place

### Puzzle-mode click handling

Single-click = select across word; double-click = select down word (280 ms timer via `CLICK_DELAY`). If the word editor is open, any click closes it without selecting a new word.

`puzzleClickAt(event, direction)` → `findWordAtCell(r, c, direction)` → `selectWord(seq, direction, clickR, clickC)`

`selectWord()` stores the selected word in `AppState.selectedWord`, positions the cursor (`_peCursorIdx`) at the clicked cell or first blank, and re-renders both panels.

### RHS — tabbed sidebar

`renderPuzzleEditorRhs()` renders a tab bar followed by the active tab's content. Tabs are driven by `AppState.sidebarTab`.

**Grid mode tabs:**

| Tab | Content |
|---|---|
| `grid` | Blank guidance panel |
| `stats` | Stats panel (when loaded) |

**Puzzle mode tabs:**

| Tab | Content |
|---|---|
| `clues` | Clue lists (default) |
| `word` | Word editor panel (when open) |

Stats and Fill Order are not tab buttons in puzzle mode. The action bar's Stats and Fill Order buttons trigger `do_puzzle_stats()` / `do_puzzle_fill_order()`, which fetch data and set `AppState.sidebarTab` to `stats` / `fill-order`; `renderPuzzleEditorRhs()` renders the appropriate panel in the content area but does not add a clickable tab for it.

Switching tabs is handled by `_switchSidebarTab(tab)`, which fetches data if needed before rendering.

### Clue lists

Two columns (Across / Down), each a clickable `<ul>`. Clicking the clue text calls `selectWord(seq, direction)`. An `edit` link calls `do_puzzle_edit_word(seq, direction)` which opens the word editor. The currently selected word is highlighted.

## Direct Keyboard Entry (Puzzle mode)

When no modal or word editor is open and Puzzle mode is active, `_peKeydown` handles keystrokes globally:

| Key | Action |
|---|---|
| Letter (A–Z) | Write letter at cursor, advance cursor |
| Space | Write blank at cursor, advance cursor |
| Backspace | Clear current cell (if filled) or move cursor back and clear |
| Delete | Clear current cell without moving cursor |
| Arrow (along word direction) | Move cursor within word |
| Arrow (perpendicular) | Switch to crossing word at current cell |
| Tab / Shift+Tab | Cycle to next / previous word |
| Escape | Commit pending text changes (`_peCommitWord`) and deselect word |

Text changes are buffered in `selectedWord.currentText` and committed to the server via `PUT /api/puzzles/{wn}/words/{seq}/{dir}` (with `{text}` only) when the user moves to another word, opens the word editor, saves, or closes.

## Word Editor Panel

Rendered as the `word` sidebar tab. Opened by `openWordEditor(seq, direction)`, which fetches `GET /api/puzzles/{wn}/words/{seq}/{dir}` to load current text/clue. While open, `_peKeydown` is suspended and `_weKeydown` is active instead.

The panel contains:

- **Answer input** (`#we-text`) — monospace, uppercase, dots represent blanks; Enter triggers Suggest
- **Clue input** (`#we-clue`) — free text; blur writes to `AppState.editingWord.clue`
- **Suggest button** + **Constrained checkbox** — triggers `doWordSuggestFetch()`
  - If "Constrained" is checked: `GET /api/puzzles/{wn}/words/{seq}/{dir}/suggestions?pattern=…` — returns `{word, score}[]` ranked by crossword-fitness
  - If unchecked: `GET /api/words/suggestions?pattern=…` — returns plain string[]
  - Results shown in a paginated `<ul>` (20 items per page); clicking a word fills `#we-text`
  - Score bars visualize relative fitness when constrained suggestions are shown
- **Constraints button** — `doWordConstraints()`: opens `#constraints-popup` with the constraints table for this word
- **Definitions button** — `doWordDefinitions()`: opens `#defs-popup` with dictionary definitions; only enabled when the answer is fully filled with letters
- **Apply button** — `doWordEditOK()`: pads/trims text to exact word length, calls `PUT /api/puzzles/{wn}/words/{seq}/{dir}` with `{text, clue}`, updates `puzzleData`, syncs `selectedWord.currentText`
- **Cancel button / × button / Escape** — `closeWordEditor()`: discards pending word-input changes, restores `_peKeydown`

## Fill Order Panel

`do_puzzle_fill_order()` fetches `GET /api/puzzles/{wn}/fill-order` and switches to the `fill-order` tab. The panel shows a table of word slots ranked by how constrained they are, with columns: Slot, Pattern, Candidates, Reason. Clicking a row calls `_openWordFromFillOrder()` which selects that word and switches to the `word` tab.

## Generate Grid

Grid mode only. `do_puzzle_generate_grid()` calls `POST /api/puzzles/{wn}/grid/generate`. The Generate button is only enabled when the grid has an odd size ≥ 9 (`size >= 9 && size % 2 === 1`). The server may respond with a `notice` (no-op message) instead of updated grid data.

## Export

`do_export(format)` — format is one of five strings. If a named puzzle is open in the editor it is exported directly; otherwise a preview chooser lets the user pick one.

`_downloadExport(name, format)` builds the endpoint URL from `endpointMap`, fetches it using raw `fetch()` (not `apiFetch`), checks `resp.ok`, then creates a temporary `<a>` with a `download` attribute to trigger a browser download.

| Format arg | Endpoint | Filename | Label |
|---|---|---|---|
| `puz` | `acrosslite` | `acrosslite-{name}.txt` | Across Lite text |
| `puzbin` | `puz` | `{name}.puz` | AcrossLite binary |
| `xd` | `xd` | `{name}.xd` | xword xd |
| `xml` | `xml` | `{name}.xml` | Crossword Compiler XML |
| `nyt` | `nytimes` | `nytimes-{name}.pdf` | New York Times PDF |
| `solver` | `solver-pdf` | `{name}-solver.pdf` | Solver PDF |

## Import

Three import functions share the same pattern: open a hidden `<input type="file">`, strip the file extension to pre-populate the puzzle name, prompt the user to confirm it, POST to the import endpoint, then open the imported puzzle in the editor.

| Function | File type | `accept` | Endpoint | Request body |
|---|---|---|---|---|
| `do_puzzle_import()` | AcrossLite text | `.txt` | `POST /api/import/acrosslite` | `{name, content}` (UTF-8 text) |
| `do_puzzle_import_puz()` | AcrossLite binary | `.puz` | `POST /api/import/puz` | `{name, content_b64}` (base64 via `btoa`) |
| `do_puzzle_import_xd()` | Xword xd | `.xd` | `POST /api/import/xd` | `{name, content}` (UTF-8 text) |

The `.puz` importer reads the file as an `ArrayBuffer` and base64-encodes it with `btoa(String.fromCharCode(...new Uint8Array(buf)))` before sending, because `.puz` is a binary format.

## HTTP Communication

All API calls go through `apiFetch(method, path, body)` — a thin wrapper around `fetch()` that:
- Sets `Content-Type: application/json`
- Parses JSON response

Errors are detected by checking `data.error` in the response body. HTTP status codes are not checked (the exception is `_downloadExport`, which checks `resp.ok` directly).

## Bootstrap

```js
document.addEventListener('DOMContentLoaded', async () => {
    try {
        const cfg = await (await fetch('/api/config')).json();
        if (cfg.message_line_timeout_ms != null)
            MESSAGE_LINE_TIMEOUT_MS = cfg.message_line_timeout_ms;
    } catch (e) { /* use default */ }

    positionMessageLine();
    window.addEventListener('scroll', positionMessageLine, { passive: true });
    window.addEventListener('resize', positionMessageLine);
    showView('home');
});
```

`positionMessageLine()` pins `#ml` just below the action bar (or app bar if the action bar is hidden) using `getBoundingClientRect`, and is re-called on scroll and resize.

## Example: End-to-End Interaction Flow

Tracing **clicking a clue in the clue list** — one of the most complete flows in the app.

### 1. User clicks a clue

`renderClues()` renders each item as:

```js
`<a onclick="selectWord(${w.seq}, '${direction}');return false;">`
```

### 2. `selectWord(seq, direction)`

Sets `AppState.selectedWord`, advances `_peCursorIdx` to the first blank cell, re-renders LHS (puzzle SVG with highlight) and RHS (clue lists with the selected item highlighted).

No network call is made on selection; the puzzle data already contains the word's cells.

### 3. User presses an arrow key or types a letter

`_peKeydown` handles the keystroke. Letters accumulate in `selectedWord.currentText` (client-side only).

### 4. User moves to a different word (Tab / click elsewhere)

`_peCommitWord()` is called: if `currentText !== initialText`, sends `PUT /api/puzzles/{wn}/words/{seq}/{dir}` with `{text}`, updates `AppState.puzzleData`, re-renders the SVG to show the new letters.

### Summary

```
click clue
  → selectWord(seq, dir)
    → AppState.selectedWord = { seq, dir, cells, initialText, currentText }
    → renderPuzzleEditorLhs()  [SVG re-drawn with highlight]
    → renderPuzzleEditorRhs()  [clue list re-rendered with selection]

type letters
  → _peKeydown → sw.currentText updated locally → renderPuzzleEditorLhs()

Tab / click new word
  → _peCommitWord()
    → apiFetch PUT /api/puzzles/{wn}/words/{seq}/{dir}  { text }
    ← updated puzzleData
  → selectWord(new seq, new dir)
```
