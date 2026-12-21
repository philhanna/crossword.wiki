## Using autofill

**Autofill**, in the action bar in Puzzle mode, fills blank squares with words
from your word list. Click it and choose **Whole puzzle** or **Selected area**.

Autofill only adds letters:

- Complete answers are never changed, and letters already in a partly filled
  answer stay where they are.
- [[Locked | userguide-locking-words]] words are never touched. A locked word
  that still has blanks stops the fill, and you are told so.
- It never repeats an answer, including near-repeats such as plain plurals.
- If your word list has scores, higher-scored words are preferred, and words
  below `min_word_score` are not used (see [[Configuration]]).

### Whole puzzle

Every incomplete word is filled at once. It either succeeds completely or
leaves the puzzle as it was and says why. It gives up after about fifteen seconds.
Each try uses a different random order, so trying again after a failure often
works. If it keeps failing, clear a few words around the spot it names.

### Selected area

1. Choose **Selected area**.
2. Drag across the part of the grid you want filled. The darker shade is your
   rectangle. A lighter shade shows blank squares outside it that will also be
   filled, because every incomplete word with a blank inside the rectangle is
   filled in full.
3. Click **Fill**.
4. Click **Try again** for a different fill of the same area, or **Done** to
   keep it.

**Esc** or **Cancel** leaves without filling.

**Undo** takes a whole fill back out in one step. As with any edit, nothing
reaches the saved puzzle until you **Save**.
