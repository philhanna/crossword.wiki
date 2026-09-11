## Locking words

Locking an answer protects it. It is how you tell the application "this one is
settled, build the rest of the puzzle around it" — useful for theme entries,
seed words, or any answer you have decided on and do not want to lose while
you work on its crossings.

### Locking and unlocking

Open the word editor for the answer and tick **Lock word** at the top of the
panel.

![lock word](images/LockWord.png)

Untick it to unlock. There is no separate save step; the lock travels with the
answer the same way its clue does.

### What a lock does

While a word is locked:

- Its **Answer** field is greyed out and cannot be typed in. A small padlock
  appears inside the field.
- **Suggest**, **Constraints** and **Definitions** are disabled for it, since
  there is nothing left to decide.
- Its cells are drawn **pale yellow** in the grid, so you can see at a glance
  which answers are fixed.
- **Clear** skips it. See [[clearing a puzzle | userguide-how-to-clear-a-puzzle]].

You can still edit the **clue** of a locked word. The lock protects the
answer, not the clue.

### Locked words block Grid mode

While **any** word in the puzzle is locked, the **Grid Mode** button is
disabled, with a tooltip explaining why. Unlock everything before switching.

The reason is that grid editing moves the black squares around, which
renumbers the entries and can change which slots exist at all. There is no
sensible way to honour a locked answer through that, so the application asks
you to make the decision explicitly by unlocking first.

### Locking and duplicate answers

A locked word is exempt from the no-duplicate-answers rule when it is
unlocked and re-saved, on the grounds that you locked it deliberately. See
[[how to use the word editor | userguide-how-to-use-the-word-editor]].
