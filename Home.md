# Crossword Composer

![Crossword Composer](mozart-crossword.png)

A web-based application for creating and editing American-style crossword puzzles.
Single-user, self-hosted, runs entirely in a browser against a local Python HTTP server.

---

## What it does

Crossword Composer lets you build a crossword puzzle from scratch in a browser:

1. **Design the grid** — toggle black cells, keep the grid symmetric, rotate 90°, or auto-generate a legal pattern.
2. **Fill the puzzle** — type answers directly into the grid or use the word editor with ranked suggestions filtered by crossing letters.
3. **Write the clues** — enter clues in the word editor; they appear in the across/down clue lists in real time.
4. **Export** — download the finished puzzle as an Across Lite `.txt`, Crossword Compiler XML, NYT submission PDF, or a solver PDF.

All edits are auto-saved to a working copy so you never lose work mid-session. The **Save** command promotes the working copy to your named puzzle.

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
- [Changelog](https://github.com/philhanna/crossword/blob/main/CHANGELOG.