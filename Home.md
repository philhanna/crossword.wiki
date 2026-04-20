# Crossword Composer

A web-based application for creating and editing American-style crossword puzzles.
Single-user, self-hosted, runs entirely in a browser against a local Python HTTP server.

---

## Quick links

| | |
|---|---|
| **User Guide** | [[User-Guide]] |
| **Installation & Setup** | [[Installation]] |
| **Configuration reference** | [[Configuration]] |
| **Export formats** | [[Export-Formats]] |
| **Developer guide** | [[Developer-Guide]] |
| **REST API reference** | [[API-Reference]] |
| **Frontend internals** | [[Frontend-Internals]] |
| **Frontend–server contact points** | [[Contact-Points]] |
| **Database schema** | [[Database-Schema]] |
| **Changelog** | [Changelog](https://github.com/philhanna/crossword/blob/main/CHANGELOG.md) |

---

## What it does

Crossword Composer lets you build a crossword puzzle from scratch in a browser:

1. **Design the grid** — toggle black cells, keep the grid symmetric, rotate 90°, or auto-generate a legal pattern.
2. **Fill the puzzle** — type answers directly into the grid or use the word editor with ranked suggestions filtered by crossing letters.
3. **Write the clues** — enter clues in the word editor; they appear in the across/down clue lists in real time.
4. **Export** — download the finished puzzle as an Across Lite `.txt`, Crossword Compiler XML, NYT submission PDF, or a solver PDF.

All edits are auto-saved to a working copy so you never lose work mid-session. The **Save** command promotes the working copy to your named puzzle.

---

## Architecture at a glance

| Layer | What it is |
|---|---|
| **Frontend** | Plain-JS single-page app (`index.html` + `app.js`); no framework |
| **HTTP server** | Python `BaseHTTPRequestHandler` with a regex router; no Flask |
| **Use cases** | `PuzzleUseCases`, `WordUseCases`, `ExportUseCases` — pure Python |
| **Domain** | `Grid`, `Puzzle`, `Word` — no framework dependencies |
| **Persistence** | PostgreSQL (preferred) or SQLite; swapped via config |
| **Word list** | SQLite dictionary database; queried for suggestions and definitions |

The backend follows a **Hexagonal (Ports & Adapters)** design. Domain objects never touch the database directly; adapters implement the persistence ports.

---

## Running the server

```bash
source venv/bin/activate
python -m crossword.http_server
```

Then open **http://localhost:5000** (or whatever `host`/`port` you configured).

Full setup instructions: [[Installation]]

---

## Documentation map

### For users
- [[User-Guide]] — how to create, edit, and export puzzles
- [[Export-Formats]] — what each export format is for and how to use it
- [[Configuration]] — `config.yaml` reference

### For developers
- [[Developer-Guide]] — architecture, local setup, running tests, tools
- [[API-Reference]] — every REST endpoint, request/response shapes
- [[Frontend-Internals]] — `AppState`, SVG rendering, view machine, keyboard handling
- [[Contact-Points]] — how each frontend action maps to API calls
- [[Database-Schema]] — table layout, working-copy pattern, indexes
