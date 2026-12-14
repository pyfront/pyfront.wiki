# Examples

The `examples/` directory in [pyfront/pyfront](https://github.com/pyfront/pyfront/tree/main/examples) contains **12** complete runnable applications covering core full-stack reactivity, multipage routing, 2D Canvas, native SVG, interactive editors, and 3D WebGL scenes.

## Running Any Example

Ensure Pyodide is cached (`pyfront runtime fetch`; plus `pyfront runtime fetch --three` for `3d-*` examples), then run from inside an example directory:

```bash
cd examples/hello-world-py
uv run pyfront check app:app
uv run pyfront dev app:app
```

---

## Core & Full-Stack

| Directory | Runtime | Highlights |
|---|---|---|
| [`hello-world-py`](https://github.com/pyfront/pyfront/tree/main/examples/hello-world-py) | Pyodide Worker | Split `app.py` + `client.py`, `state`, `computed` closures, `effect` synced to `localStorage`, conditional `Show`, `Input` validation, theme toggle, async & threaded sync `@app.server` RPCs, sanitized `PyFrontServerError`. |
| [`multipage-app`](https://github.com/pyfront/pyfront/tree/main/examples/multipage-app) | Pyodide Worker | Modular `client/` tree (`layout.py`, `store.py`, `pages/*`), persistent `AppLayout` + `Outlet`, typed `{user_id:int}` params, auth route guard, `FormState` validation, `use_query` + cache invalidation, `Modal`, `ToastContainer`. |
| [`hello-world`](https://github.com/pyfront/pyfront/tree/main/examples/hello-world) | **Legacy Archived** (`runtime="legacy"`) | Phase 1 SolidJS AST reference app (deprecated; kept for regression parity). |

## 2D Canvas, SVG & Interactive Graphics

| Directory | Module(s) | Highlights |
|---|---|---|
| [`canvas-drawing`](https://github.com/pyfront/pyfront/tree/main/examples/canvas-drawing) | `pyfront.graphics` | Interactive Pen, Rect, and Circle drawing tools, cached layers (`add_layer(..., cache=True)`), gradients, shadows, PNG export (`export_png`). |
| [`svg-gallery`](https://github.com/pyfront/pyfront/tree/main/examples/svg-gallery) | `pyfront.svg` | Reactive color palettes, `<defs>` linear/radial gradients, `<filter>` drop shadow, interactive constellation click picking, `SVGTransform` rotation. |
| [`svg-design-studio`](https://github.com/pyfront/pyfront/tree/main/examples/svg-design-studio) | `pyfront.svg` | `<clipPath>`, `<mask>`, `<pattern>`, `<tspan>` rich text, SVG import sanitization (`import_svg`), SVG & PNG export. |
| [`graphics-playground`](https://github.com/pyfront/pyfront/tree/main/examples/graphics-playground) | `pyfront.graphics`, `pyfront.svg` | Unified 2D performance & capabilities sandbox comparing Canvas and SVG primitives and animations. |
| [`vector-editor`](https://github.com/pyfront/pyfront/tree/main/examples/vector-editor) | `pyfront.graphics`, `pyfront.svg` | Reusable H3 interactive 2D editor built with `SelectionManager`, marquee drag-box selection, 8-handle resize/rotate gizmos, `LayerManager`, snapping, viewport zoom/pan, and `HistoryManager` undo/redo. |

## 3D WebGL (`pyfront.graphics3d`)

*(Requires `pyfront runtime fetch --three`.)*

| Directory | Module | Highlights |
|---|---|---|
| [`3d-scene-graph`](https://github.com/pyfront/pyfront/tree/main/examples/3d-scene-graph) | `pyfront.graphics3d` | `Scene`, nested `Group` hierarchy, reparenting, `Mesh`, `Line`, `Points`, `Vector3`/`Euler`/`Quaternion`/`Matrix4`, binary `BufferGeometry`, `AxesHelper`/`GridHelper`. |
| [`3d-material-lab`](https://github.com/pyfront/pyfront/tree/main/examples/3d-material-lab) | `pyfront.graphics3d` | `StandardMaterial` (roughness/metalness PBR), `BasicMaterial`, `PhongMaterial`, `NormalMaterial`, `Texture2D`, `DataTexture`, `make_checker_texture`, transparency, wireframe. |
| [`3d-lighting-studio`](https://github.com/pyfront/pyfront/tree/main/examples/3d-lighting-studio) | `pyfront.graphics3d` | `AmbientLight`, `HemisphereLight`, `DirectionalLight`, `PointLight`, `SpotLight`, `ShadowConfig`, `Fog`/`FogExp2`, `RendererConfig`. |
| [`3d-interactive-playground`](https://github.com/pyfront/pyfront/tree/main/examples/3d-interactive-playground) | `pyfront.graphics3d` | Perspective/Orthographic camera switching, `OrbitControls`, `TransformControls` gizmo, raycast picking & hover, in-memory GLB `Model3D`, keyframed `Animation3D`, and `250`-cube single-draw-call `InstancedMesh`. |
