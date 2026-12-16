# Security Audit — 2026-12-16

**Repository:** ClearView (Python / FastAPI LLM gateway)
**Audited by:** Automated daily security audit routine
**Date:** 2026-12-16
**Branch at audit:** main @ e8ad2e3
**Prior report:** None (first audit)
**pip-audit result:** No known CVEs

---

## Severity Summary

| Severity | New | Fixed this run | Deferred |
|----------|-----|----------------|----------|
| High     | 1   | 1              | 0        |
| Medium   | 3   | 1              | 2        |
| Low      | 1   | 0              | 1        |
| **Total**| **5**| **2**         | **3**    |

---

## High Findings

### H-1 · Dockerfile runs container as root — **FIXED**

| Field | Detail |
|-------|--------|
| **File** | `Dockerfile` (line 20) |
| **Risk** | Container has no `USER` directive; the Python process runs as root (UID 0). A container escape or volume mount bug gives an attacker root access to the host filesystem in typical Docker setups. |
| **Remediation** | Add `RUN useradd -r -u 1000 -g root app` and `USER app` before the `CMD` line. The `/data` volume mount is owned by the Docker volume driver, so a `chown` instruction is not needed for the runtime path (`CLEARVIEW_DB_PATH=/data/clearview.db`). |
| **Status** | **Fixed** — `USER app` added in this PR. |

---

## Medium Findings

### M-1 · `_admin_auth` uses non-constant-time string comparison — **FIXED**

| Field | Detail |
|-------|--------|
| **File** | `app/main.py:303` |
| **Risk** | `if token != expected:` uses Python's short-circuit `!=` operator. On a low-latency local network an attacker can use timing variation to brute-force `CLEARVIEW_ADMIN_TOKEN` one character at a time, turning a credential-guessing attack from exponential to linear cost. This affects all admin endpoints (`/admin/stats`, `/admin/explorer`, `/admin/teams`, `/admin/tune`, etc.). |
| **Remediation** | Replace with `secrets.compare_digest(token, expected)` (constant-time). `secrets` is already imported elsewhere in the package. |
| **Status** | **Fixed** — added `import secrets` to `app/main.py` and replaced the comparison. |

### M-2 · `/metrics` endpoint requires no authentication — **DEFERRED**

| Field | Detail |
|-------|--------|
| **File** | `app/main.py:2538` |
| **Risk** | The Prometheus `/metrics` endpoint is completely open. Its label set includes `team_id` values (team Bearer token prefixes), provider identifiers, and aggregated cost data. Any client that can reach port 8000 can harvest this. Severity is Medium rather than High because the data is aggregated, not raw tokens. |
| **Proposed design** | Add a separate env var `CLEARVIEW_METRICS_TOKEN`; gate `/metrics` with the same `_admin_auth`-style constant-time check. The Prometheus scrape job would supply `Authorization: Bearer <token>`. |
| **Status** | **Deferred** — fixing requires a Prometheus scrape config change which operators must opt in to; a silent default would break existing scrapers. |

### M-3 · Session cookie missing `Secure` flag — **DEFERRED**

| Field | Detail |
|-------|--------|
| **File** | `app/main.py:2651` |
| **Risk** | `set_cookie("cv_session", token, …)` does not pass `secure=True`. The token is sent in plaintext over HTTP, allowing MITM theft on any non-TLS path. The token is a 40-character `cv_team_<hex>` Bearer credential. |
| **Proposed design** | Detect the request scheme from the `X-Forwarded-Proto` header or a new env var `CLEARVIEW_FORCE_HTTPS=1`, and set `secure=True` only when the scheme is HTTPS. This avoids breaking local HTTP dev mode. |
| **Status** | **Deferred** — protocol detection logic needed; silently enabling would break HTTP-only dev deployments. |

---

## Low Findings

### L-1 · `/v1/models` requires no authentication — **Accepted (by design)**

| Field | Detail |
|-------|--------|
| **File** | `app/main.py:364` |
| **Risk** | Returns the full list of configured provider models (e.g. `anthropic/claude-sonnet-4-6`, `openai/gpt-4o`) without any auth. Reveals which LLM backends are active and their tier assignments. |
| **Note** | Intentional: OpenAI-compatible clients (VS Code Copilot, Continue.dev, Cursor) call `GET /v1/models` before every session to populate model pickers. Requiring auth here would break all IDE integrations that use a client key for `/v1/chat/completions` but call `/v1/models` without one. |
| **Status** | **Accepted** — no action. |

---

## Carried-Over Deferred Items

None — this is the first audit.

---

## Positive Observations

- All admin endpoints (`/admin/*`) consistently call `_admin_auth` as the first action; no admin route is inadvertently left open.
- Team token generation uses `secrets.token_hex(16)` (cryptographically random, 128-bit entropy).
- Chat conversation IDs use `secrets.token_hex(8)`.
- No SQL injection: all SQLite queries in `admin_timeseries`, `admin_calls_detail`, `admin_routing_quality`, etc. use `?` placeholders; user-supplied values (`session`, `team`, `window`) are only ever passed as parameterised arguments, never interpolated into query strings.
- No tracked secrets: `git ls-files` returns only `.env.example` and `clearview-client.env.example`; grep for `sk-`, `AKIA`, `ghp_` patterns found nothing in tracked files.
- No unsafe shell invocations: subprocess calls use `asyncio.create_subprocess_exec` (not `shell=True`) in all three CLI provider adapters.
- pip-audit: no known CVEs in any installed dependency.

---

## Remediation Status Summary

| ID | Finding | Status |
|----|---------|--------|
| H-1 | Dockerfile runs as root | Fixed in this PR |
| M-1 | Non-constant-time admin token comparison | Fixed in this PR |
| M-2 | `/metrics` unauthenticated | Deferred — needs scraper config design |
| M-3 | Session cookie no `Secure` flag | Deferred — needs HTTPS detection design |
| L-1 | `/v1/models` unauthenticated | Accepted by design |
