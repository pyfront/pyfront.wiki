# Getting Started

This guide introduces PyFront's development workflow and authoring model before you install dependencies or scaffold your first app.

> **Current Release:** `0.1.0a0` (Alpha). Install from source (`git clone`) because PyFront is not yet published on PyPI. See [Installation](Installation).

## Prerequisites

- **Python `>= 3.11`** (`3.11` and `3.14` verified on Windows; CI tests `3.11`–`3.14`)
- **[uv](https://docs.astral.sh/uv/)** (recommended for reproducible locked environments via `uv.lock`)
- A modern desktop browser with WebAssembly and IndexedDB support (Chromium/Chrome/Edge/Firefox tested on Windows; see [Testing](Testing) for the exact compatibility matrix)
- **Disk space for self-hosted browser runtime:** Pyodide `314.0.8` archive/extracted cache (required once per machine or project). Node.js and npm are **not required** for normal Python applications.

## Standard Workflow

Every PyFront application follows four steps:

1. **Install PyFront** into your Python environment ([Installation](Installation)).
2. **Fetch self-hosted runtime assets** once locally:
   ```bash
   pyfront runtime fetch
   # Optional if using 3D WebGL2 views (pyfront.graphics3d):
   pyfront runtime fetch --three
   ```
3. **Scaffold or write an application** (`pyfront create my-app`) and validate client/server boundaries:
   ```bash
   pyfront check app:app
   ```
4. **Run the local ASGI dev server:**
   ```bash
   pyfront dev app:app
   ```

## Two Authoring Styles

PyFront supports both single-file prototyping and multi-file modular projects under the same Pyodide Web Worker architecture.

### 1. Single-File (`@app.page("/")`)
Best for tutorials, prototypes, and compact tools. Decorate client UI functions with `@app.page("/")` and server RPCs with `@app.server`. PyFront statically inspects and extracts the client code into a self-contained browser bundle while keeping `@app.server` handlers exclusively on CPython:

```python
import pyfront as pf

app = pf.App(title="Counter")

@app.page("/")
def home() -> pf.VNode:
    count = pf.state(0)
    return pf.Page(
        pf.Column(
            pf.Heading("Single-File PyFront"),
            pf.Text(lambda: f"Count: {count.value}"),
            pf.Button("Increment", on_click=lambda _ev: count.set(count.value + 1)),
        )
    )
```

### 2. Split Client & Server (`client_file=...`)
Recommended for larger applications. The server entrypoint instantiates `pf.App(..., client_file=...)` while browser-only modules live under `client/`:

- **Server (`app.py`):** CPython backend RPCs (`@app.server`), file upload endpoints (`@app.upload`), database/API secrets, and Starlette ASGI configuration.
- **Browser (`client/main.py` + imported local modules):** Recursively discovered by PyFront's AST bundler (`collect_client_bundle`), checked for server-only imports, and executed inside Pyodide.

All five starter templates from `pyfront create` (`minimal`, `multipage`, `dashboard`, `ai`, `advanced`) use the split layout with a `pyfront.toml` manifest.

## Next Steps

- [Installation](Installation) — Set up `uv`, local caches, offline runtimes, and `pyfront doctor`.
- [Quickstart](Quickstart) — Run a full-stack counter + backend RPC example in minutes.
- [CLI Reference](CLI-Reference) — Explore all CLI commands and flags.
