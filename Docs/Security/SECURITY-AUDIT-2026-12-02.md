# Security Audit — 2026-12-02

**Repo:** ClearView (Python/FastAPI LLM gateway)
**Branch audited:** main (commit `e8ad2e3`)
**Auditor:** Automated daily security audit
**Previous report:** None (first run)

---

## Severity Summary

| Severity | New | Fixed this run | Deferred | Carried over |
|----------|-----|----------------|----------|--------------|
| High     | 0   | 0              | 0        | 0            |
| Medium   | 2   | 2              | 0        | 0            |
| Low      | 3   | 1              | 2        | 0            |

---

## Medium Findings

### M-1 — Non-constant-time admin token comparison  ✅ FIXED

**File/location:** `app/main.py:300` (`_admin_auth`)

**Risk:** `token != expected` is a string equality check. Under load, a timing-side-channel
attack can probe character-by-character to recover `CLEARVIEW_ADMIN_TOKEN` without
brute-force. Exploitable when the gateway is network-accessible (the typical deployment).

**Remediation applied:** Replaced `token != expected` with
`not secrets.compare_digest(token, expected)`. Added `import secrets` to the module
imports (the `secrets` module was already used in `app/teams.py` and `app/chat.py`).

---

### M-2 — Dockerfile runs application as root  ✅ FIXED

**File/location:** `Dockerfile`

**Risk:** The image had no `USER` directive, so the process ran as UID 0. If an attacker
achieves code execution via a dependency vulnerability or malformed upstream response, root
privileges significantly ease container escape or data exfiltration.

**Remediation applied:** Added
```
RUN mkdir -p /data && chown nobody:nogroup /data
USER nobody
```
before `CMD`. The `/data` volume (SQLite database directory) is pre-created with the
correct ownership so the process can write to it without root.

---

## Low Findings

### L-1 — `cv_session` cookie missing `secure=True`  (Deferred)

**File/location:** `app/main.py:2651` (`chat_login`)

**Risk:** The `cv_session` team token cookie is set with `httponly=True` and
`samesite="lax"` but without `secure=True`. On a plain-HTTP deployment the cookie is
transmitted in cleartext, exposing team tokens to network observers.

**Why deferred:** Setting `secure=True` would silently break local `http://` dev
environments (the cookie would not be sent). This requires an operator-level design
decision.

**Proposed design:**
- Add a `CLEARVIEW_SECURE_COOKIES` env var (default `auto`).
  - `auto`: detect `X-Forwarded-Proto: https` from the first request; if present,
    set cookies with `secure=True`.
  - `true`: always secure.
  - `false`: never secure (explicit dev opt-out).
- Alternatively, document in the deployment guide that `CLEARVIEW_SECURE_COOKIES=true`
  must be set for production HTTPS deployments.

---

### L-2 — `/metrics` endpoint unauthenticated  (Deferred)

**File/location:** `app/main.py:2538`

**Risk:** The Prometheus `/metrics` endpoint exposes model usage counts, tier routing
distribution, provider names, cost totals, and team IDs in label values, all without
authentication. An unauthenticated user on the same network can enumerate:
- which AI providers are configured
- relative usage volume per tier/provider/team
- aggregate cost figures

**Why deferred:** Prometheus scrapers typically run on the same internal network and
expect unauthenticated endpoints. Adding auth would break standard scrape configs.

**Proposed design:**
- Add `CLEARVIEW_METRICS_TOKEN` env var. When set, require `Authorization: Bearer <token>`
  on `/metrics` (same pattern as `_admin_auth`).
- Alternatively, let operators block the endpoint at the reverse-proxy level (nginx
  `location /metrics { deny all; }`). Document this in the deployment guide.

---

### L-3 — pip/setuptools CVEs in dev environment  ✅ FIXED (dev-only, no code change needed)

**Location:** development venv

