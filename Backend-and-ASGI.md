# Backend and ASGI

PyFront runs its backend on **Starlette** (ASGI 3) and **Uvicorn** (`python >= 3.11`). Frontend components never execute on the server, and backend handlers never ship to the browser.

## 1. Configuring `pf.App`

```python
from pathlib import Path
import pyfront as pf

app = pf.App(
    title="Workspace App",
    debug=False,                         # True shows browser runtime traceback banner
    allowed_origins=["https://app.example.com"],
    session_ttl_seconds=1800.0,
    max_ws_bytes=1_048_576,
    max_upload_bytes=10_485_760,
    client_file=Path(__file__).with_name("client.py"),
    client_entry_fn="home",
    assets_dir=Path(__file__).with_name("assets"),
    snapshot_cache=True,
)
```

- `app.asgi_app` exposes the cached Starlette ASGI instance (`uvicorn app:app.asgi_app`).
- `app.build_asgi(session_store=...)` builds a fresh ASGI instance with a custom `SessionStore`.
- `app.run(host="127.0.0.1", port=8000, reload=False)` launches Uvicorn programmatically.

## 2. Explicit Server RPC (`@app.server`)

Expose backend Python functions explicitly with `@app.server` or `@app.server("custom_name")`:

```python
import time
import pyfront as pf

app = pf.App(title="Backend RPC Demo")


@app.server("greet")
async def greet(name: str, session: pf.Session) -> dict[str, object]:
    count = int(session.data.get("count", 0)) + 1
    session.data["count"] = count
    return {"message": f"Hello {name}", "calls": count}


@app.server("heavy_sync_job")
def heavy_sync_job(value: int) -> dict[str, int]:
    # Synchronous @app.server functions are automatically offloaded via anyio.to_thread.run_sync
    time.sleep(0.05)
    return {"squared": value * value}
```

### Calling RPCs from Browser Python
In client code (`@app.page` or `client/`):

```python
import pyfront as pf


async def fetch_greeting(user_name: str) -> str:
    try:
        res = await pf.rpc("greet", name=user_name)
        return str(res["message"])
    except pf.PyFrontServerError as exc:
        return f"Server error [{exc.code}]: {exc.message}"
    except pf.PyFrontRPCError as exc:
        return f"Transport error: {exc}"
```

### Streaming RPC & Server Push Events
- **`await pf.rpc_stream(...)` / `async for chunk in pf.rpc_stream("name", ...)`:** Consumes incremental chunks yielded by async generator `@app.server` handlers over WebSocket `/_pyfront/rpc`.
- **`pf.on_server_event("event_name", callback)`:** Subscribes browser Python handlers to explicit server-pushed events.

## 3. File Uploads (`@app.upload`)

Browser files selected via `pf.browser.files.pick(...)` or drag-and-drop upload over HTTP `POST /_pyfront/upload`:

```python
import pyfront as pf

app = pf.App(title="Upload Example")


@app.upload
async def handle_upload(
    filename: str,
    content: bytes,
    sha256: str,
    session: pf.Session,
) -> dict[str, object]:
    uploaded = list(session.data.get("uploads", []))
    uploaded.append({"filename": filename, "size": len(content), "sha256": sha256})
    session.data["uploads"] = uploaded
    return {"ok": True, "filename": filename, "bytes": len(content), "sha256": sha256}
```

## 4. Sessions (`Session` & `SessionStore`)

Every browser session has an isolated `pf.Session` (`session.id`, `session.data`) injected automatically when a server handler declares a `session` parameter.

> **Multi-Worker Warning**
> PyFront's default `InMemorySessionStore` stores session state in process memory (**single-process only**). If running multiple Uvicorn workers or horizontal replicas, supply a shared backing store implementing the `SessionStore` protocol via `app.build_asgi(session_store=...)` (or configure sticky sessions).

## 5. Built-In HTTP / WebSocket Endpoints

| Route | Purpose |
|---|---|
| `/` (or registered `@app.page` paths) | Serves the immediate HTML/CSS shell (`#pf-shell-loader`) |
| `WS /_pyfront/rpc` | Authenticated, Origin-checked versioned JSON WebSocket RPC |
| `POST /_pyfront/upload` | Size-bounded multipart/binary file upload endpoint |
| `/_pyfront/client/bundle.json` | AST-validated browser Python source bundle |
| `/_pyfront/bridge/*` | Packaged minimal JS/CSS bridge (`main.js`, `worker.js`, `canvas.js`, `svg.js`, `anim.js`, `graphics3d.js`, `styles.css`) |
| `/_pyfront/pyodide/*` | Self-hosted Pyodide `314.0.8` files |
| `/_pyfront/three/*` | Optional self-hosted Three.js `0.187.0` files (for 3D views) |
| `/_pyfront/packages/*` | Cached verified browser `.whl` packages from `pyfront deps fetch` |
| `/_pyfront/assets/*` & `/assets/*` | Static project assets (`assets_dir` or `./assets`) with canonical path containment |

## 6. Deployment & SSR Limitation

Run behind Uvicorn in production:

```bash
uvicorn app:app.asgi_app --host 0.0.0.0 --port 8000
```

Place TLS termination in front (Caddy, Nginx, or cloud load balancer) forwarding WebSocket upgrade headers (`Upgrade`, `Connection`) and preserving `Origin` headers for `/_pyfront/rpc`.

> **SSR / SSG Not Yet Implemented:** `0.1.0a0` serves an SPA shell (`#pf-shell-loader`) and hydrates in browser Pyodide; full server-side HTML rendering (SSR), static site generation (SSG), and automatic `sitemap.xml`/`robots.txt` generation are planned for a later milestone ([Roadmap](Roadmap)).
