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

### Browsing the API

While the server is running it documents its own REST API, generated from the
routes rather than maintained by hand:

- **http://localhost:5000/docs** - browsable reference
- **http://localhost:5000/openapi.json** - the same thing as an OpenAPI document

Use these when you want request and response shapes. [[API-Reference]] is a
checked-in snapshot of the route table, for reading without a running server.

### Logging

The server honors the `log_level` setting in `config.yaml` (one of
`CRITICAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG`, `NOTSET`). Set it to
`DEBUG` to see per-request logging, or to `WARNING` for a quieter console.
The configured level applies to the application and to uvicorn's own
request log, which inherits it.

### Running as a service (Linux)

The repository includes a sample systemd unit, `crossword.service`, so the
server can start at boot and restart itself if it exits.

It is a template, not a drop-in file. Edit `User`, `WorkingDirectory` and
`ExecStart` to match your own username, checkout location and virtual
environment before installing it:

```bash
sudo cp crossword.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now crossword
```

Check on it, or follow its output:

```bash
systemctl status crossword
journalctl -u crossword -f
```

Running this way there is no console, so whatever `log_level` you configured
goes to the journal instead. After changing a setting that needs a restart,
use `sudo systemctl restart crossword`.
