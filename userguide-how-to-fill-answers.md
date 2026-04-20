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

