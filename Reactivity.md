# Reactivity

PyFront implements its own fine-grained Python reactive engine (`packages/python/pyfront/browser_runtime/client/reactive.py`), executing inside the Pyodide Web Worker. Updates track exact dependencies at read time and send targeted VDOM patches to the main thread.

## 1. Core Primitives

| Primitive | Constructor | Role |
|---|---|---|
| `State[T]` | `pf.state(initial, name=None)` | Mutable reactive signal; reading `.value` tracks the active computation |
| `Computed[T]` | `pf.computed(fn)` | Lazy memoized derivation that updates when its tracked sources change |
| `Effect` | `pf.effect(fn)` | Side-effect computation that re-runs when dependencies change; auto-disposes in its `Scope` |
| `batch()` | `with pf.batch(): ...` | Coalesces multiple `.set(...)` calls into a single flush |
| `Scope` | `pf.Scope(parent=None)` | Tracks nested effects, context providers, and `on_cleanup` callbacks |

### Working with `State`

```python
import pyfront as pf

count = pf.state(0, name="count")
flag = pf.state(False, name="flag")

# Read WITH dependency tracking:
current = count.value

# Read WITHOUT subscribing the current computation:
untracked = count.peek()

# Update:
count.set(5)
count.value += 1
flag.toggle()  # flips bool state
```

### Derived State (`computed`) & Side Effects (`effect`)

```python
import pyfront as pf


def build_counter_panel() -> pf.VNode:
    count = pf.state(1)
    step = pf.state(2)
    doubled = pf.computed(lambda: count.value * step.value)

    pf.effect(lambda: pf.browser.storage.set("last_doubled", str(doubled.value)))

    def bump_both(_ev: pf.DOMEvent) -> None:
        with pf.batch():
            count.set(count.value + 1)
            step.set(step.value + 1)

    return pf.Column(
        pf.Text(lambda: f"Count={count.value}, Step={step.value}, Result={doubled.value}"),
        pf.Button("Bump Both Atomically", on_click=bump_both),
        gap="sm",
    )
```

Passing a `State`, `Computed`, or zero-arg `lambda` to component props or `pf.Text(...)` creates a fine-grained reactive binding—PyFront updates only that DOM text node or attribute when dependencies change.

## 2. Shared State via `Context` & `Provider`

Avoid prop-drilling across deep component trees with `create_context`, `Provider`, and `use_context`:

```python
import pyfront as pf

USER_CTX: pf.Context[pf.State[str]] = pf.create_context(pf.state("Guest"), name="user")


@pf.component
def HeaderBar() -> pf.VNode:
    user_state = pf.use_context(USER_CTX)
    return pf.Text(lambda: f"Signed in as: {user_state.value}")


def app_shell() -> pf.VNode:
    active_user = pf.state("Ada")
    return pf.Provider(
        USER_CTX,
        pf.Column(HeaderBar(), gap="md"),
        value=active_user,
    )
```

When multiple children are passed to `Provider(ctx, child1, child2, value=...)`, keyword `value=` binds the value scoped to that subtree's `Scope`.

## 3. Data Fetching & Caching (`use_query`)

`use_query` provides TTL-cached async fetching tied to `@app.server` RPCs (or any async Python fetcher) with automatic reactive state tracking:

- `query.data.value` — Latest resolved payload (`None` before first load)
- `query.loading.value` — `True` while an initial/active request is in flight
- `query.error.value` — Error message if the fetch failed
- `query.refetch()` — Force re-execution
- `pf.invalidate_query(key_prefix)` / `pf.clear_query_cache()` — Invalidate cached entries after mutations

```python
import pyfront as pf


@pf.component
def UserSummary(user_id: int) -> pf.VNode:
    q = pf.use_query(
        key=lambda: f"user:{user_id}",
        fetcher=lambda: pf.rpc("get_user", user_id=user_id),
        ttl=15.0,
    )
    return pf.Show(
        pf.Text(lambda: str((q.data.value or {}).get("user", {}).get("name", ""))),
        when=lambda: not q.loading.value and q.data.value is not None,
        fallback=pf.Spinner(),
    )
```
