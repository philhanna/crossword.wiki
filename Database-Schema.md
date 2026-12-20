# Database Schema

Puzzles that you create are stored in a SQLite database with four tables:
`puzzles` holds the current version of every puzzle,
`puzzle_state_history` holds one row for every lifecycle change and every save,
and `puzzle_attachments` and `puzzle_attachment_versions` hold
[[attached files | userguide-attaching-files]].

The tables are created on demand by `SQLitePersistenceAdapter`, so an empty
database file is enough to get started.

## puzzles

```sql
CREATE TABLE IF NOT EXISTS puzzles (
    id          INTEGER PRIMARY KEY,
    userid      INTEGER NOT NULL,
    puzzlename  TEXT NOT NULL,
    created     TEXT NOT NULL,
    modified    TEXT NOT NULL,
    last_mode   TEXT NOT NULL DEFAULT 'puzzle'
                    CHECK (last_mode IN ('grid', 'puzzle')),
    jsonstr     TEXT NOT NULL
);

CREATE UNIQUE INDEX IF NOT EXISTS idx_puzzles_userid_puzzlename
    ON puzzles(userid, puzzlename);
```

- `jsonstr` is the whole puzzle - grid, fill and clues - as one JSON blob.
- `last_mode` is the mode the puzzle was last edited in, so reopening it
  returns you to Grid mode or Puzzle mode as appropriate.
- Uniqueness of a puzzle name within a user is enforced by the index, not by
  an inline table constraint.

### Working copies

Working copies live in this same table under reserved names, and are filtered
out of every list the application shows:

- `__wc__<name>__<uuid8>` - the working copy created when you open a puzzle for
  editing. Every edit is written here immediately.
- `__new__<random8>` - the placeholder original for a puzzle that has never
  been saved under a real name.

See [[userguide-understanding-working-copies]] for what this means in practice.

## puzzle_state_history

```sql
CREATE TABLE IF NOT EXISTS puzzle_state_history (
    id              INTEGER PRIMARY KEY,
    puzzle_id       INTEGER NOT NULL REFERENCES puzzles(id) ON DELETE CASCADE,
    state           TEXT NOT NULL CHECK (state IN (
                        'draft','filled','finished',
                        'submitted','published','archived')),
    publisher       TEXT,
    date_submitted  TEXT,
    date_published  TEXT,
    content         TEXT,
    comment         TEXT,
    changed_at      TEXT NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_puzzle_state_history_puzzle
    ON puzzle_state_history(puzzle_id, id DESC);
```

A puzzle's **current state is not stored anywhere**. It is derived at read
time from the most recent row in this table for that puzzle, which is what the
descending index exists to make cheap.

| Column | What it holds |
|---|---|
| `state` | One of the six lifecycle states |
| `publisher` | Who the puzzle was submitted to or published by; required when moving to `submitted` |
| `date_submitted` | Date captured when the state became `submitted` |
| `date_published` | Date captured when the state became `published` |
| `content` | A full copy of the puzzle as it stood at that moment, in the same JSON form as `puzzles.jsonstr` |
| `comment` | The short "What changed?" note required on every Save and Save As |
| `changed_at` | Timestamp of the row |

A row is written on every state change **and on every save**, so the history
is a complete timeline rather than just a record of lifecycle transitions.
Because `content` is captured each time, any earlier save can be restored into
a fresh working copy from the history popup on the dashboard.

`ON DELETE CASCADE` means deleting a puzzle discards its history with it.

## puzzle_attachments and puzzle_attachment_versions

```sql
CREATE TABLE IF NOT EXISTS puzzle_attachments (
    id          INTEGER PRIMARY KEY,
    puzzle_id   INTEGER NOT NULL REFERENCES puzzles(id) ON DELETE CASCADE,
    name        TEXT NOT NULL,
    path        TEXT NOT NULL,
    UNIQUE (puzzle_id, name)
);

CREATE TABLE IF NOT EXISTS puzzle_attachment_versions (
    id              INTEGER PRIMARY KEY,
    attachment_id   INTEGER NOT NULL
                        REFERENCES puzzle_attachments(id) ON DELETE CASCADE,
    content         BLOB NOT NULL,
    sha256          TEXT NOT NULL,
    size            INTEGER NOT NULL,
    stored_at       TEXT NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_attachment_versions
    ON puzzle_attachment_versions(attachment_id, id DESC);
```

- `path` is where the file is checked out to on the server's disk.
- `content` is a zip archive holding the one file. `sha256` and `size` describe
  the file before zipping.

## Database location

The application reads its database location from the `dbfile` key in
`config.yaml` (see [[Configuration]]). It is required and must point to the
SQLite database file:

```yaml
dbfile: /path/to/crossword.db
```
