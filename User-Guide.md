# User Guide
_**Crossword Composer**_ lets you build a crossword puzzle from scratch in a browser:

* Design the grid — toggle black cells, keep the grid symmetric, rotate 90°, or auto-generate a legal pattern.
* Fill the puzzle — type answers directly into the grid or use the word editor with ranked suggestions filtered by crossing letters.
* Write the clues — enter clues in the word editor; they appear in the across/down clue lists in real time.
* Export — download the finished puzzle as an Across Lite .txt, Crossword Compiler XML, NYT submission PDF, or a solver PDF.

All edits are auto-saved to a working copy so you never lose work mid-session. The Save command promotes the working copy to your named puzzle.

---


## Contents

- [How to create a new puzzle](#how-to-create-a-new-puzzle)
- [How to design a grid](#how-to-design-a-grid)
- [How to fill answers](#how-to-fill-answers)
- [How to write clues](#how-to-write-clues)
- [How to use the word editor](#how-to-use-the-word-editor)
- [How to save](#how-to-save)
- [How to open an existing puzzle](#how-to-open-an-existing-puzzle)
- [How to close a puzzle](#how-to-close-a-puzzle)
- [How to delete a puzzle](#how-to-delete-a-puzzle)
- [How to set the puzzle title](#how-to-set-the-puzzle-title)
- [How to export a puzzle](#how-to-export-a-puzzle)
- [How to import an Across Lite puzzle](#how-to-import-an-across-lite-puzzle)
- [How to check puzzle validity](#how-to-check-puzzle-validity)
- [Understanding working copies](#understanding-working-copies)

---

## How to create a new puzzle

1. Choose **Puzzle > New puzzle…**
2. A preview chooser shows your saved grids. Click one to select it.
3. Enter a name when prompted, or leave it blank to name it later.

The editor opens in Puzzle mode. If you want to adjust the grid layout first, switch to Grid mode (see below).

> If you have no saved grids yet, create a puzzle with any grid, switch to Grid mode, and design the grid before filling answers.

---

## How to design a grid

Switch to Grid mode using the mode-toggle buttons in the action bar or **Puzzle > Switch to Grid mode**.

**Toggle cells** — click any white cell to make it black; click a black cell to make it white. Sequence numbers update automatically.

**Rotate** — click **Rotate** in the action bar to rotate the entire black-cell pattern 90° clockwise. Useful for exploring symmetric variations.

**Generate** — click **Generate** to fill in a random legal symmetric pattern. Only available for grids with an odd size of 9 or larger.

**Undo / Redo** — step through cell changes with the Undo and Redo buttons. They are disabled when there is nothing to undo or redo.

When you are happy with the grid, switch back to Puzzle mode to start filling answers.

---

## How to fill answers

In Puzzle mode, click a cell to select the across word through it. Double-click to select the down word instead. The selected word is highlighted in light blue.

![puzzle editor](images/PuzzleEditor.png)

With a word selected, type directly:

| Key | Action |
|-----|--------|
| A–Z | Write letter and advance cursor |
| Space | Write blank and advance cursor |
| Backspace | Clear the current cell, or retreat one cell and clear |
| Delete | Clear the current cell without moving |
| ← → ↑ ↓ | Move the cursor within the word, or switch to the crossing word |
| Tab / Shift+Tab | Jump to the next or previous word |
| Escape | Commit pending changes and deselect |

Changes are sent to the server when you move to a different word, open the word editor, save, or close. The app bar shows **● Unsaved** when there are unsaved changes and **✓ Saved** after a successful save.

### Using suggestions

If you are stuck on a word, open the word editor (see below) and click **Suggest**. With **Constrained** checked (the default), results are filtered to words whose letters are compatible with crossing answers and ranked by crossword fitness. Uncheck **Constrained** to search the full dictionary.

### Using fill order

Click **Fill order** in the action bar to see which slots are hardest to fill. Slots are ranked by the number of valid candidates — a slot with very few candidates is the one most likely to box you in later. Click any row to jump directly to the word editor for that slot.

![fill order](images/FillOrder.png)

---

## How to write clues

Click the **edit** link next to any clue in the clue list, or select a word in the grid and click **Edit word** in the action bar. The word editor opens in the **Word** tab.

Type the clue in the **Clue** field. Click **Apply** to save it. The clue list on the right updates immediately.

If the answer is fully filled, click **Definitions** to look up dictionary definitions for the word — useful for verifying a word and getting clue ideas.

---

## How to use the word editor

The word editor opens in the **Word** sidebar tab. While it is open, keyboard input goes to the editor fields rather than directly into the grid.

- **Answer** — edit the answer directly, or use Suggest to pick a word. Dots represent blank cells.
- **Clue** — free-text entry for the clue.
- **Suggest / Constrained** — fetch ranked word candidates for the current pattern. Click a word in the list to fill the answer field.
- **Constraints** — opens a popup showing each crossing position: its letter, the crossing word, and the number of words that still fit. Useful when the suggestion list is unexpectedly short.
- **Definitions** — opens a popup with dictionary definitions for the current answer (only enabled when the answer has no blanks).
- **Apply** — saves the answer and clue and closes the editor.
- **Cancel** (or × or Escape) — discards changes and returns to direct keyboard entry.

---

## How to save

**Puzzle > Save** (or the **Save** button in the action bar) — writes the current state to the saved original. If the puzzle has no name yet you will be prompted for one.

**Puzzle > Save as…** — saves a copy under a new name. The editor switches to the copy; the original is left unchanged.

**Puzzle > Rename…** — renames the current puzzle. Only available after the puzzle has been saved at least once. Prompts for a new name; asks for confirmation if the name already exists.

---

## How to open an existing puzzle

**Puzzle > Open puzzle…** — shows a preview chooser of all your saved puzzles. Click one to open it. If another puzzle is currently open you will be asked to save or discard changes first.

---

## How to close a puzzle

**Puzzle > Close** — if there are unsaved changes you will be asked to confirm before closing. Closing without saving discards all edits since the last save.

---

## How to delete a puzzle

**Puzzle > Delete…** — shows a preview chooser. Select a puzzle and confirm the deletion. If you delete the puzzle currently open in the editor, the editor closes and you return to the home screen.

---

## How to set the puzzle title

**Puzzle > Edit title…** (Puzzle mode only) — sets an internal title embedded in export files. This is separate from the puzzle's filename and is what appears in the published puzzle (for example, in the header of a NYT submission PDF).

---

## How to export a puzzle

The Export menu is always available. If a named puzzle is open it is exported directly. Otherwise a preview chooser lets you pick which puzzle to export.

| Format | Use it for |
|--------|-----------|
| **Across Lite** | Sharing with solvers via `.txt` file; compatible with Across Lite and most crossword apps |
| **Crossword Compiler** | Exchanging with Crossword Compiler software (`.xml`) |
| **New York Times** | Formatted PDF for NYT-style submission |
| **Solver PDF** | Printable blank puzzle PDF for solving on paper |

The file downloads automatically through the browser.

---

## How to import an Across Lite puzzle

**Import > AcrossLite…** (available from the home screen only) — opens a file picker. Select a `.txt` Across Lite file. The puzzle name is pre-filled from the filename; edit it if you want something different, then click OK. The imported puzzle opens in the editor immediately.

---

## How to check puzzle validity

Click **Stats** in the action bar (available in both modes). The Stats tab shows:

- **Valid / Invalid** — whether the puzzle meets standard construction rules, with a list of any errors
- **Grid size**, **word count**, **black cell count**
- **Word-length breakdown** — how many across and down words of each length exist

This is useful both while filling (to catch problems early) and at the end (to confirm the puzzle is ready for export).

---

## Understanding working copies

Every time you open a puzzle the app creates a private working copy. All edits target this copy. The original is only updated when you explicitly **Save**. This means:

- You can close the browser tab mid-session and your edits will still be there when you reopen the puzzle.
- The **● Unsaved** indicator does not mean your work is at risk — it means the working copy has not been promoted to the saved original yet.
- Working copies never appear in any chooser or list.