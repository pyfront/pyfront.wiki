# Architecture

PyFront is designed around a permanent architectural contract: **PyFront owns the framework, application runtime, reactive system, routing, communication protocol, browser APIs, and 2D/3D Python APIs; it reuses Pyodide (interpreter), Starlette/Uvicorn (ASGI host), and browser-native rendering foundations.**

## 1. Permanent Ownership Matrix

| Subsystem | Owner | Implementation |
|---|---|---|
| Component system & VDOM | **PyFront** | `VNode`, `@component`, `CustomElement`, `Show`, `For`, `ErrorBoundary`, UI widgets |
| Reactive engine | **PyFront** | `State`, `Computed`, `Effect`, `Scope`, `batch`, `Context`/`Provider`, `use_query` |
| Client SPA Router | **PyFront** | `Router`, `Route`, `RouteGroup`, `Outlet`, `Link`, typed params, guards, History API sync |
| Application runtime & bundling | **PyFront** | Worker orchestration, AST boundary validation, recursive discovery, single-file extraction, `PF_SNAP_V1` snapshots |
| Browser interoperability | **PyFront** | `pf.browser.*` Python APIs + minimal internal JS bridge |
| Client/server RPC | **PyFront** | Versioned WebSocket RPC (`v: 2`, `/_pyfront/rpc`), streaming, push events, multipart upload, `Session` |
| 2D & 3D Python APIs | **PyFront** | `pyfront.graphics` (Canvas 2D), `pyfront.svg` (SVG DOM), `pyfront.graphics3d` (Scene graph, PBR, GLTF, controls) |
| Browser Python interpreter | **Pyodide** | Pinned Pyodide `314.0.8` (CPython `3.14` Wasm) running in a dedicated Web Worker |
| Backend ASGI host | **Starlette / Uvicorn** | Python `>= 3.11` CPython server |
| Low-level 3D GPU rasterizer | **Three.js / WebGL2** | Optional self-hosted Three.js `0.187.0` (`MIT`), lazy-loaded internally behind `pyfront.graphics3d` |

## 2. System Data Flow

```mermaid
flowchart TB
    subgraph Browser["Browser (Main Thread)"]
        Shell["Immediate HTML/CSS Shell<br/>(#pf-shell-loader)"]
        MainJS["Internal JS Bridge<br/>(main.js + styles.css)"]
        DOM["Native DOM / CSS"]
        CanvasJS["canvas.js<br/>(Canvas 2D)"]
        SvgJS["svg.js<br/>(Native SVG DOM)"]
        AnimJS["anim.js<br/>(rAF Tweens)"]
        G3DJS["graphics3d.js<br/>(Three.js 0.187.0 WebGL2)"]
        MainJS --> DOM
        MainJS --> CanvasJS
        MainJS --> SvgJS
        MainJS --> AnimJS
        MainJS --> G3DJS
    end

    subgraph Worker["Dedicated Web Worker"]
        WorkerJS["worker.js + PF_SNAP_V1 IndexedDB Cache"]
        Pyodide["Pyodide 314.0.8 (CPython 3.14 Wasm)"]
        ClientPy["User Client Python<br/>(PyFront VDOM, Signals, Router, 2D/3D Scenes)"]
        WorkerJS --> Pyodide --> ClientPy
    end

    subgraph Backend["Backend Server (CPython >= 3.11)"]
        ASGI["Starlette ASGI + Uvicorn"]
        RPC["@app.server & @app.upload<br/>(Async + AnyIO Thread Pool)"]
        Assets["Self-Hosted Runtime & Bundle Endpoints"]
        ASGI --> RPC
        ASGI --> Assets
    end

    MainJS <-- "postMessage: VNode Patches, Batched rAF, Typed Events" --> WorkerJS
    Pyodide <-- "WebSocket /_pyfront/rpc & POST /_pyfront/upload" --> ASGI
```

## 3. Two-Target Execution Model

PyFront maintains an explicit boundary between code that runs in the browser and code that runs on the server:

