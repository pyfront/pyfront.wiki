# PyFront Official Wiki

**PyFront** (`0.1.0a0`, Alpha) is a Python-native frontend and full-stack web application framework licensed under **Apache License 2.0**.

> **Alpha Status & Distribution Notice**
> PyFront `0.1.0a0` is pre-1.0 alpha software and is **not yet published on PyPI**. Install from source (`git clone`) or a locally built wheel/sdist. See [Installation](Installation) and [Roadmap](Roadmap) for current capabilities and limitations.

## Core Philosophy

**Python defines and executes the application. The browser owns native rendering.**

- **Frontend logic runs in real browser Python:** Components, reactive state, event handlers, validation, SPA routing, Canvas/SVG scene graphs, and 3D scene management run inside pinned **Pyodide `314.0.8`** (CPython `3.14` WebAssembly) inside a dedicated Web Worker.
- **Backend logic runs on CPython ASGI:** Database access, secrets, authentication, file uploads, and compute-heavy work run explicitly in `@app.server` and `@app.upload` handlers over **Starlette** and **Uvicorn**.
- **PyFront owns the framework:** Component system, reactive engine, SPA router, WebSocket RPC protocol, browser API wrappers, and 2D/3D Python APIs belong to PyFront. JavaScript is restricted to a small internal interoperability bridge—developers do not write React, SolidJS, or JavaScript for normal applications.

## Quick Architecture Snapshot

```mermaid
flowchart LR
    Worker["Pyodide 314.0.8 Web Worker<br/>(Python UI, State, Router, 2D/3D Scenes)"] <-- "VNode Patches & Events" --> Bridge["Minimal JS Bridge<br/>(Main Thread DOM / Canvas / SVG / Three.js WebGL2)"]
    Worker <-- "WS /_pyfront/rpc & POST /_pyfront/upload" --> Server["CPython ASGI Backend<br/>(Starlette + Uvicorn + Sessions)"]
```

## Wiki Directory

### Getting Started
- [Getting Started](Getting-Started) — Prerequisites, workflow, and authoring styles
- [Installation](Installation) — Source setup, `uv`, self-hosted Pyodide/Three.js asset fetching, offline cache
- [Quickstart](Quickstart) — Build and run your first full-stack Python-native app

### Core Framework
- [Architecture](Architecture) — Ownership contract, two-target execution model, ADRs, bridge internals
- [Runtime and Pyodide](Runtime-and-Pyodide) — Web Worker lifecycle, `PF_SNAP_V1` snapshots, benchmarks, caveats
- [Components](Components) — Layout, forms, overlays, styling, `@component`, and `CustomElement`
- [Reactivity](Reactivity) — `state`, `computed`, `effect`, `batch`, Context, and `use_query` caching
- [Routing and Lifecycle](Routing-and-Lifecycle) — `Router`, nested layouts, typed params, guards, `on_mount`/`on_cleanup`
- [Backend and ASGI](Backend-and-ASGI) — `@app.server`, WebSocket RPC, streaming, uploads, `SessionStore`
- [Browser APIs](Browser-APIs) — Storage, clipboard, files, observers, timers, and navigation

### Graphics & Visualization
- [Canvas 2D](Canvas-2D) — `pyfront.graphics` shapes, layers, hit testing, editor tools, animations
- [SVG](SVG) — `pyfront.svg` native DOM vector graphics, filters, gradients, import/export
- [Three-Dimensional Graphics](Three-Dimensional-Graphics) — `pyfront.graphics3d` WebGL2 scene graph, PBR materials, GLTF/GLB, instancing

### Tooling, Security & Operations
- [CLI Reference](CLI-Reference) — `create`, `dev`, `check`, `runtime`, `deps`, `doctor`, `profile`, `info`
- [Dependency Management](Dependency-Management) — `pyfront.toml`, `pyfront.lock.json`, client/server isolation
- [Security Model](Security-Model) — Execution boundaries, CSP, WebSocket/origin checks, SHA-256 verification
- [Examples](Examples) — Walkthrough of all 12 repository examples
- [Testing](Testing) — Test markers, Ruff/Pyright/Playwright suites, verified vs untested browser matrix
- [Troubleshooting](Troubleshooting) — Common errors and diagnostics with `pyfront doctor` and `pyfront profile`

### Project Info
- [FAQ](FAQ) — Comparisons, startup trade-offs, SSR status, licensing
- [Roadmap](Roadmap) — Completed milestones (`H1`–`H4.6`, `G1`–`G3`) and upcoming Phase `I`/`J` work
- [Contributing](Contributing) — Development setup, architectural rules, license terms

## External Links
- Main Repository: [pyfront/pyfront](https://github.com/pyfront/pyfront)
- Issue Tracker: [GitHub Issues](https://github.com/pyfront/pyfront/issues)
- License: [Apache License 2.0](https://github.com/pyfront/pyfront/blob/main/LICENSE)
- Third-Party Notices: [THIRD_PARTY_NOTICES.md](https://github.com/pyfront/pyfront/blob/main/THIRD_PARTY_NOTICES.md)
