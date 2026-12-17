# Security Audit — 2026-12-17

**Repo:** ClearView (Python/FastAPI LLM gateway)  
**Branch audited:** `main` (HEAD `e8ad2e3`)  
**Auditor:** Automated daily audit (Claude Code)  
**Previous report:** None (first audit)

---

## Severity Summary

| Severity | New | Fixed this run | Deferred | Carried over |
|----------|-----|---------------|----------|-------------|
| High     | 1   | 1             | 0        | 0           |
| Medium   | 1   | 1             | 0        | 0           |
| Low      | 2   | 0             | 2        | 0           |

---

## High Findings

### H-1 — Dockerfile runs as root (no non-root USER) ✅ Fixed

**File/location:** `Dockerfile`  
**Risk:** If any application code is compromised (e.g. through a dependency vulnerability or malicious prompt), the attacker has full root privileges inside the container. Container escapes are significantly easier from root. This is a standard CIS Docker benchmark violation.  
**Remediation applied:** Added a system account `app` (UID 1001), created `/data` with ownership set to `app`, and added `USER app` before `CMD`. The `/data` volume is still writable by the app process.

---

## Medium Findings

### M-1 — Non-constant-time admin token comparison (timing side-channel) ✅ Fixed

**File/location:** `app/main.py:301` (`_admin_auth`)  
**Risk:** `token != expected` uses Python's default string `!=` which short-circuits on the first differing byte. An attacker who can make many rapid requests and measure response latency can enumerate the correct `CLEARVIEW_ADMIN_TOKEN` one character at a time. All `/admin/*` endpoints are protected by this function, so a successful attack yields full admin access (team creation/deletion, policy tuning, all telemetry).  
**Remediation applied:** Replaced with `secrets.compare_digest(token, expected)`, which runs in constant time regardless of where strings differ. Added `import secrets` to `app/main.py`.

---

## Low Findings (Deferred)

### L-1 — `/metrics` endpoint exposes telemetry labels without authentication (deferred)

**File/location:** `app/main.py:2538` (`metrics`)  
**Risk:** The Prometheus `/metrics` endpoint returns `team_id`, `provider`, `tier`, and `status` labels with no auth gate. An unauthenticated caller on the network can enumerate team IDs and provider names, and infer traffic patterns. In a local/trusted-network deployment this is acceptable; in a multi-tenant deployment exposed to the internet it is an information-disclosure risk.  
**Proposed design:** Gate `/metrics` behind `_admin_auth` (consistent with other admin endpoints), or introduce a separate `CLEARVIEW_METRICS_TOKEN` env var so a Prometheus scraper can be configured independently of the admin token. This is a behavior-changing fix (existing scrapers relying on no-auth would break) and is deferred for operator coordination.

### L-2 — `cv_session` cookie missing `Secure` flag (deferred)

**File/location:** `app/main.py:2651` (`chat_login`)  
**Risk:** The session cookie is set with `httponly=True, samesite="lax"` but not `secure=True`. Without the `Secure` attribute, browsers will transmit the cookie over plain HTTP, enabling a network attacker to steal session tokens via passive interception. Only relevant in production deployments serving HTTPS; local dev is unaffected.  
**Proposed design:** Set `secure=True` conditionally when `request.url.scheme == "https"` or when a `CLEARVIEW_COOKIE_SECURE=1` env var is set. Deferred because unconditionally setting `secure=True` breaks local HTTP dev workflows.

---

## Deferred Findings (none carried from prior audits)

This is the first audit. No carried-over items.

---

## Positive Observations

- **SQL queries are parameterized throughout.** All SQLite queries in `app/main.py`, `app/telemetry.py`, `app/teams.py`, `app/chat.py`, and `app/cache.py` use `?`-bound parameters. The f-string SQL templates only interpolate fixed code-defined `WHERE`-clause fragments, never user-supplied values. No SQL injection risk found.
- **No dangerous subprocess patterns.** All subprocess use goes through `asyncio.create_subprocess_exec` (not `create_subprocess_shell`). No `shell=True`, `os.system`, `eval()`, `exec()`, `pickle`, or unsafe `yaml.load` calls found.
- **No live secrets tracked in git.** No `.env`, `.key`, or `.pem` files are tracked. The `sk-x`/`sk-test` patterns in test files are clearly dummy test-fixture values, not real API keys.
- **Team tokens use the `secrets` module correctly.** `secrets.token_hex(16)` for team IDs (`app/teams.py:117`) and `secrets.token_hex(8)` for chat conversation IDs (`app/chat.py:62`) — both cryptographically secure.
- **All `/admin/*` routes consistently call `_admin_auth`.** No admin endpoint was found without the guard.
- **All `/chat/*` routes consistently call `_require_chat_team`.** The `/chat` page (GET) is intentionally public (renders a login page for unauthenticated users).
- **pip-audit: no known CVEs** in installed dependencies as of 2026-12-17.
- **docker-compose does not publish unauthenticated services beyond expected ports.** Only port 8000 (the gateway) is published.

---

## Remediation Status

| ID  | Finding                               | Status        | PR / Commit          |
|-----|---------------------------------------|---------------|----------------------|
| H-1 | Dockerfile non-root USER              | Fixed         | security/audit-2026-12-17 |
| M-1 | Timing-safe admin token comparison    | Fixed         | security/audit-2026-12-17 |
| L-1 | /metrics auth gate                    | Deferred      | —                    |
| L-2 | cv_session Secure cookie flag         | Deferred      | —                    |
