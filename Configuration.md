# Configuration

The application is configured via `config.yaml`, in a per-user location:

- Linux: `~/.config/crossword/config.yaml`
- macOS: `~/Library/Application Support/crossword/config.yaml`
- Windows: `%APPDATA%\crossword\config.yaml`

A sample configuration file is provided at `samples/config.yaml` — copy it to get started:

Linux:

```bash
mkdir -p ~/.config/crossword
cp samples/config.yaml ~/.config/crossword/config.yaml
```

macOS:

```bash
mkdir -p ~/Library/Application\ Support/crossword
cp samples/config.yaml ~/Library/Application\ Support/crossword/config.yaml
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

# min_word_score: lowest score a scored word in the word list may have and
#                 still be used (default: 0, which uses every word). Words
#                 without a score are always used.
#min_word_score: 60

# log_level: one of CRITICAL, ERROR, WARNING, INFO, DEBUG, NOTSET
log_level: INFO

# How many milliseconds notification messages remain visible (default: 2000)
message_line_timeout_ms: 2000

# Optional base color for the frontend theme; the app derives related colors automatically
#theme_color: "#004953"

# definition_provider: which dictionary the Definitions popup looks words up in.
#                      One of wiktionary (default) or dictionaryapi
definition_provider: wiktionary

# wikipedia_summary: whether the Definitions popup also shows a Wikipedia
#                    summary. One of on (default) or off
wikipedia_summary: "on"

# NYTimes submission: author info printed on the grid page
#author_name: Your Name
#author_address: "123 Main St, City, ST 12345"
#author_email: you@example.com
```

`host`, `port`, and `dbfile` are required — the server will not start without them.

Every other key is optional and falls back to a built-in default. The two that
are easy to get wrong:

- `message_line_timeout_ms` defaults to **2000**, not 3000.
- `definition_provider` chooses the source used by the **Definitions** button in
  the word editor. `wiktionary` is the default; `dictionaryapi` uses the
  Dictionary API instead.
- `wikipedia_summary` adds a short Wikipedia summary and link under those
  definitions. It is `on` by default and works with either provider.

All of these can also be edited from the running application through the
**Settings** gear in the top bar, which reads and writes this same file. A key
you clear in the panel is removed from the file rather than written as a blank,
so it goes back to its built-in default.

The panel tells you when a restart is needed. Every key needs one except
`message_line_timeout_ms`, because each is read once while the server starts:
`host`, `port`, `log_level`, `dbfile`, `xdfile`, `word_file`, `min_word_score`, `theme_color`,
`definition_provider`, `wikipedia_summary` and the three author fields.

The author fields are the ones that surprise people. They look like
presentation data that ought to apply straight away, but they are read into the
export adapters at startup, so exported files carry the old value until you
restart.

`message_line_timeout_ms` is the exception. It is read by the browser when the
page loads, so reload the tab to pick up a new value. The server does not need
restarting.

### Bundled sample data

The repository ships with sample data under `samples/` so a fresh checkout
can run without any external files:

- `samples/crossword.db` — empty SQLite database for your grids and puzzles
- `samples/sample_grids.db` — collection of real-world grid layouts for `xdfile`
- `samples/words.txt` — ASCII word list used by the word-suggestion engine

### Word list format

The word list is a text file with one word per line. Each line is read like this:

1. Everything from the first `#` onward is ignored, so a line can end with a
   comment, and a line that starts with `#` is skipped.
2. The word is the first run of letters, in upper or lower case. A line with no
   letters is skipped.
3. The score is the first number after the word, whole or decimal. Anything may
   separate the two (`OCEAN;85`, `ocean 72.5`, `Ocean<tab>90`). A word with no
   number after it is unscored.

A word that appears more than once keeps its highest score.

`min_word_score` leaves out scored words whose score is below it, and the
suggestion list and Autofill prefer words with higher scores. Unscored words are
never left out, so the setting does nothing for a list without scores (the
server logs a warning). Scores from different lists don't mean the same thing,
so choose the value for the list you use. The bundled `samples/words.txt` has
no scores.
