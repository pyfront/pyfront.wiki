# Browser APIs

PyFront exposes typed browser capabilities under `pf.browser` (`packages/python/pyfront/browser_runtime/client/browser.py`) over the internal main-thread JS bridge so application code stays pure Python.

## 1. API Reference (`pf.browser`)

### Storage (`storage` & `session_storage`)
- `pf.browser.storage.get(key, default=None)` / `await pf.browser.storage.get_async(key, default=None)`
- `pf.browser.storage.set(key, value)`
- `pf.browser.storage.remove(key)` / `pf.browser.storage.clear()`
- `pf.browser.session_storage` — Same API backed by `sessionStorage`

### Document & Location
- `pf.browser.document.title` / `pf.browser.document.set_title("New Title")`
- `pf.browser.document.theme` / `pf.browser.document.set_theme("dark" | "light")` / `pf.browser.document.toggle_theme()`
- `pf.browser.location.path` / `.push("/route")` / `.replace("/route")`

### Clipboard, Focus, Window & Timing
- `await pf.browser.clipboard.write_text("copied text")`
- `await pf.browser.clipboard.read_text()` (raises `PermissionError` if browser denies permission)
- `pf.browser.focus(target)` (component `test_id` or element ID)
- `await pf.browser.window_size()` -> `{"width": int, "height": int}`
- `pf.browser.scroll_to(x=0, y=0, behavior="auto" | "smooth")`
- `await pf.browser.sleep(seconds)` — Async non-blocking delay (always prefer over blocking `time.sleep` in client code)
- `cancel = pf.browser.set_timeout(delay_ms, callback)`
- `cancel = pf.browser.set_interval(interval_ms, callback)` (auto-cancels on component unmount)

### Observers (Auto-Cleaned on Unmount)
- `pf.browser.observe_resize(target, lambda dims: ...)` -> receives `{"width": float, "height": float}`
- `pf.browser.observe_intersection(target, lambda info: ..., threshold=0.0)` -> receives `{"is_intersecting": bool, "intersection_ratio": float}`
- `pf.browser.observe_window_resize(callback)`
- `pf.browser.observe_scroll(callback)`
- `pf.browser.on_visibility_change(callback)`

Observers and timers registered inside a component's `Scope` automatically detach when that component unmounts.

## 2. Files, Previews & Multipart Uploads (`pf.browser.files` + `BrowserFile`)

```python
import pyfront as pf


def file_uploader() -> pf.VNode:
    status = pf.state("No file selected")
    preview = pf.state("")

    async def pick_file(_ev: pf.DOMEvent) -> None:
        files = await pf.browser.files.pick(
            multiple=False,
            accept=[".txt", "image/*"],
            max_size_bytes=5 * 1024 * 1024,
        )
        if not files:
            return
        file = files[0]
        raw = await file.read_bytes()  # Zero-copy Transferable ArrayBuffer
        url = await file.preview_url()
        preview.set(url)
        res = await file.upload(
            on_progress=lambda _loaded, _total, pct: status.set(f"Uploading {pct:.0f}%")
        )
        status.set(f"Uploaded {len(raw)} bytes -> sha256={res.get('sha256', '')[:12]}")
        file.revoke_preview(url)

    return pf.Column(
        pf.Button("Pick & Upload File", on_click=pick_file),
        pf.Text(status),
        gap="sm",
    )
```

Also available:
- `pf.browser.files.download_bytes("report.bin", raw_bytes)`
- `pf.browser.files.download_text("notes.txt", "hello world")`
- `pf.browser.files.validate(files, accept=..., max_size_bytes=...)` (works with `on_drop` drag-and-drop `ev.files`)

See [Backend and ASGI](Backend-and-ASGI) for the matching `@app.upload` server handler.
