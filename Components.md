# Components

PyFront provides a declarative Python component system (`VNode`) built directly in `packages/python/pyfront/browser_runtime/client/components.py` and rendered to native DOM elements by the internal bridge.

## 1. Built-in Component Catalog

All components below are exported directly from `pyfront` (`import pyfront as pf`).

### Layout & Structure
- `Page(*children, title=None, ...)` — Root page container.
- `Container(*children, max_width=..., padding=...)` — Centered width-constrained container.
- `Card(*children, variant=..., padding=...)` — Surface card (supports `variant="elevated"` and `on_drop`).
- `Column(*children, gap=..., align=..., justify=...)` — Vertical flex layout.
- `Row(*children, gap=..., align=..., justify=..., wrap=...)` — Horizontal flex layout.
- `Stack(*children, direction="vertical"|"horizontal", gap=...)` — Directional stack.
- `Grid(*children, columns=..., gap=...)` — CSS Grid container.
- `Divider(...)` — Horizontal visual separator.

### Typography & Display
- `Heading(text_or_callable, level=1, ...)` — Semantic heading (`h1`–`h6`).
- `Text(*parts_or_signals, as_="p"|"span"|"code", size=..., muted=...)` — Accepts static strings, `State`/`Computed` instances, or reactive `lambda: ...` callables.
- `Badge(text, variant=...)` — Inline status pill.
- `Alert(message, variant=...)` — Contextual callout banner.
- `Spinner(...)` — Loading indicator.
- `Progress(value=..., max=100, ...)` — Progress bar.
- `Table(columns=..., rows=..., ...)` — Structured tabular display.

### Controls, Inputs & Forms
- `Button(*children, variant="primary"|"secondary"|"ghost"|"danger", disabled=..., on_click=...)` — Supports sync or `async def` handlers (`DOMEvent`).
- `Input(label=..., value=..., placeholder=..., type="text"|"email"|"password"|"number"|"search"|"url"|"range"|"color", error=..., min_value=..., max_value=..., step=..., on_input=..., on_change=...)` — Reactive input field with inline validation error display.
- `Textarea(label=..., value=..., placeholder=..., error=..., on_input=...)` — Multi-line text input.
- `Checkbox(label=..., checked=..., on_change=...)` — Boolean checkbox control.
- `Select(label=..., options=..., value=..., on_change=...)` — Dropdown selector.
- `Switch(label=..., checked=..., on_change=...)` — Toggle switch.
- `Form(*children, on_submit=...)` — Form wrapper preventing default page reload and dispatching Python submit handlers.
- **Validation helpers:** `FormState(initial=..., validators=...)`, `FieldState`, `required(...)`, `min_length(n)`, `email_validator(...)`.

### Flow Control, Navigation & Overlays
- `Show(child, when=..., fallback=None)` — Conditional mount/unmount based on a `State`, `Computed`, or callable predicate.
- `For(each=..., key=..., render=...)` — Keyed list reconciliation preserving DOM identity across reorders and updates.
- `Dynamic(component=...)` — Dynamic component/callable switcher.
- `ErrorBoundary(*children, fallback=...)` — Catches Python render/mount errors inside a subtree and renders a fallback UI instead of crashing the entire page.
- `Navigation`, `Sidebar`, `Tabs`, `Link`, `Router`, `Outlet` — Navigation and multipage layout helpers (see [Routing and Lifecycle](Routing-and-Lifecycle)).
- `Modal(...)` — Accessible modal overlay.
- `ToastContainer()`, `push_toast(...)`, `dismiss_toast(...)` — Imperative toast notifications.
- `Transition(...)`, `MotionPreset` — Declarative CSS/motion transitions (`anim.js`).

### Testing Attribute
Pass `test_id="my-widget"` to built-in components to emit `data-testid="my-widget"` for reliable Playwright tests.

## 2. Custom Components (`@component`) & `CustomElement`

Decorate Python functions with `@pf.component` to build reusable, composable UI blocks with clean local scopes:

```python
import pyfront as pf


@pf.component
def MetricCard(title: str, value: pf.State[int] | pf.Computed[int]) -> pf.VNode:
    return pf.Card(
        pf.Column(
            pf.Text(title, size="sm", muted=True),
            pf.Heading(lambda: str(value.value), level=2),
            gap="xs",
        )
    )
```

For arbitrary HTML tags not covered by built-in widgets, use `pf.CustomElement(tag, *children, **props)` (text nodes are escaped safely by default; arbitrary unsafe HTML execution is never enabled by default).

## 3. Forms & Validation Example

```python
import pyfront as pf


def profile_form() -> pf.VNode:
    form = pf.FormState(
        initial={"email": "", "bio": ""},
        validators={
            "email": [pf.required("Email is required"), pf.email_validator()],
            "bio": [pf.min_length(10, "Bio must be at least 10 characters")],
        },
    )
    status = pf.state("")

    def handle_submit(_ev: pf.DOMEvent) -> None:
        if not form.validate():
            status.set("Please fix validation errors above.")
            return
        values = form.values()
        status.set(f"Saved profile for {values['email']}")

    email_field = form.field("email")
    bio_field = form.field("bio")

    return pf.Form(
        pf.Column(
            pf.Input(
                label="Email",
                type="email",
                value=email_field.value,
                error=email_field.error,
                on_input=lambda ev: form.set_value("email", str(ev.value or "")),
            ),
            pf.Textarea(
                label="Short Bio",
                value=bio_field.value,
                error=bio_field.error,
                on_input=lambda ev: form.set_value("bio", str(ev.value or "")),
            ),
            pf.Button("Save Profile", type="submit"),
            pf.Show(pf.Text(status), when=lambda: bool(status.value)),
            gap="md",
        ),
        on_submit=handle_submit,
    )
```

## 4. Theming (`Theme`)

Configure design tokens with `pf.Theme(...)` passed to `pf.App(theme=...)`, and toggle light/dark mode in browser Python via `pf.browser.document.toggle_theme()` or `pf.browser.document.set_theme("dark")`.
