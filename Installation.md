# Installation

> **Alpha Distribution Notice**
> PyFront `0.1.0a0` is **not yet available on PyPI**. Do not run `pip install pyfront` expecting a public index release yet; install from a local clone or a built wheel/sdist archive instead.

## 1. Install PyFront from Source

Clone the repository and install locked dependencies into an isolated virtual environment using `uv`:

```bash
git clone https://github.com/pyfront/pyfront.git
cd pyfront
uv sync --locked
```

This creates a project-local `.venv` with the core runtime (`starlette >= 1.10.0, < 2.0` and `uvicorn[standard] >= 0.56.0, < 1.0`) plus development tooling (`pytest`, `httpx`, `playwright`, `ruff`, `pyright`).

### Install into a Separate Virtual Environment (Wheel / Sdist)

To build distributable artifacts and test clean installation in a separate project:

```bash
uv build
# Creates dist/pyfront-0.1.0a0-py3-none-any.whl and dist/pyfront-0.1.0a0.tar.gz

# In your separate application virtual environment:
uv venv
uv pip install /path/to/pyfront/dist/pyfront-0.1.0a0-py3-none-any.whl
```

## 2. Fetch Self-Hosted Browser Runtime Assets

PyFront does **not** rely on third-party CDNs at runtime. Fetch and SHA-256-verify the pinned **Pyodide `314.0.8`** archive once:

```bash
pyfront runtime fetch
pyfront runtime verify
```

If your application uses 3D WebGL2 scenes (`pyfront.graphics3d`), also fetch the optional **Three.js `0.187.0`** package (kept separate so the core wheel stays small):

```bash
pyfront runtime fetch --three
pyfront runtime verify --three
```

### Default Cache Locations & Overrides

| Asset | Windows Default | Linux / macOS Default | Environment Variable Override |
|---|---|---|---|
| **Pyodide `314.0.8`** | `%LOCALAPPDATA%\pyfront\runtime\pyodide\314.0.8` | `~/.cache/pyfront/runtime/pyodide/314.0.8` (or `$XDG_CACHE_HOME`) | `PYFRONT_PYODIDE_DIR` |
| **Three.js `0.187.0`** | `%LOCALAPPDATA%\pyfront\runtime\three\0.187.0` | `~/.cache/pyfront/runtime/three/0.187.0` (or `$XDG_CACHE_HOME`) | `PYFRONT_THREE_DIR` |

To bundle runtime assets inside a specific project folder instead of the shared user cache, pass `--project` (writes into `./.pyfront/runtime/...`) or `--dest <dir>`:

```bash
pyfront runtime fetch --project
pyfront runtime fetch --three --project
```

### Air-Gapped / Offline Installation

If you already downloaded a verified Pyodide `.tar.bz2` archive or Three.js `.tgz` archive elsewhere, extract and verify locally with zero internet access:

```bash
pyfront runtime fetch --from-archive /path/to/pyodide-core-314.0.8.tar.bz2
pyfront runtime fetch --three --from-archive /path/to/three-0.187.0.tgz
```

You can also pass explicit paths directly in Python via `pf.App(pyodide_dir=..., three_dir=...)`.

## 3. Optional Browser Testing Setup (Contributors)

Playwright is installed as a dev dependency for E2E verification, but Chromium binaries are downloaded separately on demand:

```bash
uv run playwright install chromium
```

Node.js (`20+`) and `npm` are only required if you work on the **archived legacy Phase 1 SolidJS bundle** under `packages/frontend/`. Normal PyFront apps do not use Node.js or npm.

## 4. Verify Your Installation

Run environment diagnostics and inspect runtime readiness:

```bash
pyfront info
pyfront runtime status
pyfront doctor
```

Expected `pyfront info` / `doctor` checks confirm Python version (`>=3.11`), packaged bridge files (`main.js`, `worker.js`, `styles.css`, `canvas.js`, `svg.js`, `anim.js`, `graphics3d.js`), and Pyodide SHA-256 verification. See [Troubleshooting](Troubleshooting) if any check reports missing assets.
