# Dependency Management

PyFront separates **browser-executed Python packages** (`[client].dependencies`) from **server-executed Python packages** (`pyproject.toml` / `[server].dependencies`) using `pyfront.toml` and `pyfront.lock.json`.

## 1. `pyfront.toml` Schema

Validated by `packages/python/pyfront/deps/config.py`:

```toml
[app]
name = "my-application"
title = "My Application"
client_entry = "client/main.py"

[runtime]
python = "3.14"          # Supported values: "3.11", "3.12", "3.13", "3.14"
engine = "pyodide"       # Pinned engine
version = "314.0.8"      # Pinned Pyodide version
snapshot_cache = true    # Enable PF_SNAP_V1 IndexedDB snapshot caching
cdn_fallback = false     # Keep self-hosted offline behavior

[client]
dependencies = ["packaging", "pydantic"]
preload = []             # Optional modules preloaded into snapshot
wheelhouse = ""          # Optional local directory of pre-downloaded wheels

[server]
dependencies = []        # Server-only declaration (separate from browser lock)
```

## 2. Client/Server Isolation Rules

PyFront rejects packages in `[client].dependencies` that cannot run safely inside browser WebAssembly (`SERVER_ONLY_PACKAGES` in `deps/config.py`), including:

`anyio`, `asyncpg`, `boto3`, `botocore`, `celery`, `django`, `fastapi`, `flask`, `psycopg`, `psycopg2`, `psycopg2-binary`, `pymysql`, `python-dotenv`, `redis`, `sqlalchemy`, `starlette`, `uvicorn`.

Additionally, `pyfront check app:app` uses the locked import set from `pyfront.lock.json` (or resolves `[client].dependencies`) to reject undeclared third-party imports in browser Python code. Projects with `[client] dependencies = []` pass boundary checks offline without requiring Pyodide locally.

## 3. Locking, Fetching & Offline Verification

```bash
# 1. Resolve transitive browser-compatible wheels and write pyfront.lock.json
pyfront deps lock

# 2. Download verified .whl files to .pyfront/packages/314.0.8/
pyfront deps fetch

# 3. Verify SHA-256 checksums without network access
pyfront deps check --offline
```

For air-gapped environments, pass `--wheelhouse /path/to/wheels` to `pyfront deps lock` and `pyfront deps fetch --offline --wheelhouse /path/to/wheels`.

## 4. Lazy Runtime Loading (`load_package`)

Large optional packages do not need to slow down initial app boot. Call `await pf.load_package(...)` lazily inside a handler or `on_mount`:

```python
import pyfront as pf


async def run_analysis() -> str:
    await pf.load_package("numpy")
    import numpy as np

    arr = np.array([1.0, 2.0, 3.0])
    return f"Mean={float(arr.mean()):.2f}"
```

## 5. Online Package Compatibility Validation (`314.0.8`)

During live verification against the pinned Pyodide `314.0.8` package index, PyFront tested SHA-256-verified HTTPS downloads, transitive wheel resolution, repeated cache reuse, and offline reloads for `packaging`, `pydantic`, and `numpy`. Native C/Fortran wheels must be compiled specifically for Pyodide `wasm32-emscripten` (arbitrary non-Wasm Linux/Windows binary wheels from PyPI are rejected).
