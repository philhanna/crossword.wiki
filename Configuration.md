# Configuration

The application is configured via `config.yaml` in this location:

- Linux/macOS: `~/.config/crossword/config.yaml`
- Windows: `%APPDATA%\crossword\config.yaml`

A sample configuration file is provided at `samples/config.yaml` — copy it to get started:

Linux/macOS:

```bash
mkdir -p ~/.config/crossword
cp samples/config.yaml ~/.config/crossword/config.yaml
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:APPDATA\crossword" | Out-Null
Copy-Item samples\config.yaml "$env:APPDATA\crossword\config.yaml"
```

Windows Command Prompt:

```bat
mkdir %APPDATA%\crossword
copy samples\config.yaml %APPDATA%\crossword\config.yaml
```

The sample config is prewired to the bundled sample files under `samples/`,
so it works out of the box from the repository root. Edit the copied
`config.yaml` to change paths or settings:

```yaml
# host: IP address the server will bind to (required)
host: 127.0.0.1

# port: TCP port the server will listen on (required)
port: 5000

# dbfile: fully qualified path to the SQLite 3 database (required)
dbfile: samples/crossword.db

# xdfile: fully qualified path to the crossword archive database
#         (used when creating puzzles from real-world grid layouts)
xdfile: samples/sample_grids.db

# word_file: fully qualified path to the ASCII word list file
word_file: samples/words.txt

# log_level: one of CRITICAL, ERROR, WARNING, INFO, DEBUG, NOTSET
log_level: INFO

# How many milliseconds notification messages remain visible (default: 3000)
message_line_timeout_ms: 3000

# Optional base color for the frontend theme; the app derives related colors automatically
#theme_color: "#004953"

# NYTimes submission: author info printed on the grid page
#author_name: Your Name
#author_address: "123 Main St, City, ST 12345"
#author_email: you@example.com
```

`host`, `port`, and `dbfile` are required — the server will not start without them.

### Bundled sample data

The repository ships with sample data under `samples/` so a fresh checkout
can run without any external files:

- `samples/crossword.db` — empty SQLite database for your grids and puzzles
- `samples/sample_grids.db` — collection of real-world grid layouts for `xdfile`
- `samples/words.txt` — ASCII word list used by the word-suggestion engine
