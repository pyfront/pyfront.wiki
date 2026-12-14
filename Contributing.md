# Contributing

Thank you for contributing to PyFront (`0.1.0a0` Alpha). Original PyFront code is licensed under **Apache License 2.0** ([LICENSE](https://github.com/pyfront/pyfront/blob/main/LICENSE)); pull requests are accepted under Apache License 2.0 Section 5, and contributors are expected to follow the [Code of Conduct](https://github.com/pyfront/pyfront/blob/main/CODE_OF_CONDUCT.md).

## 1. Development Environment Setup

```bash
git clone https://github.com/pyfront/pyfront.git
cd pyfront
uv sync --locked
uv run pyfront runtime fetch
uv run pyfront runtime fetch --three
uv run playwright install chromium
```

Node.js (`20+`) and `npm` are only needed when working on the archived legacy Phase 1 SolidJS codebase under `packages/frontend/`.

## 2. Checks Before Opening a Pull Request

```bash
uv run ruff check packages tests examples
uv run pyright
uv run pyfront runtime verify --three
uv run pytest -v -m "not browser and not runtime_assets and not online"
uv run pytest -v
```

*(Online Pyodide CDN tests marked `@pytest.mark.online` skip automatically unless `PYFRONT_RUN_ONLINE_PACKAGE_TEST=1` is set.)*

## 3. Architectural Non-Negotiables

When implementing features or fixes, adhere to [`docs/architecture/ownership-contract.md`](https://github.com/pyfront/pyfront/blob/main/docs/architecture/ownership-contract.md):

1. **PyFront Owns Public Python APIs:** Do not expose React, SolidJS, or raw Three.js objects as developer-facing APIs. Keep JS limited to the minimal internal bridge.
2. **Preserve Client/Server Isolation:** Never weaken `collect_client_bundle()` or AST checks, and never expose server secrets, OS tools, or backend DB code in browser bundles.
3. **Zero Per-Frame Worker IPC:** Continuous browser animations (`Animation`, `Animation3D`) and camera controls (`OrbitControls`) must execute in browser `requestAnimationFrame`.
4. **Offline & Checksum-Verified Assets:** Never add hard runtime CDN dependencies; verify external archives via pinned SHA-256/SHA-512 hashes and document upstream licenses in [THIRD_PARTY_NOTICES.md](https://github.com/pyfront/pyfront/blob/main/THIRD_PARTY_NOTICES.md).
5. **Honest Documentation:** Document verified measurements with exact test conditions and do not claim untested OS/browser platforms as verified.

## 4. Reporting Issues & Security

- **Bugs & Features:** Use the issue templates in `.github/ISSUE_TEMPLATE/` on GitHub.
- **Security Vulnerabilities:** Do **not** open public issues; follow [SECURITY.md](https://github.com/pyfront/pyfront/blob/main/SECURITY.md).

See [`CONTRIBUTING.md`](https://github.com/pyfront/pyfront/blob/main/CONTRIBUTING.md) and [`PULL_REQUEST_TEMPLATE`](https://github.com/pyfront/pyfront/blob/main/.github/pull_request_template.md) for the full PR checklist.
