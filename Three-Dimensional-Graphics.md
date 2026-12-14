# Three-Dimensional Graphics

`pyfront.graphics3d` provides a Python-owned 3D scene graph, 3D mathematics, binary geometry buffers, PBR materials, lighting, shadows, cameras, interactive controls, raycast picking, glTF/GLB model loading, keyframe animations, and GPU instancing (`InstancedMesh`).

Under the hood, PyFront lazy-loads self-hosted **Three.js `0.187.0`** (`MIT`) inside `graphics3d.js`. Developers write pure Python and never manage raw Three.js objects or JavaScript glue.

## 1. Prerequisites

Three.js is intentionally kept separate from PyFront's core wheel so apps that do not use 3D stay lightweight. Fetch and verify the self-hosted `0.187.0` archive once:

```bash
pyfront runtime fetch --three
pyfront runtime verify --three
```

## 2. Exported API Surface (`pyfront.graphics3d`)

- **Scene & Objects:** `View3D`, `Scene` (`Scene3D`), `Object3D`, `Group`, `Mesh`, `Line`, `Points`, `InstancedMesh`, `AxesHelper`, `GridHelper`
- **3D Math:** `Vector3`, `Euler`, `Quaternion`, `Matrix4`
- **Geometries & Bounds:** `BoxGeometry`, `SphereGeometry`, `PlaneGeometry`, `CylinderGeometry`, `ConeGeometry`, `TorusGeometry`, `CapsuleGeometry`, `BufferGeometry`, `BufferAttribute`, `BoundingBox3D`, `BoundingSphere3D`
- **Materials & Textures:** `Material` (`Material3D`), `StandardMaterial` (PBR `roughness`, `metalness`, `emissive`), `BasicMaterial`, `PhongMaterial`, `NormalMaterial`, `LineBasicMaterial`, `PointsMaterial`, `Texture` (`Texture2D`, `.from_file`, `.from_bytes`), `DataTexture`, `make_checker_texture`
- **Lighting, Shadows & Environment:** `AmbientLight`, `HemisphereLight`, `DirectionalLight`, `PointLight`, `SpotLight`, `ShadowConfig`, `Fog`, `FogExp2`, `RendererConfig`
- **Cameras & Interactive Controls:** `PerspectiveCamera`, `OrthographicCamera`, `OrbitControls`, `TransformControls` (runs smoothly at 60fps on the browser thread without per-frame Worker IPC)
- **Picking & Selection:** `Ray3`, `RayHit`, `PointerEvent3D`, `Selection3D`, `raycast_scene`
- **glTF / GLB Models:** `Model3D` (`Model3D.from_file`, `Model3D.from_bytes`), `load_gltf`, `make_minimal_glb`
- **Keyframed Animations:** `KeyframeTrack3D`, `AnimationClip3D`, `Animation3D` (supports `play()`, `pause()`, `loop="repeat"`, `on_loop`)

## 3. Runnable Example (`pyfront.graphics3d`)

```python
import math
import pyfront as pf
from pyfront.graphics3d import (
    AmbientLight,
    Animation3D,
    AnimationClip3D,
    BoxGeometry,
    DirectionalLight,
    GridHelper,
    InstancedMesh,
    KeyframeTrack3D,
    Mesh,
    Model3D,
    OrbitControls,
    PerspectiveCamera,
    Scene,
    StandardMaterial,
    View3D,
    make_minimal_glb,
)

app = pf.App(title="PyFront 3D Scene")


@app.page("/")
def home() -> pf.VNode:
    picked = pf.state("Click a 3D mesh to raycast")

    cube = Mesh(
        BoxGeometry(1.1, 1.1, 1.1),
        StandardMaterial(color="#8b5cf6", roughness=0.35, metalness=0.2),
        position=(-1.2, 0.75, 0.0),
        on_click=lambda ev: picked.set(f"Picked cube @ dist={ev.distance or 0:.2f}"),
    )

    glb_bytes = make_minimal_glb(base_color_rgba=(0.22, 0.74, 0.97, 1.0))
    model = Model3D.from_bytes(glb_bytes, position=(1.2, 0.75, 0.0))

    grid = InstancedMesh(BoxGeometry(0.2, 0.08, 0.2), StandardMaterial(color="#ffffff"), count=100)
    for i in range(100):
        grid.set_transform_at(i, position=((i % 10) * 0.45 - 2.0, -0.05, (i // 10) * 0.45 - 2.2))
        grid.set_color_at(i, "#38bdf8" if i % 2 == 0 else "#6366f1")

    clip = AnimationClip3D(
        "Spin",
        [KeyframeTrack3D(cube, "rotation", [(0.0, (0, 0, 0)), (2.0, (0, math.tau, 0))])],
    )
    spin = Animation3D(clip, loop="repeat", auto_play=True)

    scene = Scene(
        AmbientLight(intensity=0.6),
        DirectionalLight(intensity=1.5, position=(4.0, 7.0, 5.0)),
        GridHelper(size=10.0, divisions=10),
        cube,
        model,
        grid,
        background="#0b1120",
    )
    camera = PerspectiveCamera(fov=45, position=(0.0, 2.8, 5.4), target=(0.0, 0.6, 0.0))
    view = View3D(scene=scene, camera=camera, controls=OrbitControls(), animations=[spin])

    return pf.Page(pf.Column(pf.Text(picked), view.to_vnode(), gap="md"))
```

## 4. Performance Notes & Known WebGL Limitations

- **Instanced Rendering (Single-Environment Chromium Benchmark):** `10,000` static instanced cubes plus `1` animated cube rendered in **`2` GPU draw calls** (`0` post-ready network requests); packing `50,000` binary instance matrices completed in `0.826 ms` (`3,125 KB` binary payload).
- **Binary Geometry Transfers:** `BufferGeometry` uses raw binary `ArrayBuffer` transfers (`Transferable`) to avoid JSON array serialization overhead.
- **`LineBasicMaterial.linewidth` WebGL Clamp:** Desktop WebGL drivers (including ANGLE/Chromium on Windows) clamp line widths above `1.0 px` to `1.0` regardless of Three.js configuration.
- **Browser Testing Scope:** WebGL2 `pyfront.graphics3d` E2E tests have been verified on **Windows 11 Playwright Chromium**. Firefox, Edge, Safari/WebKit, and physical mobile 3D WebGL2 paths are not yet tested (see [Testing](Testing)).
