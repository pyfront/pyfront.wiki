# Routing and Lifecycle

PyFront provides a client-side Single-Page Application (SPA) router (`packages/python/pyfront/browser_runtime/client/router.py`) synchronized with the browser History API, alongside reactive component lifecycle hooks.

## 1. Router Setup & Navigation

Define routes using `pf.Router(...)` and render the active match by calling `router()` inside your root component:

```python
import pyfront as pf


def app_layout() -> pf.VNode:
    return pf.Column(
        pf.Row(
            pf.Link("Dashboard", to="/"),
            pf.Link("Users", to="/users"),
            pf.Link("User #1", to="/users/1"),
            gap="md",
        ),
        pf.Outlet(),
        gap="lg",
    )


def dashboard_page() -> pf.VNode:
    return pf.Heading("Dashboard Overview", level=2)


def users_page() -> pf.VNode:
    return pf.Text("All workspace users")


def user_detail_page(user_id: int) -> pf.VNode:
    return pf.Text(f"Inspecting User #{user_id}")


def not_found_page(path: str) -> pf.VNode:
    return pf.Card(
        pf.Column(
            pf.Heading("404 — Route Not Found", level=2),
            pf.Text(f"No route matched {path!r}."),
            pf.Link("Go Home", to="/"),
            gap="sm",
        )
    )


router = pf.Router(layout=app_layout, not_found=not_found_page)
router.add_route("/", dashboard_page, name="dashboard")
router.add_route("/users", users_page, name="users")
router.add_route("/users/{user_id:int}", user_detail_page, name="user_detail")


def home() -> pf.VNode:
    return pf.Page(router())
```

You can also register routes with decorators (`@router.route("/path")` or `@router.page("/path")`), or pass standalone `pf.route(path, handler, layout=..., guard=...)` instances into `pf.Router([...])`.

## 2. Typed Path Parameters & Query Params

Route patterns use curly-brace parameter syntax: `{name}` or `{name:converter}`.

| Converter | Pattern | Converted Python Type |
|---|---|---|
| `str` (default) | `{slug}` | `str` (single path segment) |
| `int` | `{user_id:int}` | `int` |
| `float` | `{score:float}` | `float` |
| `path` | `{rest:path}` | `str` (multi-segment tail) |

Route handlers can accept:
- Named path parameters (`def user_detail(user_id: int)`)
- Special injected names: `match` (`RouteMatch`), `params` (`dict[str, Any]`), or `query` (`dict[str, str]`)
- Zero arguments, reading context hooks inside the component:
  - `pf.use_params()` -> reactive parameter dictionary (`dict[str, Any]`)
  - `pf.use_search_params()` -> parsed query string dictionary
  - `pf.use_route()` -> active `RouteMatch | None`

Programmatic navigation works from any Python handler via `pf.navigate("/users/42", replace=False)`.

## 3. Nested Route Groups & Persistent Layouts

Use `pf.Outlet()` inside a layout function to keep the outer shell (navigation bar, sidebar, context providers) mounted while child routes swap cleanly:

```python
import pyfront as pf

router = pf.Router()
admin = router.group("/admin", layout=lambda: pf.Column(pf.Text("Admin Area"), pf.Outlet()))


@admin.route("/audit")
def audit_logs() -> pf.VNode:
    return pf.Text("Audit events")
```

## 4. Route Guards

Guards run before a route renders and accept zero args `()` or `match: pf.RouteMatch`:
- Return `True` or `None` -> allow navigation
- Return `"/login"` (any `str` path) -> redirect to that route
- Return `False` -> block navigation

```python
import pyfront as pf


def require_auth(match: pf.RouteMatch) -> str | bool:
    if not pf.browser.session_storage.get("auth_user"):
        return f"/login?next={match.path}"
    return True
```

## 5. Component Lifecycle (`on_mount`, `on_cleanup`, `Scope`)

Every mounted component and route view runs inside a `Scope`. When a `Show` branch hides, a route navigates away, or a `For` item is removed, PyFront automatically disposes that `Scope` and runs cleanups in reverse registration order:

- `pf.on_mount(fn)` — Runs after the component's VDOM nodes mount on the main thread (may return a cleanup function or call `on_cleanup`).
- `pf.on_cleanup(fn)` — Registers explicit teardown logic (effects, `pf.browser.set_interval`, and DOM observers registered inside the component also clean up automatically).

See [examples/multipage-app](https://github.com/pyfront/pyfront/tree/main/examples/multipage-app) for a complete modular example using layouts, auth guards, `use_query`, and modals.
