# Crossword Composer

![Crossword Composer](images/mozart-crossword.png)

A web-based application for creating and editing American-style crossword puzzles.
Single-user, self-hosted, runs entirely in a browser against a local Python HTTP server.

---

## What it does

Crossword Composer lets you build a crossword puzzle from scratch in a browser:

1. **Design the grid** - toggle black cells, keep the grid symmetric, rotate 90 degrees, or auto-generate a legal pattern.
2. **Fill the puzzle** - type answers directly into the grid or use the word editor with ranked suggestions filtered by crossing letters.
3. **Autofill** - fill the whole grid, or one area of it, from your word list.
4. **Write the clues** - enter clues in the word editor; they appear in the clue lists in real time.
5. **Export** - download the finished puzzle as an Across Lite `.txt` or `.puz`, ipuz, xword xd, Crossword Compiler XML, NYT submission PDF, solver PDF, or solution PDF.
6. **Keep track** - the dashboard collects every puzzle you own, grouped by how far along it is, from first draft through submission to publication.

All edits are stored in a working copy, so the saved puzzle is never overwritten until you say so. The **Save** command promotes that working copy to your named puzzle, and keeps a full copy of it in the puzzle's history so you can go back to it later.

---

## Documentation map

### For users

- [[User-Guide]] - how to create, edit, and export puzzles
- [[Installation]] - how to install the application
- [[Configuration]] - `config.yaml` reference
- [[Running-the-Server]] - how to start the application server

### For developers

- [[Developer-Guide]] - architecture, local setup, running tests, tools
- [[API-Reference]] - generated table of every REST endpoint: method, path, and a link to its handler
- [[Frontend-Internals]] - modules, click handling, state ownership, how to add features
- [[Contact-Points]] - how each frontend action maps to API calls
- [[Database-Schema]] - table layout, working-copy pattern, indexes
