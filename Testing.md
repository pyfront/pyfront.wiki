# Testing

PyFront separates fast host unit/static tests from browser-E2E, runtime-asset, and live-network tests using explicit pytest markers (`pyproject.toml`).

## 1. Pytest Markers & Test Commands

| Marker | Requirements | CI Job |
|---|---|---|
| *(unmarked core)* | Pure Python unit, boundary, router, ASGI, CLI, and security tests (no Pyodide or Chromium needed) | `python-core` (`ubuntu-latest` & `windows-latest`, Python `3.11`–`3.14`) |
| `runtime_assets` | Cached Pyodide `314.0.8` (and Three.js `0.187.0` for 3D) | `browser-and-runtime` |
| `browser` | Playwright Chromium binary + runtime assets | `browser-and-runtime` |
| `online` | Network access (`https://cdn.jsdelivr.net/pyodide/v314.0.8/full/`) + `PYFRONT_RUN_ONLINE_PACKAGE_TEST=1` | `online-package-validation` |

### Run Core Tests (No Browser / Assets Required)

```bash
uv run pytest -v -m "not browser and not runtime_assets and not online"
```

### Run Static Quality Gates & JS Syntax Checks

```bash
uv run ruff check packages tests examples
uv run pyright
node --check packages/python/pyfront/browser_runtime/bridge/main.js
node --check packages/python/pyfront/browser_runtime/bridge/worker.js
```

### Run Full Offline Suite (Including Chromium E2E)

```bash
uv run pyfront runtime fetch
uv run pyfront runtime fetch --three
uv run pyfront runtime verify --three
uv run playwright install chromium
uv run pytest -v
```

### Run Clean Wheel & Sdist Isolation Tests

`tests/packaging/test_wheel_and_sdist.py` builds the wheel and sdist and installs them into an isolated virtual environment outside the repository. In offline CI or air-gapped hosts, populate a wheelhouse directory first and set `PYFRONT_PACKAGING_WHEELHOUSE`:

```bash
uv build
uv run pytest -v tests/packaging/test_wheel_and_sdist.py
```

### Legacy Phase 1 Frontend Tests (Optional)

```bash
npm --prefix packages/frontend run typecheck
npm --prefix packages/frontend test
```

## 2. Browser & OS Verification Matrix (Alpha `0.1.0a0`)

Verification has been executed locally on **Windows 11 (`AMD64`)** plus **Linux core tests in WSL** and GitHub Actions CI (`ubuntu-latest`, `windows-latest`). Untested platforms are stated honestly below—see [browser-compatibility.md](https://github.com/pyfront/pyfront/blob/main/docs/release/browser-compatibility.md) for the exact record.

| Subsystem | Playwright Chromium (Win11) | Chrome Desktop | Edge Desktop | Firefox Desktop | Pixel 7 Emulation | Linux CI / WSL | macOS / Safari WebKit | Physical Mobile |
|---|---|---|---|---|---|---|---|---|
| **Core Pyodide Worker + State + RPC** | Passed | Passed | Passed | Passed | Passed | Core + CI | **Not tested** | **Not tested** |
| **Multipage Router, Forms, Streaming** | Passed | Passed | Passed | — | — | CI | **Not tested** | **Not tested** |
| **H1 Canvas 2D + PNG Export** | Passed | Passed | Passed | Passed | Passed | CI | **Not tested** | **Not tested** |
| **H2 SVG DOM + Export** | Passed | Passed | Passed | Passed | Passed | CI | **Not tested** | **Not tested** |
| **H3 Interactive 2D Editor** | Passed | Covered | Passed | Not tested | Passed | CI | **Not tested** | **Not tested** |
| **H4 WebGL2 3D Engine + GLTF + Instancing** | Passed | Not separately tested | Not separately tested | Not tested | Not tested | CI | **Not tested** | **Not tested** |
