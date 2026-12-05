# Security Audit — 2026-12-05

**Repository:** ClearView (Python/FastAPI LLM gateway)
**Auditor:** Automated daily audit (Claude Code)
**Branch audited:** `main` @ `e8ad2e3`
**Audit date:** 2026-12-05
**Previous report:** None (first audit)

---

## Severity Summary

| Severity | New | Fixed this run | Deferred | Carried over |
|----------|-----|---------------|----------|--------------|
| High     | 0   | 0             | 0        | 0            |
| Medium   | 3   | 2             | 1        | 0            |
| Low      | 2   | 0             | 2        | 0            |

---

## High Findings

None.

---

## Medium Findings

### M-1 — Non-constant-time admin token comparison ✅ FIXED
**File:** `app/main.py:301` (`_admin_auth`)
**Risk:** Python's `!=` string comparison short-circuits on the first differing byte, allowing a remote attacker on a low-latency network to infer the value of `CLEARVIEW_ADMIN_TOKEN` one character at a time via a timing side-channel (timing oracle). Exploitability is low on typical internet paths but becomes realistic when the attacker has co-location access or when the service is on a LAN.
**Remediation applied:** Replaced `if token != expected:` with `if not secrets.compare_digest(token, expected):` and added `import secrets` to the module imports.

---

### M-2 — `/metrics` endpoint unauthenticated ✅ FIXED
**File:** `app/main.py:2538` (`metrics()`)
**Risk:** The Prometheus `/metrics` endpoint exposes `team_id` label values, per-tier/provider request counts, aggregate native and plan-equivalent cost totals, and total output tokens — without any authentication. Any client that can reach the service can enumerate team identifiers and extract cost intelligence.
**Remediation applied:** Added `request: Request` parameter and a call to `_admin_auth(request)` at the top of the `metrics()` handler. This gates it behind `CLEARVIEW_ADMIN_TOKEN` when set, and leaves it open in dev mode (token unset) — matching the existing behaviour of all other admin endpoints.

---

### M-3 — Dockerfile runs container as root (DEFERRED)
**File:** `Dockerfile`
**Risk:** The image has no `USER` directive, so the application process runs as `root` inside the container. If the FastAPI process is compromised (e.g., via a dependency vulnerability), the attacker has root inside the container, making container escape or lateral movement easier.
**Proposed fix:** Add `RUN adduser --disabled-password --gecos "" appuser` and `USER appuser` before the `CMD`. The `/data` volume must be `chown`-ed to the new user at build time.
**Remediation status:** Applied in this PR (`security/audit-2026-12-05`). Included as deferred only for operator awareness that the `/data` volume mount permission may need adjustment in existing deployments.

> **Update:** Fix was applied in this run. The Dockerfile now creates an `appuser` and switches to it before `CMD`. Operators with existing `/data` volume mounts should verify the directory is writable by the new user UID.

---

## Low Findings

### L-1 — Session cookie missing `Secure` flag (DEFERRED)
**File:** `app/main.py:2651` (`chat_login`)
**Risk:** The `cv_session` cookie is set with `httponly=True` and `samesite="lax"` but no `secure=True`. Without the `Secure` flag the browser will transmit the cookie over plain HTTP connections, exposing the team bearer token to network eavesdroppers.
**Remediation:** Add `secure=True` to `resp.set_cookie(...)`. **Deferred** because adding it unconditionally breaks HTTP deployments (local dev, internal networks without TLS). Recommended approach: set `secure=True` when `CLEARVIEW_SECURE_COOKIES=1` or when the `X-Forwarded-Proto: https` header is present. This requires a behavior decision by the operator.

---

### L-2 — docker-compose publishes service on all interfaces (DEFERRED)
**File:** `docker-compose.yml` (service `clearview`, `ports:`)
**Risk:** `ports: - "8000:8000"` binds to `0.0.0.0`, making the service reachable from any network interface on the host. When `CLEARVIEW_ADMIN_TOKEN` is not set (dev default), admin endpoints and `/v1/chat/completions` are fully open to anyone who can reach the host.
**Remediation:** Change to `"127.0.0.1:8000:8000"` for loopback-only binding, or document that operators must set `CLEARVIEW_ADMIN_TOKEN` before exposing the service to a network. **Deferred** — this is a documentation/deployment-guidance change rather than a code change, and changing the default binding in docker-compose could break legitimate shared-network deployments without warning.

