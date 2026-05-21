## Running the server


Full setup instructions: [[Installation]]


Linux/macOS:

```bash
source venv/bin/activate
python -m crossword.http_server
```

Windows Command Prompt:

```bat
venv\Scripts\activate.bat
python -m crossword.http_server
```

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
python -m crossword.http_server
```

On Linux/macOS you can also use the provided helper script:

```bash
./run_server
```

Then open **http://localhost:5000** (or whatever `host`/`port` you configured).
This starts the HTTP server on the host and port specified in `config.yaml`. Stop it at any time with `Ctrl-C`.

### Logging

The server honors the `log_level` setting in `config.yaml` (one of
`CRITICAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG`, `NOTSET`). Set it to
`DEBUG` to see per-request logging, or to `WARNING` for a quieter console.
The configured level applies to both the application and the built-in
HTTP request log.
