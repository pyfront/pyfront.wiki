# Quickstart

In this guide you will create and run a Python-native PyFront application with:
- Instant browser-local reactivity (`0` backend network requests on local clicks)
- Explicit server-side CPython execution via `@app.server` over WebSocket RPC
- Static client/server boundary verification via `pyfront check`

Make sure you have completed [Installation](Installation) and run `pyfront runtime fetch`.

## Option A: Scaffold with `pyfront create`

The fastest way to start a structured project is:

```bash
pyfront create my-first-app --template minimal
cd my-first-app
pyfront check app:app
pyfront dev app:app
```

Open `http://127.0.0.1:8000` in your browser.

`pyfront create` generates:
- `app.py` — ASGI host + `@app.server` handlers
- `client/main.py` — Browser-executed Python UI
- `pyfront.toml` — Runtime and dependency configuration
- `pyproject.toml`, `README.md`, `.gitignore`, and `assets/`

## Option B: Single-File Full-Stack App

Create `app.py` in an empty directory:

```python
import os
import sys
import pyfront as pf

app = pf.App(title="PyFront Quickstart", debug=True)


@app.server("save_greeting")
async def save_greeting(name: str, count: int, session: pf.Session) -> dict[str, object]:
    clean = name.strip()
    if len(clean) < 2:
        raise ValueError("Name must be at least 2 characters.")
    visits = int(session.data.get("visits", 0)) + 1
    session.data["visits"] = visits
    return {
        "message": f"Hello {clean}! Backend CPython recorded count={count} (visit #{visits}).",
        "backend_platform": sys.platform,
        "backend_pid": os.getpid(),
    }


@app.page("/")
def home() -> pf.VNode:
    count = pf.state(0)
    name = pf.state("")
    double = pf.computed(lambda: count.value * 2)
    server_msg = pf.state("Click 'Call Server RPC' to invoke @app.server.")
    error_msg = pf.state("")

    def increment(_ev: pf.DOMEvent) -> None:
        count.set(count.value + 1)

    async def call_backend(_ev: pf.DOMEvent) -> None:
        error_msg.set("")
        try:
            res = await pf.rpc("save_greeting", name=name.value, count=count.value)
            server_msg.set(f"{res['message']} [pid={res['backend_pid']}]")
        except pf.PyFrontServerError as exc:
            error_msg.set(f"Server validation error: {exc.message}")
        except pf.PyFrontRPCError as exc:
            error_msg.set(f"Transport error: {exc}")

    return pf.Page(
        pf.Container(
            pf.Column(
                pf.Heading("PyFront Quickstart", level=1),
                pf.Text("Running frontend Python inside: ", sys.platform, as_="code"),
                pf.Card(
                    pf.Column(
                        pf.Text(lambda: f"Local counter: {count.value} (double={double.value})"),
                        pf.Row(
                            pf.Button("Increment (+1)", on_click=increment),
                            pf.Button(
                                "Reset",
                                variant="secondary",
                                on_click=lambda _ev: count.set(0),
                            ),
                            gap="sm",
                        ),
                        gap="md",
                    )
                ),
                pf.Card(
                    pf.Column(
                        pf.Input(
                            label="Your Name",
                            placeholder="Enter at least 2 characters...",
                            value=name,
                            on_input=lambda ev: name.set(str(ev.value or "")),
                        ),
                        pf.Button("Call Server RPC", on_click=call_backend),
                        pf.Text(server_msg),
                        pf.Show(
                            pf.Alert(error_msg, variant="danger"),
                            when=lambda: bool(error_msg.value),
                        ),
                        gap="md",
                    )
                ),
                gap="lg",
            ),
            max_width="760px",
        )
    )


if __name__ == "__main__":
    app.run()
```

### Validate and Run

Always pass `module:attribute` (such as `app:app`, **not** `app.py`) to `pyfront dev`:

```bash
pyfront check app:app
pyfront dev app:app
```

Expected behavior when visiting `http://127.0.0.1:8000`:
1. The immediate HTML/CSS shell (`#pf-shell-loader`) renders right away while the Pyodide Web Worker boots.
2. `sys.platform` in the UI displays `emscripten`, proving the frontend executes inside WebAssembly Python.
3. Clicking **Increment (+1)** updates both the counter and `double` immediately in the browser with **zero backend requests**.
4. Clicking **Call Server RPC** validates on CPython, updates per-session `session.data["visits"]`, and returns the backend process ID (`os.getpid()`).
5. Subsequent reloads restore the warm cached `PF_SNAP_V1` IndexedDB snapshot if `snapshot_cache=True` (the default).

## Next Steps

- Understand how single-file extraction vs split client bundles work in [Architecture](Architecture).
- Build multipage apps with layouts and guards in [Routing and Lifecycle](Routing-and-Lifecycle).
- Explore forms, tables, and overlays in [Components](Components).
