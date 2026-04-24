## How to use the word editor

The word editor opens in the **Word** sidebar tab. While it is open, keyboard input goes to the editor fields rather than directly into the grid.

- **Answer** — edit the answer directly, or use `Suggest` to pick a word
(see [how to fill answers](#how-to-fill-answers), below).
Dots represent blank cells.
- **Clue** — free-text entry for the clue.  See [[how to write clues | userguide-how-to-write-clues]]
- **Suggest / Constrained** — fetch ranked word candidates for the current pattern. Click a word in the list to fill the answer field.  See [[using suggestions | userguide-using-suggestions]]
- **Constraints** — opens a popup showing each crossing position: its letter, the crossing word, and the number of words that still fit. Useful when the suggestion list is unexpectedly short. See
[[looking up constraints | userguide-lookup-constraints]].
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

### Letter frequency

As a guide to letters you might want at each position in a word,
consider the letter frequency.  Overall, in English words, the
commonest letters (in order) are `E T A O I N S H R D L U`, etc.
However, this depends on the position of the letter within the
word.  Consider this: 

![letter frequency](images/commonest_letters.png)

 