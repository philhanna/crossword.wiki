# User Guide
_**Crossword Composer**_ lets you build a crossword puzzle from scratch in a browser:

* Design the grid — toggle black cells, keep the grid symmetric, rotate 90°, or auto-generate a legal pattern.
* Fill the puzzle — type answers directly into the grid or use the word editor with ranked suggestions filtered by crossing letters.
* Write the clues — enter clues in the word editor; they appear in the across/down clue lists in real time.
* Import — bring in an existing puzzle from an Across Lite text file, an AcrossLite binary `.puz` file, or an xword `.xd` file.
* Export — download the finished puzzle as an Across Lite .txt, Crossword Compiler XML, NYT submission PDF, or a solver PDF.

All edits are auto-saved to a working copy so you never lose work mid-session. The Save command promotes the working copy to your named puzzle.

---


## Contents

- [How to create a new puzzle](userguide-how-to-create-a-new-puzzle)
- [How to work on an existing puzzle](userguide-how-to-work-on-an-existing-puzzle)
- [How to design a grid](userguide-how-to-design-a-grid)
- [How to use the word editor](userguide-how-to-use-the-word-editor)
- [How to fill answers](userguide-how-to-fill-answers)
- [How to write clues](userguide-how-to-write-clues)
- [How to save](userguide-how-to-save)
- [How to open an existing puzzle](userguide-how-to-open-an-existing-puzzle)
- [How to close a puzzle](userguide-how-to-close-a-puzzle)
- [How to delete a puzzle](userguide-how-to-delete-a-puzzle)
- [How to set the puzzle title](#how-to-set-the-puzzle-title)
- [How to import a puzzle](#how-to-import-a-puzzle)
- [How to export a puzzle](#how-to-export-a-puzzle)
- [How to check puzzle validity](#how-to-check-puzzle-validity)
- [Understanding working copies](#understanding-working-copies)


## How to set the puzzle title

**Puzzle > Edit title…** (Puzzle mode only) — sets an internal title embedded in export files. This is separate from the puzzle's filename and is what appears in the published puzzle (for example, in the header of a NYT submission PDF).

---

## How to import a puzzle

**Import > …** (available from the home screen only) — opens a file picker. Select the puzzle file. The puzzle name is pre-filled from the filename; edit it if you want something different, then click OK. The imported puzzle opens in the editor immediately.

| Format | File | Use it for |
|--------|------|-----------|
| **AcrossLite text** | `.txt` | Puzzles distributed in the plain-text Across Lite format |
| **AcrossLite binary** | `.puz` | Puzzles in the binary `.puz` format used by many crossword apps |
| **Xword xd** | `.xd` | Puzzles in the open xword xd text format |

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