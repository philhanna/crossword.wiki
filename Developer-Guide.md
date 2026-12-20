# Crossword Composer Developer Guide

## Architecture at a glance

| Layer | What it is |
|---|---|
| **Frontend** | Plain-JS single-page app: `index.html` plus ES modules under `frontend/static/js/` started by `main.js` (see [docs/dev/frontend.md](https://github.com/philhanna/crossword/blob/main/docs/dev/frontend.md)) |
| **HTTP server** | FastAPI app served by uvicorn; self-documenting at `/docs` |
| **Use cases** | `PuzzleUseCases`, `WordUseCases`, `ExportUseCases`, `ImportUseCases`, `CompareUseCases`, `DefinitionUseCases`, `AutofillUseCases`, `AttachmentUseCases` - pure Python |
| **Ports** | `persistence`, `word_list`, `export`, `import`, `definition`, `summary_provider`, `grid_generator`, `file` - `abc.ABC` interfaces |
| **Adapters** | SQLite persistence, flat-file word list, local files, random and `.xd` grid generators, settings, one export adapter per format, one import adapter per format, two definition providers, a Wikipedia summary adapter |
| **Domain** | `Grid`, `Puzzle`, `Word` and supporting models - no framework dependencies |
| **Persistence** | SQLite only, through `SQLitePersistenceAdapter`; the database file comes from `dbfile` in `config.yaml` |
| **Word list** | Flat ASCII word file, queried for suggestions and autofill; definitions come from an online dictionary, with an optional Wikipedia summary |

The backend follows a **Hexagonal (Ports & Adapters)** design. Domain objects
never touch the database directly; adapters implement the persistence ports.
Everything is wired together in `crossword/wiring/`.

Routes are listed in
[docs/dev/endpoints.md](https://github.com/philhanna/crossword/blob/main/docs/dev/endpoints.md)
and the use-case methods behind them in
[docs/usecases/usecases.md](https://github.com/philhanna/crossword/blob/main/docs/usecases/usecases.md),
with a page for each method giving its goal, preconditions and flows.

## Local setup

```bash
git clone https://github.com/philhanna/crossword
cd crossword
python3 -m venv venv
source venv/bin/activate
pip install -e .
```

`pip install -e .` is always enough - test and development dependencies are
listed in `[project.dependencies]`, so there is no extras group to install.

Copy the bundled sample configuration so a fresh checkout runs without any
external files:

```bash
mkdir -p ~/.config/crossword
cp samples/config.yaml ~/.config/crossword/config.yaml
```

Then start the server:

```bash
python -m crossword.http_server
```

Full details are in [[Installation]], [[Configuration]] and
[[Running-the-Server]].

## Running the tests

```bash
pytest crossword/tests/
```

The suite is pytest throughout. Tests that need a database use an in-memory
SQLite instance created by `init_schema()`, so they never touch your real
`dbfile`.

## Tools

### User tools

| Script | Description |
|---|---|
| `tools/user/clear_work_files.py` | Remove leftover working-copy (`__wc__`) and new-puzzle (`__new__`) rows from the database |
| `tools/user/compare_puzzles.py` | Compare two puzzles, saved versions or import files |
| `tools/user/get_theme_words.py` | Print a puzzle's theme (locked) words and clues |
| `tools/user/search_puzzles.py` | Search every puzzle's words and clues with a regular expression |
| `tools/user/xd_to_solution_pdf.py` | Make a solution PDF from an `.xd` file |
| `tools/user/grid_generator.py` | Generate a random valid grid and print it to stdout |

### Developer tools

| Script | Description |
|---|---|
| `tools/dev/gen_endpoints_doc.py` | Regenerate `docs/dev/endpoints.md`, and this wiki's [[API-Reference]] copy, from live route registrations |
| `tools/dev/import_grid.py` | Bulk-import `.xd` puzzle files as blank grids (reads paths from stdin) |
| `tools/dev/impgrid.py` | Import a puzzle from an old `grids.db` into the main database |
| `tools/dev/migrate_puzzle_state.py` | One-off migration: rebuild the database with lifecycle state as columns on `puzzles` |
| `tools/dev/migrate_puzzle_state_history.py` | One-off migration: replace those columns with a `puzzle_state_history` table |
| `tools/dev/migrate_puzzle_save_comments.py` | One-off migration: add `comment` to `puzzle_state_history` |
| `tools/dev/migrate_puzzle_content_snapshots.py` | One-off migration: add `content` to `puzzle_state_history` |

Each migration reads the existing database read-only and writes a brand-new
file, so the original is never modified in place.

`API-Reference` is generated, not hand-written. Regenerate it with:

```bash
python tools/dev/gen_endpoints_doc.py
```

That writes two files from the same route table:

| File | Written for |
|---|---|
| `docs/dev/endpoints.md` | reading in the repository; handler links are relative to `docs/dev/` |
| `docs/dev/endpoints-wiki.md` | the wiki; handler links are absolute GitHub URLs |

The wiki file needs no editing. Copy it over the page and commit:

```bash
cp ../crossword/docs/dev/endpoints-wiki.md API-Reference.md
```

Beyond the link style, the wiki file adds one note explaining that the rest of
`/static` is served by a `StaticFiles` mount rather than a route, which is why
no such route appears in the table. Hand-edit neither file.

Regenerate after any change that moves a handler within its module, not only
after adding or removing a route. Every link carries a line number, so handlers
that merely shift down the file leave the page pointing at the wrong function.

## See also

- [[API-Reference]] - generated table of every REST endpoint: method, path, and a link to its handler
- [[Frontend-Internals]] - modules, click handling, state ownership, how to add features
- [[Contact-Points]] - how each frontend action maps to API calls
- [[Database-Schema]] - table layout, working-copy pattern, indexes