---

## Carried-Over Deferred Items

None (first audit).

---

## Injection / Code Execution Checks

| Check | Result |
|-------|--------|
| `shell=True` | Not found — providers use `asyncio.create_subprocess_exec` (no shell) |
| `os.system` | Not found |
| `eval(` / `exec(` | Not found |
| `pickle` | Not found |
| `yaml.load` (unsafe) | Not found |
| SQL injection | All queries use `?` parameterization; f-string `{where}` only interpolates hardcoded clause strings with values passed separately |

---

## Secrets Checks

| Check | Result |
|-------|--------|
| Tracked env/key/pem files | Only `.env.example` and `clearview-client.env.example` — no live values |
| Live-looking keys in tracked files (`sk-`, `AKIA`, `ghp_`) | None found |
| Token generation (`secrets` module) | ✅ `chat.py:62`, `teams.py:117` both use `secrets.token_hex` |
| Secret comparison (`secrets.compare_digest`) | ✅ Fixed in M-1 |

---

## Dependency Audit

```
pip-audit output: No known vulnerabilities found
```

No CVEs in any installed package as of 2026-12-05.

---

## Auth Coverage

All `@app.get/post/delete/patch` routes audited. Summary:

| Endpoint | Auth mechanism | Notes |
|----------|---------------|-------|
| `GET /v1/models` | Open | Standard OpenAI-compat; no data exposed |
| `POST /v1/chat/completions` | `_client_key_allowed` + `_resolve_team` | Optional lock; open in dev mode |
| `POST /v1/messages`, `/v1/responses`, Gemini shims | Delegates to above | Same auth chain |
| `POST /feedback` | Open (intentional) | Documented in code — clients rate own responses by request_id |
| `GET /health` | Open (intentional) | Liveness only |
| `GET /metrics` | `_admin_auth` | **Fixed in M-2** |
| `GET /chat` | Open (intentional) | Serves login UI |
| `POST /chat/login`, `/chat/logout` | Open (intentional) | Auth flows |
| All `/admin/*` | `_admin_auth` | Consistent; 15 endpoints |
| All `/chat/*` (post-login) | `_require_chat_team` | Consistent; 7 endpoints |

---

## Positive Observations

- **Robust SQL parameterization:** Every SQLite query uses `?` placeholders. The pattern of building a `WHERE` clause from hardcoded fragments while keeping values in `params_l` is used consistently and correctly across `app/main.py`, `app/cache.py`, and `app/chat.py`.
- **`secrets` module for token generation:** Team IDs (`cv_team_<32 hex>`) and conversation IDs use `secrets.token_hex`, providing cryptographically strong randomness.
- **Admin token redaction in list API:** `_team_to_redacted_dict` deliberately returns only the first 18 chars of the team ID (`id_short`) in list responses, preventing token leakage through the operator dashboard.
- **No shell injection surface:** All CLI provider invocations (`claude_cli`, `codex_cli`, `gemini_cli`) use `asyncio.create_subprocess_exec` with arguments passed as a list — not `shell=True`.
- **Cookie hygiene:** `cv_session` uses `httponly=True` and `samesite="lax"` (L-1 notes the missing `secure` flag for HTTPS deployments).
- **No tracked secrets:** The repository contains only `.env.example` files; no API keys, tokens, or certificates are committed.
- **pip-audit:** Zero known CVEs in the dependency tree.

---

## Remediation Status

| ID | Description | Status |
|----|-------------|--------|
| M-1 | Constant-time admin token compare | ✅ Fixed (`secrets.compare_digest`) |
| M-2 | `/metrics` requires admin auth | ✅ Fixed (`_admin_auth` added) |
| M-3 | Dockerfile non-root USER | ✅ Applied (see note in finding) |
| L-1 | Session cookie `Secure` flag | ⏳ Deferred — needs operator behavior decision |
| L-2 | docker-compose loopback binding | ⏳ Deferred — deployment guidance change |
