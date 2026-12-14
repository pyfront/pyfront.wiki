# FAQ

### How is PyFront different from Streamlit, Gradio, Reflex, NiceGUI, or PyScript?
- **Vs. Streamlit / Gradio / NiceGUI:** Those primarily keep Python state on the server and re-run callbacks over the network. PyFront executes browser UI logic, reactivity, validation, and 2D/3D scenes in real **WebAssembly Python inside a dedicated Web Worker** (`0` backend requests for local clicks), calling your CPython backend only via explicit `@app.server` RPCs.
- **Vs. Reflex:** Reflex compiles Python UI code into React/Next.js JavaScript apps. PyFront executes actual Python in the browser and owns its Python component, reactive, routing, and graphics APIs without requiring React or SolidJS.
- **Vs. PyScript:** PyScript is a general browser-Python script runner; PyFront is a full-stack ASGI + frontend framework with its own VDOM, signals, router, WebSocket RPC protocol, dependency lockfiles, snapshot cache, and 2D/3D engines built around Pyodide.

### Do developers need to write React, SolidJS, or JavaScript?
No. Application developers write pure Python (`pyfront`, `pyfront.graphics`, `pyfront.svg`, `pyfront.graphics3d`). Only PyFront's internal browser bridge uses vanilla JS/ESM (`main.js`, `worker.js`, `canvas.js`, `svg.js`, `anim.js`, `graphics3d.js`). Node.js and npm are not needed unless working on the archived legacy Phase 1 SolidJS frontend (`runtime="legacy"`).

### Can I install PyFront from PyPI right now?
Not yet. Version `0.1.0a0` is an unpublished alpha on GitHub. Install from source (`git clone` + `uv sync --locked`) or build a wheel locally with `uv build`. See [Installation](Installation).

### Why is first-load startup ~5 seconds, and how fast are repeat visits?
Cold boot transfers `~6.24 MB` compressed WebAssembly (`pyodide.asm.wasm` + `python_stdlib.zip`) and boots CPython in the Worker (`~4.93 s` in our Windows/Chromium benchmark). On repeat visits, PyFront restores its `PF_SNAP_V1` IndexedDB memory snapshot (`~794 ms` warm TTI, `~42 KB` wire in the same benchmark). See [Runtime and Pyodide](Runtime-and-Pyodide) for exact methodology and caveats.

### Is Server-Side Rendering (SSR) or Static Site Generation (SSG) supported?
Not in `0.1.0a0`. Pages serve `#pf-shell-loader` and hydrate in the browser Worker; there is no automatic HTML SSR, SSG, `sitemap.xml`, or `robots.txt` generator yet (planned for Phase J). For public marketing/docs sites today, pair static HTML landing/doc pages with PyFront for interactive routes/playgrounds.

### Can I use `numpy`, `pydantic`, or `psycopg` in browser Python?
- **`numpy` and `pydantic`:** Yes—pure-Python wheels and Pyodide-compiled `wasm32-emscripten` packages work via `pyfront.toml` (`[client].dependencies`) or `await pf.load_package(...)`.
- **`psycopg`, `sqlite3`, `sqlalchemy`, `boto3`, `redis`:** No—native OS/network drivers are blocked on client code (`ExecutionBoundaryError`). Run those inside `@app.server` on your CPython backend.

### Is PyFront ready for production?
PyFront `0.1.0a0` is explicitly **Alpha**: APIs may evolve, SSR/SSG and `pyfront build`/`start` are planned, default `InMemorySessionStore` is single-process only, and macOS/Safari/WebKit plus physical mobile devices have not yet been verified.

### What license does PyFront use?
Original PyFront source code is licensed under **Apache License 2.0** ([LICENSE](https://github.com/pyfront/pyfront/blob/main/LICENSE)). Bundled/reused third-party components include **Pyodide `314.0.8`** (`MPL-2.0` + CPython `PSF-2.0`) and optional **Three.js `0.187.0`** (`MIT`), documented in [THIRD_PARTY_NOTICES.md](https://github.com/pyfront/pyfront/blob/main/THIRD_PARTY_NOTICES.md). Note that `uvloop` (an optional Linux/macOS dependency installed via `uvicorn[standard]`) is currently flagged `NEEDS REVIEW` in the project's internal license audit (`docs/release/license-audit.md`).
