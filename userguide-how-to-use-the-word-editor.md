## How to use the word editor

The word editor opens in the **Word** sidebar tab. While it is open, keyboard input goes to the editor fields rather than directly into the grid.

- **Lock word** — protects the answer so it cannot be changed by accident, and
marks its cells pale yellow in the grid. See
[[locking words | userguide-locking-words]]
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

## Searching with a pattern

The **Answer** field doubles as the search box for **Suggest**, and it accepts
more than plain letters. Dots stand for cells you have not filled, so `C.T`
finds three-letter words starting with C and ending with T.

It also accepts a full regular expression, and the field is not limited to the
length of the slot, so you have room to type one:

| Pattern | Finds |
|---------|-------|
| `C.T` | Any three-letter word, C first, T last |
| `[AEIOU]..` | Three-letter words beginning with a vowel |
| `C[AR].E` | `CARE`, `CAKE`… anything matching that shape |
| `CAT\|DOG` | Either word |

Whatever you type, results are always restricted to words that actually fit
the slot, so a loose pattern like `C.*T` cannot return a seven-letter word for
a three-letter entry. Patterns are capped at 200 characters.

The pattern is only used for searching. Clicking a suggestion is what puts a
word into the grid.

---

## No repeated answers

A real crossword never uses the same answer twice, so the application will not
let you enter one. Attempting to save an answer that is already used elsewhere
in the puzzle is rejected, and the message tells you where the existing one
is.

Near-duplicates are caught too, in particular plain plurals: if `CAT` is
already in the grid, `CATS` is refused as well. The same rule filters the
suggestion lists, so a word already in the puzzle is never offered to you in
the first place.

The check applies only to complete answers. A half-filled entry is never
compared against anything.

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

**Shift+click** puts a [[circle | userguide-circled-squares]] in a square.

Locked words are skipped by direct typing as well; unlock the word first if
you want to change it.

Changes are sent to the server when you move to a different word, open the word editor, save, or close. The app bar shows **● Unsaved** when there are unsaved changes and **✓ Saved** after a successful save.

### Letter frequency

As a guide to letters you might want at each position in a word,
consider the letter frequency.  Overall, in English words, the
commonest letters (in order) are `E T A O I N S H R D L U`, etc.
However, this depends on the position of the letter within the
word.  Consider this: 

![letter frequency](images/commonest_letters.png)

 