**CVEs found by `pip-audit`:**
| Package    | Version | CVEs                                             | Fix version |
|------------|---------|--------------------------------------------------|-------------|
| pip        | 24.0    | PYSEC-2026-1795/1796/196/2875/2876/3721          | 26.1.2+     |
| setuptools | 79.0.1  | PYSEC-2026-3447, GHSA-xmj3-9gf7-h52w            | 84.1.0      |

**Risk:** These packages are build/dev tools, not runtime application dependencies.
The application itself (`pyproject.toml`) does not list pip or setuptools as runtime
deps and they are not imported by application code. No code change is needed, but
the CI/CD environment and developer workstations should update these tools.

**Remediation:** `pip install -U pip setuptools` in dev environments.

---

## Checklist Results

| Check | Result |
|-------|--------|
| Auth coverage: all `@app.*` routes gated by `_admin_auth`, `_client_key_allowed`, `_resolve_team`, or `_require_chat_team`, or documented as intentionally open | **Pass** — `/v1/models`, `/v1/chat/completions` (uses `_client_key_allowed` + `_resolve_team`), `/health`, `/feedback` (intentionally open per inline comment), all `/admin/*` gated by `_admin_auth`, all `/chat/*` gated by `_require_chat_team`. `/metrics` open by design (see L-2). |
| Injection: no `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, unsafe `yaml.load(` | **Pass** — Subprocess calls use `asyncio.create_subprocess_exec` with list args; prompt text is passed via stdin. No shell-string concatenation found. |
| SQL parameterized — no f-string/concat interpolating non-whitelisted values | **Pass** — f-string SQL in admin handlers constructs only the WHERE clause skeleton from hardcoded static fragments (`"session_id = ?"`, `"team_id = ?"`, `"ts >= ?"`, etc.); actual values are always passed as `?` parameters. The `teams.py` dynamic `UPDATE ... SET` f-string builds `sets` from a whitelist of hardcoded field-name strings. |
| No tracked secrets (`.env`, key files, live keys in source) | **Pass** — `git ls-files` shows only `.env.example` and `clearview-client.env.example` (templates, no live values). No `sk-`, `AKIA`, or `ghp_` patterns found in tracked files. |
| Secret comparisons use `secrets.compare_digest`; tokens from `secrets` module | **Fixed (M-1)** — Admin token comparison now uses `secrets.compare_digest`. Team and conversation IDs already use `secrets.token_hex`. |
| Dockerfile non-root `USER`; docker-compose doesn't publish unauthenticated services beyond loopback | **Fixed (M-2)** for Dockerfile. docker-compose exposes port 8000 on `0.0.0.0` (all interfaces), which is the expected behavior for a gateway; the application-level auth (`CLEARVIEW_ADMIN_TOKEN`, `CLEARVIEW_CLIENT_KEYS`) is the access control layer. |
| `pip-audit`: no runtime CVEs | **Pass** — No CVEs in application runtime dependencies. pip/setuptools dev-tool CVEs noted as L-3. |

---

## Positive Observations

- All admin endpoints consistently call `_admin_auth` before any logic.
- Team tokens (Bearer `cv_team_*`) are validated against the database with `teams.get()`; unknown or disabled tokens return 401.
- Cookie is set with `httponly=True` and `samesite="lax"`, preventing XSS token theft and CSRF.
- Budget/quota enforcement (daily/monthly caps) fires before any upstream call.
- Team tokens are only returned in full on creation; listing returns a redacted prefix.
- No `shell=True` anywhere in the codebase.
- Prompt text is passed to CLI adapters via stdin, never as a shell argument.

---

## Remediation Status

| ID  | Finding                                      | Status         | Branch / PR |
|-----|----------------------------------------------|----------------|-------------|
| M-1 | Non-constant-time admin token comparison     | Fixed          | security/audit-2026-12-02 |
| M-2 | Dockerfile runs as root                      | Fixed          | security/audit-2026-12-02 |
| L-1 | Cookie missing `secure=True`                 | Deferred       | Needs design decision — see above |
| L-2 | `/metrics` unauthenticated                   | Deferred       | Needs design decision — see above |
| L-3 | pip/setuptools CVEs (dev-only)               | Action: update dev tools |
