# ClearView Security Audit — 2026-12-13

**Auditor:** Automated daily audit (Claude Code)
**Branch audited:** `main` (HEAD `e8ad2e3`)
**Audit branch:** `security/audit-2026-12-13`
**Previous report:** None (first audit)

---

## Severity Summary

| Severity | New | Fixed this run | Deferred |
|----------|-----|----------------|----------|
| High     | 0   | 0              | 0        |
| Medium   | 1   | 1              | 0        |
| Low      | 3   | 1              | 2        |
| Info     | 1   | 0              | 1        |

---

## High Findings

_None._

---

## Medium Findings

### M-1 · Non-constant-time admin token comparison

**File/location:** `app/main.py:301` (`_admin_auth`)
**Risk:** Python's `!=` on strings short-circuits on the first differing byte, allowing a timing oracle. An attacker with many parallel requests (or a timing channel) to a network-accessible admin endpoint could reconstruct `CLEARVIEW_ADMIN_TOKEN` one byte at a time. Severity is reduced by the fact ClearView is typically localhost-only, but the token is a shared secret and the endpoint is not rate-limited.
**Fix applied:** Replaced `if token != expected:` with `if not secrets.compare_digest(token, expected):` and added `import secrets` to the module's imports.
**Status: FIXED** in this run.

---

## Low Findings

### L-1 · Dockerfile runs as root (no USER directive)

**File/location:** `Dockerfile`
**Risk:** Container processes run as UID 0. If any path in the app is exploited (e.g., via a malicious upstream response or a future deserialization bug), an attacker gains root inside the container, making container-escape or volume-abuse significantly easier.
**Fix applied:** Added a `clearview` system user (UID/GID 1001) and `USER clearview` directive. The `/data` volume directory is `chown`ed to `clearview` at build time so the DB is writable.
**Status: FIXED** in this run.

### L-2 · `/metrics` endpoint unauthenticated

**File/location:** `app/main.py:2538` (`metrics`)
**Risk:** The Prometheus `/metrics` endpoint exposes per-tier, per-provider, per-team request counts and cumulative cost figures without any authentication. On a shared network this leaks infra topology and cost telemetry to any host that can reach port 8000.
**Remediation:** Add `_admin_auth(request)` gate, or restrict to localhost/scrape-net via a reverse proxy. Changing the endpoint signature requires updating any existing Prometheus scrape jobs.
**Status: DEFERRED** — adding inline auth would break existing scraper configs; operator should restrict at the network/proxy layer or accept the risk on a loopback-only deploy.

### L-3 · `cv_session` cookie missing `Secure` flag

**File/location:** `app/main.py:2651` (`chat_login`)
**Risk:** The 30-day session cookie is set with `httponly=True, samesite="lax"` but no `secure=True`. If the gateway is ever accessed over plain HTTP (e.g., behind an HTTP reverse proxy where TLS terminates upstream), the cookie will be transmitted in cleartext.
**Remediation:** Set `secure=True` on the cookie, or document that ClearView must be accessed via HTTPS or over loopback only. This should be a configuration toggle since `secure` cookies don't work for `http://localhost` in some browsers.
**Status: DEFERRED** — ClearView is a local-first tool; imposing `secure=True` unconditionally would break plain-HTTP deploys. Recommend documenting that HTTPS is required when internet-exposed, and adding an opt-in `CLEARVIEW_SECURE_COOKIE=1` env var.

---

## Info / Intentionally Open Endpoints

### I-1 · Several endpoints intentionally unauthenticated

**Routes:** `GET /v1/models`, `GET /health`, `POST /feedback`, `POST /v1/chat/completions` (when `CLEARVIEW_CLIENT_KEYS` is unset)
**Note:** These are designed to be open in local/single-tenant mode. `CLEARVIEW_CLIENT_KEYS` and `CLEARVIEW_ADMIN_TOKEN` are the levers operators use to lock them down. No action required; the design is intentional and documented in `README.md`.

---

## Minimum Sweep Results

| Check | Result |
|-------|--------|
| All `/admin/*` routes call `_admin_auth` | **PASS** — every admin route checked |
| All `/chat/*` routes (except `/chat`, `/chat/login`, `/chat/logout`) call `_require_chat_team` | **PASS** |
| `shell=True` / `os.system` / `eval(` / `exec(` / `pickle` / `unsafe yaml.load` | **PASS** — not found; subprocess calls use `create_subprocess_exec` (no shell) |
| SQL parameterization: f-string `{where}` patterns use `?` placeholders with `tuple(params)` | **PASS** — WHERE clauses built from hardcoded column-name strings; user values always parameterized |
| Tracked secret files (`.env`, `.key`, `.pem`) | **PASS** — none tracked |
| Live-looking keys (`sk-`, `AKIA`, `ghp_`) in tracked files | **PASS** — none found |
| Secret comparisons use `secrets.compare_digest` | **PASS after fix** (M-1 above) |
| Token generation uses `secrets` module | **PASS** — `secrets.token_hex` in `teams.py` and `chat.py` |
| Dockerfile non-root USER | **PASS after fix** (L-1 above) |
| docker-compose: no unauthenticated services beyond loopback (port 8000 is host-bound, ollama only on internal network) | **PASS** |
| `pip-audit` CVE scan | **0 vulnerabilities** |

---

## Positive Observations

- Team token generation (`cv_team_` prefix + `secrets.token_hex(16)`) is cryptographically sound.
- All `/admin/*` routes consistently call `_admin_auth` before any data access.
- The `/chat` family gates every data-touching endpoint behind `_require_chat_team`, which enforces team isolation at the conversation level.
- SQL queries across `telemetry.py`, `teams.py`, `cache.py`, and `chat.py` all pass user values as parameterized tuples; no interpolated SQL found.
- No `shell=True` subprocess calls; CLI provider adapters use `create_subprocess_exec` with the user prompt fed via stdin, not as a shell argument.
- The `cv_session` cookie is `HttpOnly` and `SameSite=Lax`, limiting XSS-based session theft.
- `CLEARVIEW_ADMIN_TOKEN` defaults to unset (open), which is correct for local dev; production operators must explicitly set it.
- `pip-audit` found 0 vulnerabilities in the dependency tree.

---

## Deferred Items Carried Forward

| ID | Description | First seen |
|----|-------------|-----------|
| L-2 | `/metrics` unauthenticated | 2026-12-13 |
| L-3 | `cv_session` cookie missing `Secure` flag | 2026-12-13 |

---

_Report generated by automated daily security audit. Never includes .env contents or live credential values._
