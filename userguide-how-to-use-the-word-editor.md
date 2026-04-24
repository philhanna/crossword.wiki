## How to use the word editor

The word editor opens in the **Word** sidebar tab. While it is open, keyboard input goes to the editor fields rather than directly into the grid.

- **Answer** — edit the answer directly, or use Suggest to pick a word. Dots represent blank cells.
- **Clue** — free-text entry for the clue.  See [[how to write clues | userguide-how-to-write-clues]]
- **Suggest / Constrained** — fetch ranked word candidates for the current pattern. Click a word in the list to fill the answer field.
- **Constraints** — opens a popup showing each crossing position: its letter, the crossing word, and the number of words that still fit. Useful when the suggestion list is unexpectedly short.
- **Definitions** — opens a popup with dictionary definitions for the current answer (only enabled when the answer has no blanks). See [[looking up definitions | userguide-lookup-defintions]]
- **Apply** — saves the answer and clue and closes the editor.
- **Cancel** (or × or Escape) — discards changes and returns to direct keyboard entry.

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

If you are stuck on a word, open the word editor (see above) and click **Suggest**. With **Constrained** checked (the default), results are filtered to words whose letters are compatible with crossing answers and ranked by crossword fitness (see [suggested words score.md]([suggested-words-score.md]])). Uncheck **Constrained** to search the full dictionary.

### Using fill order

Click **Fill order** in the action bar to see which slots are hardest to fill. Slots are ranked by the number of valid candidates — a slot with very few candidates is the one most likely to box you in later. Click any row to jump directly to the word editor for that slot.

![fill order](images/FillOrder.png)
