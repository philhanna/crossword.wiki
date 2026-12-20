## Command-line tools

These scripts are run from the folder where you cloned the application.

| Command | What it does |
|---|---|
| `python3 tools/user/search_puzzles.py <regex>` | Search the words and clues of every puzzle. `--words` or `--clues` narrows it |
| `python3 tools/user/compare_puzzles.py <first> <second>` | Show what differs between two puzzles |
| `python3 tools/user/compare_puzzles.py --history <name>` | List a puzzle's saved versions |
| `python3 tools/user/get_theme_words.py <name>` | Print a puzzle's theme (locked) words and clues |
| `python3 tools/user/xd_to_solution_pdf.py <file.xd>` | Make a solution PDF from an `.xd` file |
| `python3 tools/user/clear_work_files.py --dry-run` | List leftover working copies; run without `--dry-run` to remove them |
| `python3 tools/user/grid_generator.py` | Print a random valid grid |

### Comparing puzzles

Each argument is either a puzzle name or the path of a `.txt`, `.puz`, `.ipuz`,
`.xd` or `.xml` file. The two must have the same size and black squares. Add
`@N` to a name to pick a saved version: `"My Puzzle@2"` is the second one, and
`"My Puzzle@-1"` is the one before the newest.
