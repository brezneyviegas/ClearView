# Security Audit — 2026-12-01

**Repository:** ClearView (Python/FastAPI LLM gateway)
**Audited commit:** `e8ad2e3` (branch: `main`)
**Audit branch:** `security/audit-2026-12-01`
**Auditor:** Automated daily audit (Claude Sonnet 4.6)
**Prior reports:** None (first audit)

---

## Severity Summary

| Severity | New Findings | Fixed in this run | Deferred |
|----------|-------------|-------------------|----------|
| High     | 1           | 1                 | 0        |
| Medium   | 4           | 1                 | 3        |
| Low      | 1           | 0                 | 1        |

---

## High Findings

### H-1 — Non-constant-time admin token comparison — **FIXED**

| Field | Value |
|-------|-------|
| File | `app/main.py:299` |
| Risk | Timing side-channel allows an attacker to brute-force `CLEARVIEW_ADMIN_TOKEN` one character at a time by measuring response latency differences. |
| Remediation | Replaced `token != expected` with `secrets.compare_digest(token, expected)`. Added `import secrets` to the module imports. |
| Status | Fixed — 359/359 tests pass. |

---

## Medium Findings

### M-1 — Dockerfile runs as root — **FIXED**

| Field | Value |
|-------|-------|
| File | `Dockerfile` |
| Risk | The container process runs as UID 0. Any path traversal, deserialization flaw, or code injection in the app gives the attacker full container root, simplifying container-escape attempts and violating principle of least privilege. |
| Remediation | Added `RUN useradd -r -s /bin/false appuser && mkdir -p /data && chown appuser /data` and `USER appuser` before `CMD`. |
| Status | Fixed. |

### M-2 — pip / setuptools CVEs in Docker image — **FIXED**

| Field | Value |
|-------|-------|
| File | `Dockerfile` |
| Risk | pip 24.0 carries 6 known CVEs (PYSEC-2026-1795/1796/196/2875/2876/3721; fix: 26.3). setuptools 79.0.1 carries 2 CVEs (PYSEC-2026-3447, GHSA-xmj3-9gf7-h52w; fix: 84.1.0). |
| Remediation | Added `pip install --upgrade pip setuptools` to the `RUN` layer before the application install. |
| Status | Fixed in Dockerfile. pip-audit findings will not reappear once the image is rebuilt. |

### M-3 — `/metrics` endpoint unauthenticated — **DEFERRED**

| Field | Value |
|-------|-------|
| File | `app/main.py:2538` (`GET /metrics`) |
| Risk | Prometheus metrics expose provider names, team IDs, cost totals, and tier routing data with no authentication gate. Any network peer can enumerate team IDs and usage patterns, undermining tenant isolation. |
| Proposed design | Add an optional `CLEARVIEW_METRICS_TOKEN` env var, checked by a new `_metrics_auth()` helper (same pattern as `_admin_auth`), and document it in the README. When unset, behaviour is unchanged (open), so existing Prometheus scrapers without auth configuration are not broken. |
| Status | Deferred — requires a documentation + configuration design decision. |

### M-4 — docker-compose publishes port on all interfaces — **DEFERRED**

| Field | Value |
|-------|-------|
| File | `docker-compose.yml:8` (`"8000:8000"`) |
| Risk | Port 8000 binds to `0.0.0.0` on the Docker host, exposing the gateway to any host-network peer. For local development this is usually fine, but in a shared/cloud environment it leaks the gateway to the LAN. |
| Proposed design | Change to `"127.0.0.1:8000:8000"` for the default single-host case, and document how to widen it for production deployments (reverse proxy, explicit bind). This is an operator-configuration decision. |
| Status | Deferred — operator decision required. |

---

## Low Findings

### L-1 — `cv_session` cookie missing `secure` flag — **DEFERRED**

| Field | Value |
|-------|-------|
| File | `app/main.py:2651` (`/chat/login`) |
| Risk | The `cv_session` cookie is set without `secure=True`, so browsers will transmit it over plain HTTP. If the deployment is HTTP-only (e.g. local dev), this is intentional; for any HTTPS deployment the token is exposed to network eavesdroppers. |
| Proposed design | Add `secure=True` conditional on a new `CLEARVIEW_COOKIE_SECURE` env var (default `0`). Operators running behind HTTPS set it to `1`. Avoids breaking plain HTTP local development. |
| Status | Deferred — requires HTTPS deployment consideration. |

---

## Minimum Sweep Results

| Check | Result |
|-------|--------|
| All `@app.get/post/delete` routes have auth gate or documented reason to be open | **Pass** — `/v1/*` are intentionally open (IDE client traffic, optionally gated by `CLEARVIEW_CLIENT_KEYS`); `/health`, `/metrics`, `/feedback` are intentionally open (see M-3 for metrics); all `/admin/*` and `/chat/*` routes call `_admin_auth` or `_require_chat_team`. |
| `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, unsafe `yaml.load` | **Pass** — no hits. Subprocess calls use `asyncio.create_subprocess_exec` (no shell). User input is passed via stdin, not argv. |
| SQL parameterized (no f-string/concat interpolating user input) | **Pass** — f-strings in `admin_timeseries`, `admin_calls_detail`, `admin_routing_quality`, etc. only interpolate pre-built `WHERE` clause fragments containing `?` placeholders; actual user values (`session`, `team`) go through `tuple(params)`. |
| No tracked secrets (`.env`/`.key`/`.pem` files, live-looking keys) | **Pass** — `git ls-files` shows no env/key/pem files. No `sk-`, `AKIA`, or `ghp_` patterns in tracked files. |
| Secret comparisons use `secrets.compare_digest` | **Fixed** — H-1 above. Token generation already uses `secrets.token_hex`. |
| Dockerfile non-root `USER` | **Fixed** — M-1 above. |
| docker-compose does not publish unauthenticated services beyond loopback | **Partial** — M-4 deferred. |
| pip-audit CVE check | **Fixed** — M-2 above (Dockerfile upgraded). pip/setuptools CVEs only; no application-dependency CVEs. |

---

## Positive Observations

- Team tokens are minted with `secrets.token_hex(16)` (cryptographically random, adequate entropy).
- Team lookups use parameterized SQL (`WHERE id = ?`); no string concatenation.
- `cv_session` cookie uses `httponly=True` and `samesite="lax"` — mitigates XSS token theft and CSRF.
- All `/admin/*` endpoints consistently call `_admin_auth` before any data access.
- Subprocess providers (`claude_cli`, `codex_cli`, `gemini_cli`) use `create_subprocess_exec` (no shell) and pass user prompts via stdin, not argv — no shell-injection surface.
- Budget caps enforce team and global spend limits before dispatching upstream calls.
- `/chat` login correctly checks both `enabled` state and token prefix before setting the session cookie.

---

## Deferred Items Carried Forward

| ID | File | Summary |
|----|------|---------|
| M-3 | `app/main.py:2538` | `/metrics` endpoint needs optional auth gate |
| M-4 | `docker-compose.yml:8` | Port binding should default to loopback |
| L-1 | `app/main.py:2651` | `cv_session` cookie missing `secure` flag |
