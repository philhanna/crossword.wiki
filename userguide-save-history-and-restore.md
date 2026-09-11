## Save history and restore

Crossword Composer keeps a complete copy of your puzzle every time you save
it. Nothing you have saved is ever lost, even after you have saved over it
many times since.

### Every save takes a comment

When you choose **Save** or **Save as…**, you are asked *What changed?*

![save comment prompt](images/SaveComment.png)

Type a short note, the way you would write a commit message: "fixed the NE
corner", "first full fill", "cleaned up 34-Down". The comment is required,
because it is what makes the history readable later. A timeline of twenty
saves that all say nothing is no better than no timeline at all.

If nothing has changed since your last save, **Save** does nothing at all and
does not prompt you.

### Looking at the history

On the dashboard, right-click any puzzle, in a summary card or in the table,
and choose **Show history**.

![puzzle history](images/History.png)

The popup lists every entry, newest first, with:

- **Changed** — when it happened
- **State** — the lifecycle state at that moment
- **Details** — the publisher, for submitted and published entries
- **Comment** — the note you typed when you saved

Entries are written both when you save and when you change a puzzle's state,
so the list is the whole story of the puzzle rather than just its lifecycle.

### Restoring an earlier version

Any earlier entry that has a saved copy attached offers a **Restore** button.
Clicking it asks you to confirm, then opens that old version in the editor.

The important part: **restoring does not overwrite anything**. The old version
opens as a new working copy. Your current version stays exactly as it is until
you explicitly choose **Save**. So you can restore something from weeks ago,
look at it, and simply close it again if it was not what you wanted.

Because every save is captured, this is safe in both directions. Whatever you
had last saved before restoring is itself sitting in the history, so you can
always get back to it.

The most recent entry has no **Restore** button, since that is the version you
already have. Entries from before this feature existed have no saved copy, and
so cannot be restored.

### Deleting a puzzle deletes its history

The history belongs to the puzzle. Deleting the puzzle discards it too.
