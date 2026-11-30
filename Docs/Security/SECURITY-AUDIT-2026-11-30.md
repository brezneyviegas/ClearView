# ClearView Security Audit — 2026-11-30

**Auditor:** Automated daily security scan  
**Branch reviewed:** `main` (HEAD `e8ad2e3`)  
**Prior audit:** None (first audit)  
**Deferred findings carried forward:** None

---

## Severity Summary

| Severity | New | Fixed this run | Deferred |
|----------|-----|----------------|----------|
| High     | 2   | 2              | 0        |
| Medium   | 3   | 0              | 3        |
| Low      | 1   | 0              | 1        |

---

## High Findings

### H1 — Non-constant-time admin token comparison  ✅ FIXED

**File:** `app/main.py:300`  
**Risk:** The `_admin_auth` function compared `token != expected` with Python's `!=` operator. This is not constant-time: a timing side-channel on the same local network allows an attacker to recover the `CLEARVIEW_ADMIN_TOKEN` byte-by-byte by measuring response-time differences across guesses. All admin routes — stats, telemetry, teams CRUD, shadow verdicts, tuner — are protected only by this check.  
**Remediation:** Replaced with `secrets.compare_digest(token, expected)` in this run.  
**Status:** Fixed — `import secrets` added; comparison updated.

---

### H2 — Dockerfile runs as root  ✅ FIXED

**File:** `Dockerfile`  
**Risk:** No `USER` directive was present. The container process ran as UID 0 (root). If a dependency vulnerability, path-traversal, or deserialization bug in the app allows code execution, the attacker gains root within the container, reducing the blast radius containment that a non-root UID provides.  
**Remediation:** Added `RUN useradd -r -u 1001 clearview && mkdir -p /data && chown clearview /data`, then `USER clearview` before `CMD`. The `/data` volume directory is pre-created with correct ownership so SQLite writes succeed.  
**Status:** Fixed.

---

## Medium Findings (Deferred)

### M1 — `/metrics` Prometheus endpoint is unauthenticated  ⏳ DEFERRED

**File:** `app/main.py:2538`  
**Risk:** The `/metrics` route returns `clearview_requests_total` labelled by `tier`, `provider`, `status`, and `team_id`. Anyone who can reach the service can enumerate team identifiers and discover which AI providers are in use. When `CLEARVIEW_ADMIN_TOKEN` is unset (the default dev posture), this data is freely accessible.  
**Proposed design:** Add a `CLEARVIEW_METRICS_TOKEN` env var (or reuse `CLEARVIEW_ADMIN_TOKEN`). When set, require a matching `Bearer` header on `/metrics`, using `secrets.compare_digest`. Scraper configs (Prometheus, Grafana) would need the token added to their `bearer_token` field. Gate the check behind `if os.environ.get("CLEARVIEW_METRICS_TOKEN")` so single-tenant local installs without the var see no change.  
**Why deferred:** Enabling authentication unconditionally would break existing monitoring scrapers on upgrade; needs operator coordination.

---

### M2 — Session cookie missing `secure` flag  ⏳ DEFERRED

**File:** `app/main.py:2651`  
**Risk:** The `/chat/login` endpoint sets the `cv_session` cookie without `secure=True`. If the app is ever served over plain HTTP (common in local or internal deployments), the session token is transmitted in cleartext and can be intercepted.  
**Proposed design:** Add a `CLEARVIEW_HTTPS=1` env var. When set, pass `secure=True` to `set_cookie`. The Dockerfile or docker-compose docs would instruct operators to set this when deploying behind an HTTPS terminator.  
**Why deferred:** Setting `secure=True` unconditionally breaks all HTTP development workflows.

---

### M3 — pip / setuptools CVEs in Docker base image  ⏳ DEFERRED

**Tool:** `pip-audit`  
**Packages:** `pip==24.0` (PYSEC-2026-1795, -1796, -196, -2875, -2876, -3721; fix: `pip>=26.1.2`), `setuptools==79.0.1` (PYSEC-2026-3447, GHSA-xmj3-9gf7-h52w; fix: `setuptools>=84.1.0`)  
**Risk:** These are build/packaging tools shipped in the `python:3.12-slim` base image. If an attacker can influence pip's package resolution (e.g. dependency confusion) or trigger setuptools processing of a crafted package, the CVEs are relevant. For a gateway service not performing pip installs at runtime, the exposure is low; it's higher if operators run `pip install` inside a running container.  
**Proposed design:** Pin the base image to a digest that ships `pip>=26.2` and `setuptools>=84.1.0`, or add `RUN pip install --upgrade pip setuptools` immediately after the `FROM` line. No production runtime dependency on the vulnerable versions was found (the application packages themselves are unaffected).  
**Why deferred:** Requires verifying the upgraded base image against the full dependency tree; best done as a Dockerfile maintenance PR.

---

## Low Findings (Deferred)

### L1 — docker-compose binds port 8000 on all interfaces  ⏳ DEFERRED

**File:** `docker-compose.yml:8`  
**Risk:** `ports: - "8000:8000"` binds to `0.0.0.0`, making ClearView reachable from any network interface on the host. When `CLEARVIEW_ADMIN_TOKEN` is not set (default), all admin endpoints are unauthenticated. On shared machines or networks this could expose telemetry, team tokens, and policy mutation.  
**Proposed design:** Change to `"127.0.0.1:8000:8000"` for single-machine deployments and document that multi-host setups should deploy behind a reverse proxy (nginx/Caddy) that handles TLS and access control. The README's quick-start section is the right place for this guidance.  
**Why deferred:** Breaking change for teams running docker-compose and accessing from other hosts; needs documentation update.

---

## Positive Observations

- All `/admin/*` routes consistently call `_admin_auth`; all `/chat/*` routes call `_require_chat_team`.
- Token generation uses `secrets.token_hex()` — cryptographically random.
- SQL queries use parameterized placeholders throughout; f-string usage in `WHERE` builders is safe (column names are hardcoded constants, never user input).
- No `shell=True`, `eval()`, `exec()`, `pickle`, or unsafe `yaml.load` usage found.
- No tracked `.env`, `.key`, or `.pem` files; no live API keys (`sk-`, `AKIA`, `ghp_`) in tracked files.
- `/feedback` and `/health` routes are intentionally open with documented rationale.
- Cookie is `httponly=True` and `samesite="lax"`, limiting XSS and CSRF exposure.

---

## Remediation Status

| ID | Description | Status |
|----|-------------|--------|
| H1 | Non-constant-time admin token comparison | Fixed in this run |
| H2 | Dockerfile runs as root | Fixed in this run |
| M1 | /metrics endpoint unauthenticated | Deferred — design above |
| M2 | Session cookie missing secure flag | Deferred — design above |
| M3 | pip/setuptools CVEs in base image | Deferred — upgrade pip + setuptools |
| L1 | docker-compose binds all interfaces | Deferred — documentation update needed |
