# Roadmap

PyFront tracks implementation milestones transparently in [`docs/roadmap.md`](https://github.com/pyfront/pyfront/blob/main/docs/roadmap.md) and architecture decisions in [`docs/decisions/`](https://github.com/pyfront/pyfront/tree/main/docs/decisions).

## Completed Milestones (`0.1.0a0`)

| Phase | Summary of Delivered Work |
|---|---|
| **Phase 1 (Archived Reference)** | Initial Starlette ASGI + WebSocket state sync + SolidJS `1.9.20` renderer (`runtime="legacy"`, now deprecated). |
| **Phases B–D (Pyodide Pivot)** | Benchmarked Pyodide vs MicroPython vs Transcrypt; built dedicated Pyodide `314.0.8` Web Worker runtime, VDOM patcher, signals, AST boundary checks, and versioned WebSocket RPC. |
| **Phases E–F (Full Frontend Foundation)** | Self-hosted `pyfront runtime fetch/verify` with SHA-256 digests, recursive AST client module discovery, SPA `Router` (`RouteGroup`, `Outlet`, guards, params), `FormState`/validators, `use_query` cache, `Context`/`Provider`, `ErrorBoundary`, UI widget library, and `ToastContainer`. |
| **Phases G1–G3 (Optimization, Deps & DX)** | `PF_SNAP_V1` IndexedDB memory snapshots (`~4.9s` cold -> `~794ms` warm in Windows/Chromium benchmark), `pyfront.toml` + `pyfront.lock.json`, `pyfront deps lock/fetch/check`, single-file `@app.page` authoring, `pyfront create` templates, `doctor`, `profile`, browser observers/files/uploads, and live online Pyodide package validation. |
| **Phases H1–H3 (2D Graphics & Editor Framework)** | Python-owned `pyfront.graphics` (Canvas 2D, cached layers, gradients, shadows, animations, PNG export), `pyfront.svg` (native SVG DOM, filters, masks, clip paths, sanitized import/export, spatial-indexed hit testing), and H3 reusable 2D interaction/selection/gizmo/undo-redo editor framework. |
| **Phases H4.0–H4.6 (3D WebGL Engine)** | Optional self-hosted Three.js `0.187.0` lazy runtime (`--three`), `pyfront.graphics3d` scene graph, `Vector3`/`Quaternion`/`Matrix4`, binary `BufferGeometry`, PBR `StandardMaterial` + textures, lights/shadows/fog, `OrbitControls`/`TransformControls`, raycasting, GLTF/GLB loading, `Animation3D`, and single-draw-call `InstancedMesh`. |

## Planned Upcoming Milestones (Not Yet Implemented)

### Phase I — Ecosystem, Charting & Plugins (Planned)
- High-level Python charting abstractions built atop PyFront's 2D Canvas/SVG engines.
- Third-party plugin / custom Python component packaging conventions and reusable UI libraries.

### Phase J — Production Build Tooling, SSR/SSG & Cross-Platform Release (Planned)
- **`pyfront build` and `pyfront start`:** Production packaging and serving CLI commands (not implemented in `0.1.0a0`).
- **SSR / SSG & SEO Primitives:** Server-side HTML pre-rendering, static export, OpenGraph/canonical helpers, `sitemap.xml`, and `robots.txt`.
- **Platform Verification Expansion:** Native macOS, Safari/WebKit, physical mobile device testing, and non-Chromium 3D WebGL2 CI verification.
- **Public PyPI Distribution:** First verified PyPI alpha package publication via Trusted Publishing (`.github/workflows/release.yml`).
