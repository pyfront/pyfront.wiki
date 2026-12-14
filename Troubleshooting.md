# Troubleshooting

Use `pyfront doctor` and `pyfront profile` first when diagnosing setup, runtime, or startup issues.

## 1. "Pyodide 314.0.8 assets not found"

**Cause:** The self-hosted Pyodide cache has not been downloaded or verified yet.

**Fix:**

```bash
pyfront runtime fetch
pyfront runtime verify
```

If caching inside a project or custom directory, pass `--project` or set `PYFRONT_PYODIDE_DIR=/path/to/pyodide/314.0.8`.

## 2. 3D Scene Fails to Load Three.js

**Cause:** Optional Three.js `0.187.0` assets are not fetched alongside core Pyodide by default.

**Fix:**

```bash
pyfront runtime fetch --three
pyfront runtime verify --three
```

Check `pyfront runtime status --three` or set `PYFRONT_THREE_DIR`.

## 3. `pyfront dev app.py` Fails to Import Target

**Cause:** `pyfront dev` takes a Python module import specification (`module:attribute`), not a file path.

**Fix:** Run from the project directory using:

```bash
pyfront dev app:app
```

## 4. `pyfront check` Reports `ExecutionBoundaryError`

**Cause:** Client Python code (`.py` inside `@app.page`, `client_file`, or imported client helpers) imported a forbidden server-only module (`sqlite3`, `psycopg`, `sqlalchemy`, `uvicorn`, `subprocess`, etc.) or an undeclared third-party package.

**Fix:**
- Move database, secret, and OS-level logic into an `@app.server` handler in `app.py` and call `await pf.rpc(...)` from the browser.
- If the import is a browser-compatible third-party package (like `pydantic` or `numpy`), declare it in `pyfront.toml` under `[client].dependencies` and run `pyfront deps lock` + `pyfront deps fetch`.

## 5. Stale Browser Runtime After Updating Client Packages

**Cause:** IndexedDB `PF_SNAP_V1` cached an older initialized runtime state, or browser cache kept stale bridge assets during local hacking.

**Fix:**
- Temporarily disable snapshots via `pf.App(..., snapshot_cache=False)` or `snapshot_cache = false` in `pyfront.toml`.
- Clear site IndexedDB / storage in browser DevTools and hard-reload.
- Run `pyfront profile app:app` to confirm `snapshotHit` behavior and boot timings.

## 6. Seeing Blank Errors Instead of Python Tracebacks

**Cause:** `debug=False` sanitizes runtime errors in production to avoid leaking internal file paths.

**Fix:** Enable development diagnostics during local work:

```python
import pyfront as pf

app = pf.App(title="Debug Session", debug=True)
```

With `debug=True`, unhandled mounts or event errors render `#pf-runtime-banner` with the Python exception type, module location, and traceback. Remember to set `debug=False` before deploying publicly.

## 7. WebSocket `/_pyfront/rpc` Rejected Behind Reverse Proxy

**Cause:** Origin mismatch (`Origin` header stripped or changed by proxy) or missing WebSocket `Upgrade`/`Connection` proxy forwarding.

**Fix:** Configure your reverse proxy to forward `Upgrade` and `Connection` headers plus the original `Origin`, or pass `allowed_origins=["https://your-domain.example"]` to `pf.App(...)`.

## 8. `pyfront` CLI Not Found in Shell

If installed via `uv sync --locked` without activating `.venv`, prefix commands with `uv run`:

```bash
uv run pyfront doctor --target app:app
```
