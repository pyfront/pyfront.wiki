# CLI Reference

PyFront installs the `pyfront` CLI entrypoint (`packages/python/pyfront/cli/main.py`).

## Command Summary

| Command | Purpose | Status in `0.1.0a0` |
|---|---|---|
| `pyfront create` | Scaffold a new project from a starter template | Implemented |
| `pyfront dev` | Start the local Uvicorn ASGI dev server | Implemented |
| `pyfront check` | Validate imports, client dependencies, and AST boundaries | Implemented |
| `pyfront runtime` | Fetch, verify SHA-256 checksums, or inspect Pyodide/Three.js caches | Implemented |
| `pyfront deps` | Resolve, lock, fetch, and verify browser Python wheels (`pyfront.toml`) | Implemented |
| `pyfront doctor` | Run full environment, checksum, lockfile, and boundary diagnostics | Implemented |
| `pyfront profile` | Measure cold/warm TTI, import/mount timings, snapshots, and Wasm heap | Implemented |
| `pyfront info` | Print PyFront version, Python executable/version, and OS | Implemented |
| `pyfront build` / `pyfront start` | Production static/ASGI packaging commands | Planned (Phase J — not implemented yet) |

---

## `pyfront create`

Scaffold a new Python-native application directory with `app.py`, `client/main.py`, `pyfront.toml`, `pyproject.toml`, `README.md`, `.gitignore`, and `assets/`.

```bash
pyfront create <name> [--template minimal|multipage|dashboard|ai|advanced] [--force]
```

- `--template` — Starter template (`minimal` default, `multipage`, `dashboard`, `ai`, or `advanced`)
- `--force` — Allow writing into a non-empty target directory

## `pyfront dev`

Run an application in local development mode using Uvicorn.

```bash
pyfront dev <module:attr> [--host 127.0.0.1] [--port 8000] [--reload]
```

- `target` — Python import target (`app:app` or `examples.hello_world_py.app:app`, **not** a `.py` filename)
- `--host` — Bind address (default `127.0.0.1`)
- `--port` — Bind port (default `8000`)
- `--reload` — Enable Uvicorn file auto-reload

## `pyfront check`

Validate an app import target (`app:app`) or standalone client `.py` file:

```bash
pyfront check <target>
```

- Resolves `pyfront.lock.json` or `pyfront.toml` client dependencies (`[client].dependencies`). Dependency-free projects (`dependencies = []`) pass static boundary validation without requiring Pyodide assets locally; projects declaring third-party browser packages without a lockfile require Pyodide assets to resolve.
- Runs `collect_client_bundle()` (or `extract_single_file_client_bundle()`) to detect missing modules, circular imports, and forbidden server-only imports.

## `pyfront runtime`

Manage self-hosted **Pyodide `314.0.8`** and optional **Three.js `0.187.0`** runtime assets.

```bash
pyfront runtime [status|fetch|verify] \
    [--pyodide-dir PATH] \
    [--three] \
    [--three-dir PATH] \
    [--dest PATH] \
    [--project] \
    [--from-archive PATH] \
    [--force]
```

- `action` — `status` (default), `fetch`, or `verify`
- `--three` — Target Three.js `0.187.0` instead of Pyodide `314.0.8`
- `--project` — Install into `./.pyfront/runtime/...` instead of the user cache
- `--dest PATH` — Custom extraction directory
- `--from-archive PATH` — Offline local `.tar.bz2` (Pyodide) or `.tgz` (Three.js) archive
- `--pyodide-dir PATH` / `--three-dir PATH` — Explicit directory overrides (also configurable via `PYFRONT_PYODIDE_DIR` and `PYFRONT_THREE_DIR`)
- `--force` — Re-download and overwrite existing files

## `pyfront deps`

Manage browser-side Python wheels configured in `pyfront.toml` and `pyfront.lock.json`:

```bash
pyfront deps <lock|fetch|check> \
    [--config PATH] \
    [--pyodide-dir PATH] \
    [--wheelhouse PATH] \
    [--dest PATH] \
    [--offline] \
    [--force]
```

- `lock` — Validate `pyfront.toml`, resolve transitive Pyodide/pure-Python dependencies, and write `pyfront.lock.json`
- `fetch` — Download (or copy from `--wheelhouse`) and SHA-256-verify locked `.whl` files into `.pyfront/packages/<version>/` (or `--dest`)
- `check` — Verify all locked wheels exist and match pinned SHA-256 digests (`--offline` disallows network fetches)

## `pyfront doctor`

Inspect Python compatibility, packaged bridge files, Pyodide SHA-256 checksums, `pyfront.toml` / `pyfront.lock.json`, cached wheels, and optional `--target app:app` boundaries:

```bash
pyfront doctor [--config PATH] [--pyodide-dir PATH] [--target app:app] [--json]
```

## `pyfront profile`

Launch a local browser/runtime profiling run to report shell paint time, cold and warm TTI, Pyodide boot/import/mount timings, `snapshotHit` status, DOM patch counts, and WebAssembly heap memory:

```bash
pyfront profile app:app [--cold-only] [--timeout 30.0] [--json]
```

## `pyfront info`

Print the installed PyFront version (`0.1.0a0`), Python interpreter version/executable, and OS platform:

```bash
pyfront info
```
