## How to save a puzzle

**Puzzle > Save** (or the **Save** button in the action bar) - writes the
current working copy to the saved original. If the puzzle has no name yet you
will be prompted for one.

**Puzzle > Save as…** - saves a copy under a new name. If you are working on a
never-saved puzzle, that first saved name becomes the puzzle's real name. If
you are working on an already named puzzle, the current editor stays on the
original puzzle and the new name is saved as an additional copy. The new copy
gets the same [[attached files | userguide-attaching-files]].

**Puzzle > Rename…** - renames the current puzzle. Only available after the
puzzle has been saved at least once. Prompts for a new name and asks for
confirmation if the name already exists.

### Every save asks what changed

Both **Save** and **Save as…** ask you for a short comment before saving.

![save comment prompt](images/SaveComment.png)

The comment is required. It is kept alongside a full copy of the puzzle, so
you can look back through everything you have ever saved and tell the versions
apart. Write it the way you would write a commit message: "first full fill",
"fixed the NE corner", "swapped 34-Down".

With **Save as…**, the name and the comment are asked for together in one
dialog.

See [[save history and restore | userguide-save-history-and-restore]] for what
to do with those saved versions later.

### Saving with nothing to save

If nothing has changed since your last save, **Save** does nothing at all. You
are not asked for a comment and no copy is written. This keeps the history
free of entries that record no change.

### Save before you close the browser

Every edit you make is already written to your working copy immediately, so you
will not lose anything while you keep working. That working copy is not a
backup, though. If the browser tab closes while the puzzle is open, reopening it
gives you the last version you **Saved**, and anything after that save is gone.

**Save** is what promotes the working copy to the named puzzle and adds a
version to the history. See
[[understanding working copies | userguide-understanding-working-copies]].
