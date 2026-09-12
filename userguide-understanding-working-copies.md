## Understanding working copies

Every time you open a puzzle the app creates a private working copy. All edits
target this copy. The original is only updated when you explicitly **Save**.

- Each open makes a **new** working copy, taken from the last version you saved.
- Every edit is written to it immediately, so your work survives moving between
  words, panels and modes.
- Working copies never appear in any chooser or list.
- **Close** discards the working copy and everything in it since your last save.

This approach is similar to editing a document with a file editor.  You can make
any number of edits but back out of all of them by closing without saving.

### Closing the browser tab is not the same as saving

If the browser tab closes, or the server stops, while a puzzle is open, that
working copy is left behind in the database. Reopening the puzzle does **not**
pick it up. You get a fresh working copy of the last version you **Saved**, and
the edits you made after that save are no longer reachable from the app.

So read **● Unsaved** as a real warning rather than a formality. Use
**Puzzle > Save** before you walk away from the browser.

Abandoned copies are invisible in the app, but they do accumulate. They can be
cleared out with the `tools/user/clear_work_files.py` script, which also has a
`--dry-run` option to list what it would remove.
