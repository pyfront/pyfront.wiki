# Canvas 2D

`pyfront.graphics` provides PyFront's Python-owned 2D Canvas scene model, styling, hit testing, interaction controllers, undo/redo history, animations, and PNG export, backed by native browser HTML5 Canvas 2D (`canvas.js`).

## 1. Architecture Highlights

- **Python Scene Model:** Python builds and mutates retained `Canvas`, `Layer`, `Group`, and shape nodes inside the Pyodide Worker.
- **HiDPI Rendering:** `canvas.js` handles device-pixel-ratio (`devicePixelRatio`) scaling for crisp shapes and text.
- **Layer Caching:** `canvas.add_layer("drawings", cache=True)` caches offscreen layer surfaces and redraws dirty layers via `.mark_dirty()`.
- **Bulk Performance Primitive:** `BulkRects` efficiently batches thousands of rectangles.

## 2. Exported Shapes & Primitives (`pyfront.graphics`)

- **Container & Scene:** `Canvas`, `Layer`, `Group`, `display`
- **Shapes:** `Rect`, `Circle`, `Ellipse`, `Line`, `Polygon`, `Polyline`, `Path`, `Text`, `Image`, `BulkRects`
- **Styling & Transforms:** `LinearGradient`, `RadialGradient`, `Shadow`, `Transform`, `Matrix2D`, `BBox`, `ViewportTransform`
- **Events:** `GraphicsEvent`, `CanvasPointerEvent`, `CanvasWheelEvent`, `CanvasKeyEvent` (`on_click`, `on_pointer_down`, `on_pointer_move`, `on_pointer_up`, `on_hover`, etc.)
- **2D Editor & History Infrastructure (H3):** `SelectionManager`, `LayerManager`, `EditorController`, `HistoryManager`, `GeometryCommand`, `StyleCommand`, `CallbackCommand`
- **Animation:** `Animation`, `animate` (runs smooth browser `requestAnimationFrame` tweens in `anim.js` without per-frame Worker IPC)
- **Export:** `await canvas.export_png("drawing.png")`

## 3. Runnable Example (`pyfront.graphics`)

```python
import pyfront as pf
from pyfront.graphics import Circle, LinearGradient, Rect, Shadow, Text

app = pf.App(title="Canvas 2D Example")


@app.page("/")
def home() -> pf.VNode:
    clicks = pf.state(0)
    canvas = pf.Canvas(width=640, height=320, background="#0f172a")

    canvas.add(
        Rect(
            24,
            24,
            220,
            110,
            radius=12,
            fill=LinearGradient(24, 24, 244, 134, ((0.0, "#8b5cf6"), (1.0, "#22c55e"))),
            shadow=Shadow(color="rgba(0,0,0,0.45)", blur=12, offset_y=6),
        )
    )
    canvas.add(
        Circle(
            360,
            160,
            52,
            fill="#38bdf8",
            on_click=lambda _ev: clicks.set(clicks.value + 1),
        )
    )
    canvas.add(
        Text(
            lambda: f"Circle clicks: {clicks.value}",
            24,
            220,
            font_size=20,
            color="#f8fafc",
        )
    )

    async def export_image(_ev: pf.DOMEvent) -> None:
        await canvas.export_png("pyfront-canvas.png")

    return pf.Page(
        pf.Column(
            canvas,
            pf.Button("Export PNG", on_click=export_image),
            gap="md",
        )
    )
```

For full freehand drawing, multi-layer management, marquee box-selection, resize handles, and undo/redo history, inspect `examples/canvas-drawing`, `examples/graphics-playground`, and `examples/vector-editor` ([Examples](Examples)).