1. **Browser-executed Python (Pyodide Web Worker):**
   - Component trees, local signals, computed derivations, effects, validation, SPA routing, Canvas/SVG/3D scene objects, and `pf.browser.*` interactions.
   - Zero network round trips for local UI state updates (`0` backend requests per click).
2. **Server-executed Python (CPython ASGI):**
   - `@app.server` RPC functions and `@app.upload` multipart handlers.
   - Database drivers, credentials, API tokens, OS filesystem access, and heavy C-extension workloads.

When using `client_file=...`, `collect_client_bundle()` traverses local relative and sibling imports recursively, rejects circular or missing imports, and blocks forbidden server modules via AST checks (`DEFAULT_FORBIDDEN_MODULES`). In single-file `@app.page("/")` mode, `extract_single_file_client_bundle()` strips server handlers and extracts only client components and safe shared imports. See [Security Model](Security-Model) for details and caveats.

## 4. Minimal Internal JavaScript Bridge

Because browsers only expose DOM, WebGL2, and Web APIs to JavaScript, PyFront ships a small, self-contained vanilla ESM bridge inside `packages/python/pyfront/browser_runtime/bridge/`:

- `main.js` — Main-thread VDOM patcher, event delegation, Worker startup, `pf.browser.*` DOM/Observer/Clipboard/Storage host handlers, optional `debug=True` error banner (`#pf-runtime-banner`).
- `worker.js` — Dedicated Web Worker orchestrator, Pyodide `314.0.8` bootstrap, `PF_SNAP_V1` IndexedDB snapshot cache, `loadPackage`, module mounting.
- `canvas.js` — HiDPI 2D Canvas renderer, layer caching, hit-test forwarding, PNG export.
- `svg.js` — Native SVG DOM patcher, defs/gradients/filters mounting, SVG/PNG export.
- `anim.js` — 60fps `requestAnimationFrame` tween engine (no per-frame Worker IPC).
- `graphics3d.js` — Lazy-loaded Three.js `0.187.0` WebGL2 scene reconciler, binary `Float32Array`/`Uint32Array` buffer upload, `OrbitControls`, `TransformControls`, raycasting, GLTF/GLB loader, `InstancedMesh` rendering.
- `styles.css` — Theme variables (`light`/`dark`), layout primitives, UI widget styles.

## 5. Legacy Phase 1 Runtime (`runtime="legacy"`)

PyFront originally prototyped a Python AST-over-WebSocket renderer backed by SolidJS `1.9.20` (`packages/frontend/`). That implementation is **deprecated and archived** under `pyfront.legacy` (`App(..., runtime="legacy")`, which emits a `DeprecationWarning`). It is retained only for backward compatibility reference and is not used by Python-native apps.

## 6. Architecture Decision Records (ADRs)

All architectural choices and trade-offs are documented in `docs/decisions/` in the main repository:

- [ADR-0001: Frontend Runtime (Legacy Phase 1)](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0001-frontend-runtime.md)
- [ADR-0002: Backend ASGI (Starlette + Uvicorn)](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0002-backend-asgi.md)
- [ADR-0003: State Model](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0003-state-model.md)
- [ADR-0004: Wire Protocol](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0004-wire-protocol.md)
- [ADR-0005: Styling & Design Tokens](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0005-styling-design-tokens.md)
- [ADR-0006: SolidJS v1 vs v2 (Legacy Phase 1)](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0006-solidjs-v1-vs-v2.md)
- [ADR-0007: Browser Python Runtime (Pyodide in Web Worker)](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0007-browser-python-runtime.md)
- [ADR-0008: Execution Boundaries](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0008-execution-boundaries.md)
- [ADR-0009: Browser Interop](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0009-browser-interop.md)
- [ADR-0010: Dependency Management & Memory Snapshots](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0010-dependency-management-and-snapshots.md)
- [ADR-0011: 2D Graphics Architecture](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0011-2d-graphics-architecture.md)
- [ADR-0012: SVG Architecture](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0012-svg-architecture.md)
- [ADR-0013: 3D Graphics Architecture](https://github.com/pyfront/pyfront/blob/main/docs/decisions/ADR-0013-3d-graphics-architecture.md)
