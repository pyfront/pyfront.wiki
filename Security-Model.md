# Security Model

PyFront runs untrusted user browsers alongside a CPython backend, so client isolation, safe rendering, runtime integrity verification, and RPC transport boundaries are treated as core invariants.

## 1. Client Bundle Visibility & AST Guardrail

> **Important Distinction**
> The browser **must download and execute** all client Python files (`/_pyfront/client/bundle.json`). Therefore, **client source code is readable by end users in browser DevTools.**
> PyFront's AST boundary validator (`validate_client_source`, `collect_client_bundle`, `extract_single_file_client_bundle`) is a **development guardrail**, not secret obfuscation or a sandbox.

- **Blocked in browser Python (`DEFAULT_FORBIDDEN_MODULES`):** `sqlite3`, `psycopg`, `psycopg2`, `asyncpg`, `pymysql`, `MySQLdb`, `sqlalchemy`, `pymongo`, `redis`, `boto3`, `botocore`, `starlette`, `fastapi`, `uvicorn`, `anyio`, `subprocess`, `multiprocessing`, `ctypes`, `socket`, `ssl`, `dotenv`, `python_dotenv`, `pyfront.server`, `pyfront.cli`, and internal server modules.
- **Keep secrets strictly on the server:** Database credentials, API keys, `.env` values, proprietary algorithms, and authorization checks belong exclusively inside `@app.server` / `@app.upload` or unreferenced server-only Python modules.

## 2. WebSocket RPC, Uploads & Sessions

- **Origin Validation:** `/_pyfront/rpc` validates request `Origin` headers (configurable via `App(allowed_origins=[...])`).
- **Payload & Upload Bounds:** Requests enforce `max_ws_bytes` (default `1,048,576` bytes) and `max_upload_bytes` (default `10,485,760` bytes).
- **Explicit Handler Exposure:** Only functions explicitly decorated with `@app.server` or `@app.upload` are callable over the wire—PyFront never exposes arbitrary CPython `eval`/`pickle` endpoints or lets the browser supply server code.
- **Sanitized Error Responses:** When `debug=False` (recommended in production), unhandled server exceptions return sanitized error codes (`PyFrontServerError`) without leaking server stack traces or internal file paths to end users.
- **Session Isolation:** Each client receives a cryptographically random `Session` ID with configurable `session_ttl_seconds` (default `1800.0`). Default `InMemorySessionStore` is single-process only; provide a `SessionStore` implementation for distributed deployments.

## 3. Content Security Policy (CSP) & Safe Rendering

- **Default Headers:** Responses include `script-src 'self' 'wasm-unsafe-eval'`, `worker-src 'self'`, `object-src 'none'`, `base-uri 'self'`, and `X-Content-Type-Options: nosniff`.
- **No Default HTML Injection:** `VNode` text rendering sets `textContent` safely rather than executing arbitrary HTML strings.
- **SVG Input Sanitization:** `pyfront.svg.import_svg` and `validate_svg_path_d` strip `<script>`, `<!DOCTYPE`, `<!ENTITY`, inline `on*` JS event attributes, and `javascript:` URIs.

## 4. Static Assets, Archive Extraction & Runtime Checksums

- **Static Asset Path Containment:** `/assets/` and `/_pyfront/assets/` enforce canonical path containment (`is_relative_to`), extension allowlists, and dotfile / `..` rejection.
- **Runtime & Wheel Integrity:** Both **Pyodide `314.0.8`** (`pyodide-lock.json` / manifest) and **Three.js `0.187.0`** (`dist.integrity` SHA-512 + pinned SHA-256) are verified during fetch and with `pyfront runtime verify --three`. Client `.whl` downloads verify against pinned SHA-256 hashes in `pyfront.lock.json`.
- **Archive Traversal Hardening:** `_safe_tar_extract_target` (`packages/python/pyfront/browser_runtime/assets.py`) guards against POSIX/Windows absolute paths, `..` traversal, Windows drive prefixes, backslashes, NUL bytes, and symlink escapes before extraction.

## 5. Production Checklist & Reporting Vulnerabilities

1. Keep `debug=False` in production (`debug=True` surfaces `#pf-runtime-banner` tracebacks in the browser).
2. Configure `allowed_origins` explicitly when hosting behind reverse proxies or custom domains.
3. Run `pyfront check app:app` and `pyfront doctor` in CI.
4. Report suspected vulnerabilities privately following [SECURITY.md](https://github.com/pyfront/pyfront/blob/main/SECURITY.md) rather than opening a public GitHub issue.
