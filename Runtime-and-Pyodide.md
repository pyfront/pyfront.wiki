# Runtime and Pyodide

PyFront executes browser-side Python using **Pyodide `314.0.8`** (CPython `3.14.2` compiled to `wasm32-emscripten`) inside a dedicated **Web Worker**.

## Why Pyodide in a Dedicated Web Worker?

During Phase B comparative benchmarking against MicroPython WASM and Transcrypt (see [Runtime Benchmarking Results](https://github.com/pyfront/pyfront/blob/main/docs/research/benchmarking-results.md)):

- **Full CPython compatibility:** Pyodide passed `15 / 15` stdlib and syntax probes (`dataclasses`, `typing`, `decimal`, `urllib.parse`, Python `3.10+` `match/case`), whereas MicroPython passed `7 / 15` and Transcrypt (compiled JS) passed `3 / 15`.
- **Zero main-thread UI freeze:** Running Pyodide on the browser main thread produced `66.6 ms` `requestAnimationFrame` stalls; moving Python to a Web Worker keeps the UI thread at a steady `16.7–16.8 ms` (`60fps`) with only `~0.1–0.3 ms` `postMessage` overhead.
- **Lower main-thread JS heap:** Offloading Python execution to the Worker reduces main-thread JS heap footprint from `9.94 MB` to `1.80–2.96 MB`.

## Startup Lifecycle & Snapshot Caching (`PF_SNAP_V1`)

1. **Immediate Shell (`~48–58 ms`):** Before any WebAssembly starts, Starlette serves an HTML document containing `#pf-shell-loader` (customizable via `App(loading_title=..., loading_message=...)`), preventing blank white screens.
2. **Cold Boot:** `worker.js` fetches self-hosted `pyodide.asm.wasm`, `python_stdlib.zip`, and bridge Python runtime files (`/_pyfront/pyodide/*`), boots Pyodide, imports `pyfront.browser_runtime.client`, and mounts the app.
3. **Snapshot Save (`PF_SNAP_V1`):** When `snapshot_cache=True` (default in `App` and `[runtime].snapshot_cache` in `pyfront.toml`), the Worker captures Pyodide's initialized memory snapshot (`makeMemorySnapshot`), keyed by runtime version, client package lock hash, and preloaded imports, and stores it in browser **IndexedDB**.
4. **Warm Reload:** Subsequent loads restore the IndexedDB snapshot (`snapshotHit=true`), skipping Wasm cold init and `python_stdlib.zip` extraction (`~1.6 ms` Python import overhead vs `~89.7 ms` cold), then mount the current `bundle.json`.

> **Tip:** To debug without snapshot reuse or verify a clean cold boot, pass `App(..., snapshot_cache=False)`, set `snapshot_cache = false` in `pyfront.toml`, or run `pyfront profile app:app`.

## Measured Performance Baseline (Single Environment)

> **Important Scope Caveat:** The numbers below were measured on one local workstation (**Windows 11 `AMD64`, 16 logical CPUs, CPython `3.14.9`, Playwright Headless Chromium `160`**, `examples/hello-world-py/app.py`). They are **reference measurements, not universal guarantees** across low-end hardware, mobile CPUs, or untested browsers.

| Metric | Phase D Baseline | Phase G1 (Snapshots + Lazy PEP 562 + Prefetch) |
|---|---:|---:|
| **Visible HTML/CSS shell** | `45.07 ms` | `57.75 ms` |
| **Cold interactive TTI** | `6,100.26 ms` | `4,926.53 ms` |
| **Cold compressed transfer** | `6,245.71 KB` | `6,240.43 KB` |
| **Warm interactive TTI** | `5,629.54 ms` | `794.37 ms` (`snapshotHit=true`) |
| **Warm compressed transfer** | `19.99 KB` | `41.62 KB` |
| **Python import phase (`pyimportMs`)** | `~250 ms` | `1.6 ms` warm (`89.7 ms` cold) |
| **Local click latency** | `16.6 ms` median | `16.7 ms` median (`17.7 ms` p95) |
| **Local backend requests** | `0` | `0` |
| **Memory (Main JS + Wasm)** | `2.67–2.90 MB + 30 MB` | `2.74–2.96 MB + 30 MB` |

Notice the trade-off: cold startup downloads `~6.24 MB` compressed assets once (`4.9–5.8 s` first visit), so PyFront is not yet optimized for sub-second SEO/first-visit landing pages without an interim static HTML shell (see [Backend and ASGI](Backend-and-ASGI) and [FAQ](FAQ)).

## Browser Python (`wasm32-emscripten`) Differences vs Server CPython

- **`sys.platform`:** Returns `"emscripten"` in browser code (`sys.implementation.name == "cpython"`, version `3.14.x`).
- **Asyncio & Event Loop:** Uses Pyodide's WebAssembly event loop integrated with browser promises/tasks (`asyncio.ensure_future`, `await pf.rpc(...)`, `await pf.browser.sleep(...)`). Do **not** call blocking `time.sleep(...)` in client code—it stalls the Worker; use `await pf.browser.sleep(seconds)`.
- **No Raw OS Sockets / Threads / Subprocesses:** Modules such as `socket`, `ssl`, `subprocess`, `multiprocessing`, `sqlite3`, and `ctypes` are restricted by WebAssembly sandboxing and blocked by PyFront's client AST validator. Use `@app.server` for OS, database, and network-driver work.
- **Runtime Diagnostics & Profiling:** Call `pf.runtime_diagnostics()` inside client code or run `pyfront profile app:app --json` from the CLI. See [CLI Reference](CLI-Reference).
