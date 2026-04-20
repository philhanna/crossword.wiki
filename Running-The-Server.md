# Running the Server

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

This starts the HTTP server on the host and port specified in `config.yaml`. Stop it at any time with `Ctrl-C`.
