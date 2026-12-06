# Security Audit — 2026-12-06

**Repository:** ClearView (Python/FastAPI LLM gateway)  
**Auditor:** Automated daily audit (Claude)  
**Branch audited:** `main` @ `e8ad2e3`  
**Prior reports:** None (first audit)  

---

## Severity Summary

| Severity | New | Deferred from prior | Total |
|----------|-----|---------------------|-------|
| High     | 1   | 0                   | 1     |
| Medium   | 3   | 0                   | 3     |
| Low      | 0   | 0                   | 0     |

> **Fixed in this PR:** H-1, M-1  
> **Deferred:** M-2, M-3 (see below)

---

## High Findings

### H-1 · Non-constant-time admin token comparison

**File/location:** `app/main.py:300` (`_admin_auth`)  
**Risk:** The check `if token != expected` uses Python's default string `!=` operator, which short-circuits on the first mismatched byte. An attacker with repeated access can conduct a timing attack to guess `CLEARVIEW_ADMIN_TOKEN` one byte at a time, eventually gaining admin access to the `/admin/*` endpoints (stats, telemetry, team management, policy tuning).  
**Remediation:** Replace `token != expected` with `not secrets.compare_digest(token, expected)`.  
**Status:** Fixed in this audit branch.

---

## Medium Findings

### M-1 · Dockerfile runs as root

**File/location:** `Dockerfile` (no `USER` directive)  
**Risk:** The container process runs as `root` by default. If the FastAPI application is compromised (e.g., via an upstream dependency), the attacker has full root access inside the container, making container escape or volume manipulation significantly easier.  
**Remediation:** Add `RUN useradd -m appuser` and `USER appuser` before the `CMD` instruction. Ensure the `/data` volume mount is owned by that user, or use `--chown` in `COPY`.  
**Status:** Fixed in this audit branch.

### M-2 · `/metrics` endpoint unauthenticated

**File/location:** `app/main.py:2538` (`metrics`)  
**Risk:** The Prometheus `/metrics` endpoint is publicly accessible with no authentication. It exposes provider names, team IDs, cost totals, tier breakdowns, and request status codes. An external attacker can enumerate team IDs and infer usage patterns.  
**Remediation (proposed):** Gate `/metrics` behind `_admin_auth`. Alternatively, add an optional `CLEARVIEW_METRICS_TOKEN` env var checked separately to allow a dedicated Prometheus scrape token distinct from the admin token. This requires a design decision on deployment topology (sidecar scrape vs. remote write), so it is deferred.  
**Status:** Deferred — see below.

### M-3 · Session cookie missing `Secure` flag

**File/location:** `app/main.py:2650–2655` (`chat_login`)  
**Risk:** The `cv_session` cookie is set without `secure=True`. Browsers will transmit it over plain HTTP connections, allowing the team token to be stolen in transit on any non-TLS link (misconfigured reverse proxy, local network, http:// URL).  
**Remediation (proposed):** Add `secure=True` to `resp.set_cookie(...)`. To avoid breaking local dev and the HTTP-based test suite, gate it on an env var: `secure=os.environ.get("CLEARVIEW_SECURE_COOKIE", "0") == "1"`. Operators running behind TLS (all production deployments) should set `CLEARVIEW_SECURE_COOKIE=1`.  
**Status:** Deferred — the mechanical fix (`secure=True` unconditionally) broke 16 test suite cases because FastAPI's TestClient runs over HTTP. The safe fix requires the env-var guard, which is a behavior-changing deployment configuration change.

---

## Deferred Items (Carried Over)

None from prior audits.

### New deferrals from this audit

| ID  | Finding                                        | Reason deferred                                                                                      | Proposed design                                                                                                                                                                       |
|-----|------------------------------------------------|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| D-1 | M-2: `/metrics` unauthenticated                | Auth here affects Prometheus scrape topology — adding token-based scrape auth needs infra agreement  | Add `CLEARVIEW_METRICS_TOKEN` env var; if set, require `Bearer <token>` or HTTP Basic `prometheus:<token>` on `/metrics`. Document in README.                                        |
| D-2 | M-3: Session cookie missing `Secure` flag      | Unconditional `secure=True` broke 16 test cases (TestClient uses HTTP); needs env-var guard          | Add `secure=os.environ.get("CLEARVIEW_SECURE_COOKIE", "0") == "1"` to `set_cookie`. Set `CLEARVIEW_SECURE_COOKIE=1` in production compose/Kubernetes; set to `1` in test override. |

---

## Minimum Sweep Results

| Check | Result |
|-------|--------|
| All `@app.*` routes call `_admin_auth`, `_client_key_allowed`, `_resolve_team`, or `_require_chat_team` (or are documented open) | Pass — `/v1/models`, `/health`, `/feedback`, `/chat`, `/chat/login`, `/chat/logout` are intentionally open; all others gated |
| `shell=True` / `os.system` / `eval` / `exec` / `pickle` / `unsafe yaml.load` | Pass — none found; all subprocess calls use `create_subprocess_exec` |
| SQL queries parameterized (no f-string/concat with user data) | Pass — f-string SQL uses only hardcoded column names; all user values go through `?` params |
| No tracked secrets (`.env`, `.key`, `.pem`, API key patterns) | Pass — `git ls-files` shows no secret files; no `sk-`, `AKIA`, `ghp_` patterns in tracked files |
| Token generation uses `secrets` module | Pass — `app/teams.py:117` and `app/chat.py:62` use `secrets.token_hex` |
| Secret comparison uses `secrets.compare_digest` | FAIL — H-1 above (now fixed) |
| Dockerfile non-root USER | FAIL — M-1 above (now fixed) |
| `docker-compose` does not publish unauthenticated services beyond loopback | Note — port 8000 is published to `0.0.0.0:8000` by default; the README/example config is a development default and relies on operator hardening in production. No critical issue, but noted. |
| `pip-audit` CVE scan | Pass — `No known vulnerabilities found` |

---

## Positive Observations

- All subprocess calls use `asyncio.create_subprocess_exec` (exec-style, no shell) — no shell injection risk.
- Team tokens generated with `secrets.token_hex(16)` (128-bit entropy); chat conversation IDs with `secrets.token_hex(8)`.
- SQL queries consistently use parameterized `?` bindings for all user-supplied values, even inside dynamically assembled WHERE clauses.
- Admin endpoints consistently call `_admin_auth` as the first action.
- Budget enforcement and team tier-gating are layered correctly (checks happen before upstream dispatch).
- Cookie is `httponly=True, samesite="lax"` (XSS-resistant, CSRF-mitigated).
- No `.env` files or secret files tracked in git.
- All tracked dependencies have no known CVEs (`pip-audit` clean).

---

## Remediation Status

| ID  | Finding                                        | Fixed in this PR | Deferred  |
|-----|------------------------------------------------|-----------------|-----------|
| H-1 | Non-constant-time admin token comparison       | Yes             |           |
| M-1 | Dockerfile runs as root                        | Yes             |           |
| M-2 | `/metrics` endpoint unauthenticated            |                 | Yes (D-1) |
| M-3 | Session cookie missing `Secure` flag           |                 | Yes (D-2) |
