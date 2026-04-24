# Crossword Composer Developer Guide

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

## See also

- [[API-Reference]] — every REST endpoint, request/response shapes
- [[Frontend-Internals]] — `AppState`, SVG rendering, view machine, keyboard handling
- [[Contact-Points]] — how each frontend action maps to API calls
- [[Database-Schema]] — table layout, working-copy pattern, indexes
