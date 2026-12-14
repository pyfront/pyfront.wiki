# SVG

`pyfront.svg` implements PyFront's native SVG DOM graphics system (`packages/python/pyfront/browser_runtime/client/svg.py`, `svg_io.py`, and `bridge/svg.js`). Instead of wrapping a third-party JavaScript SVG library, Python manages the SVG element tree and sends targeted attribute/child updates directly to native browser `<svg>` elements.

## 1. Exported SVG Elements & Utilities (`pyfront.svg`)

- **Document & Hierarchy:** `SVG`, `Group` (`SVGGroup`), `Defs` (`SVGDefs`), `Title`, `Desc`
- **Shapes & Text:** `Rect`, `Circle`, `Ellipse`, `Line`, `Polyline`, `Polygon`, `Path`, `Text`, `TextSpan`, `Image` (`SVGNode` / `SVGElement` aliases)
- **Definitions & Effects:** `LinearGradient`, `RadialGradient`, `SVGStop`, `Pattern`, `ClipPath` (`SVGClipPath`), `Mask` (`SVGMask`), `Filter` (including `drop_shadow`)
- **Transforms & Events:** `SVGTransform`, `SVGEvent`
- **Import / Validation / Export:** `import_svg(xml_str)`, `validate_svg_path_d(d)` (`svg_io.py` parsing/serialization + SVG/PNG export)

## 2. Reactive SVG, Sanitization & Hit Testing

- **Reactive Attributes:** Any shape attribute (coordinates, `fill`, `opacity`, `filter`, `transform`, text content) can accept a `State`, `Computed`, or `lambda`. PyFront pushes targeted DOM attribute updates (`setAttribute`) rather than regenerating the entire `<svg>` tree.
- **Spatial Indexing for Hit Testing:** `gfx_core.py` spatial indexing accelerates Python-side node hit testing at 10,000+ SVG elements compared to linear scans.
- **Security Sanitization:** `import_svg` and `validate_svg_path_d` strip `<script>` tags, `<!DOCTYPE` / `<!ENTITY` declarations, `on*` inline JS event attributes, and `javascript:` URIs before mounting user-supplied vector markup.

## 3. Runnable Example (`pyfront.svg`)

```python
import pyfront as pf
from pyfront.svg import (
    SVG,
    Circle,
    Filter,
    LinearGradient,
    Path,
    Rect,
    SVGDefs,
    SVGGroup,
    SVGTransform,
    Text,
)

app = pf.App(title="SVG Graphics Example")


@app.page("/")
def home() -> pf.VNode:
    angle = pf.state(0)
    picked = pf.state("None")
    tx = pf.computed(lambda: SVGTransform().translate(240, 140).rotate(angle.value))

    grad = LinearGradient(stops=[(0.0, "#8b5cf6"), (1.0, "#38bdf8")], id="card-grad")
    shadow = Filter(drop_shadow=(0, 6, 10, "rgba(0,0,0,0.4)"), id="drop-fx")

    doc = SVG(
        SVGDefs(grad, shadow),
        Rect(x=0, y=0, width=480, height=280, rx=16, fill="#0b1120"),
        SVGGroup(
            Rect(
                x=-70,
                y=-45,
                width=140,
                height=90,
                rx=14,
                fill=grad,
                filter="url(#drop-fx)",
                on_click=lambda _ev: picked.set("Gradient Badge"),
            ),
            Circle(
                cx=0,
                cy=0,
                r=22,
                fill="#22c55e",
                on_click=lambda _ev: picked.set("Center Dot"),
            ),
            transform=tx,
        ),
        Path(stroke="#38bdf8", stroke_width=3, fill="none")
        .move_to(32, 230)
        .bezier_to(160, 180, 320, 260, 448, 210),
        Text(
            lambda: f"Angle: {angle.value} deg | Selected: {picked.value}",
            x=24,
            y=260,
            font_size=14,
            fill="#e2e8f0",
        ),
        width=480,
        height=280,
        view_box="0 0 480 280",
        responsive=True,
    )

    return pf.Page(
        pf.Column(
            doc,
            pf.Row(
                pf.Button("Rotate +15", on_click=lambda _ev: angle.set((angle.value + 15) % 360)),
                pf.Button("Reset", variant="secondary", on_click=lambda _ev: angle.set(0)),
                gap="sm",
            ),
            gap="md",
        )
    )
```

For full SVG import/export, `<clipPath>` / `<mask>` / `<pattern>` demos, and an interactive node-based vector editor, see `examples/svg-gallery`, `examples/svg-design-studio`, and `examples/vector-editor` ([Examples](Examples)).
