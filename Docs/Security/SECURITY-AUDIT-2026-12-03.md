# Security Audit — 2026-12-03

**Repo:** ClearView (Python/FastAPI LLM gateway)
**Auditor:** Automated daily security audit
**Base branch:** main (`e8ad2e3`)
**Audit branch:** `security/audit-2026-12-03`
**Previous audit:** None — first audit run

---

## Severity Summary

| Severity | New | Fixed this run | Deferred |
|----------|-----|---------------|----------|
| High     | 0   | 0             | 0        |
| Medium   | 3   | 2             | 1        |
| Low      | 3   | 0             | 3        |

---

## High Findings

None.

---

## Medium Findings

### M-1 — Non-constant-time admin token comparison [FIXED]

**File/location:** `app/main.py:300` (`_admin_auth`)
**Risk:** Python's `!=` operator short-circuits on the first differing byte, allowing a
timing side-channel attack against the CLEARVIEW_ADMIN_TOKEN. An attacker on a
local or low-latency network could brute-force the token one character at a time
by measuring response times.
**Remediation applied:** Replaced `if token != expected:` with
`if not secrets.compare_digest(token, expected):` and added `import secrets` to
the module imports.

---

### M-2 — Dockerfile runs container as root [FIXED]

**File/location:** `Dockerfile` (no `USER` directive)
**Risk:** The container runs as root by default. If the app is compromised, the
attacker has root privileges within the container, making container-escape
exploits more impactful and violating least-privilege principles.
**Remediation applied:** Added `RUN useradd -m -u 1000 appuser && chown appuser /data`
and `USER appuser` before the `VOLUME` and `CMD` directives.

---

### M-3 — `/metrics` endpoint unauthenticated [DEFERRED]

**File/location:** `app/main.py:2538` (`metrics` route)
**Risk:** The Prometheus `/metrics` endpoint exposes team IDs, provider names, tier
routing data, and cumulative cost figures without any authentication. Any client
that can reach the gateway can enumerate active teams.
**Proposed design:** Add `_admin_auth(request)` call at the top of the `metrics`
handler, OR add a separate `CLEARVIEW_METRICS_TOKEN` env var so a Prometheus
scraper can authenticate without sharing the admin token. Deferred because adding
`_admin_auth` unconditionally would break existing unauthenticated Prometheus
scrapers and needs operator communication before rollout.

---

## Low Findings

### L-1 — docker-compose publishes port to all interfaces [DEFERRED]

**File/location:** `docker-compose.yml:8` (`ports: "8000:8000"`)
**Risk:** Docker binds `0.0.0.0:8000` by default, making the gateway reachable on
all host network interfaces. On a shared or cloud host this exposes the service
to the broader network without TLS or firewall protection.
**Proposed fix:** Change to `"127.0.0.1:8000:8000"` for local dev profiles, and
document that production deployments should front with a TLS-terminating reverse
proxy. Deferred as a configuration/documentation change — no code change is
mechanical enough to be safe without operator context.

---

### L-2 — Session cookie missing `Secure` flag [DEFERRED]

**File/location:** `app/main.py:2651` (`chat_login`)
**Risk:** `resp.set_cookie("cv_session", token, httponly=True, samesite="lax")` does
not set `secure=True`. The cookie will be transmitted over plain HTTP in
non-HTTPS deployments, allowing interception on untrusted networks.
**Proposed fix:** Add `secure=True` to the `set_cookie` call, or make it
conditional on a `CLEARVIEW_SECURE_COOKIES` env var so local HTTP dev isn't
broken. Deferred as a behavior change that could break local development.

---

### L-3 — pip/setuptools CVEs in build environment [DEFERRED]

**Tool:** pip-audit
**Packages:**
- `pip 24.0` → fix: 26.2+ (PYSEC-2026-1795, PYSEC-2026-1796, PYSEC-2026-2875,
  PYSEC-2026-2876, PYSEC-2026-196, PYSEC-2026-3721)
- `setuptools 79.0.1` → fix: 84.1.0+ (PYSEC-2026-3447, GHSA-xmj3-9gf7-h52w)

**Risk:** These are build-tool vulnerabilities. They affect scenarios where packages
are installed from untrusted sources; they do not affect the runtime application
directly. The base Docker image (`python:3.12-slim`) ships with an older pip.
**Proposed fix:** Add `RUN pip install --upgrade pip setuptools` to the Dockerfile
after the dependency install step, or pin to a newer base image. Deferred as a
Dockerfile change requiring image rebuild and testing.

---

## Minimum Sweep Results

| Check | Result |
|-------|--------|
| All `@app.get/post/delete` routes call auth guard or have documented open reason | Pass — `/v1/models`, `/health`, `/feedback` are intentionally open (documented in code); all admin routes call `_admin_auth`; `/chat/*` routes call `_require_chat_team`; LLM proxy routes call `_client_key_allowed` + `_resolve_team`. `/metrics` unauthenticated — flagged as M-3. |
| `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, unsafe `yaml.load` | Pass — no occurrences. Subprocess calls use `create_subprocess_exec` (arg list, not shell string). `yaml.safe_load` is used throughout. |
| SQL parameterized (no f-string/concat interpolating user values) | Pass — WHERE clauses in `admin_timeseries`, `admin_calls_detail`, `admin_routing_quality`, etc. are built from hardcoded string fragments; all user-supplied values use `?` placeholders. |
| Tracked secrets (`.env`, `.key`, `.pem`; live-looking key patterns `sk-`, `AKIA`, `ghp_`) | Pass — no tracked secret files, no live keys in tracked files. |
| Secret comparisons use `secrets.compare_digest`, token generation uses `secrets` module | Pass after M-1 fix. Team tokens use `secrets.token_hex(16)`. |
| Dockerfile non-root `USER` | Pass after M-2 fix. |
| docker-compose not publishing unauthenticated services beyond loopback | Partial — port 8000 published to 0.0.0.0, flagged as L-1. |
| `pip-audit` CVEs | pip and setuptools CVEs in build toolchain — flagged as L-3. No runtime package CVEs. |

---

## Positive Observations

- Team token generation uses `secrets.token_hex(16)` (256 bits of entropy) — strong.
- `yaml.safe_load` used consistently throughout (no unsafe `yaml.load` calls).
- All subprocess invocations use `create_subprocess_exec` with argument lists, eliminating shell injection.
- SQL queries consistently use parameterized statements (`?` placeholders) for all user-supplied values.
- Team tokens in list responses are redacted to a 18-char prefix (`_team_to_redacted_dict`).
- Cookie set with `httponly=True` and `samesite="lax"` — protects against XSS token theft and CSRF.
- Budget enforcement enforces per-team and global caps with 429 rejections.
- No tracked secrets, `.env` files, or live-looking API keys found in git history.

---

## Remediation Status

| ID  | Finding | Status |
|-----|---------|--------|
| M-1 | Non-constant-time admin token comparison | Fixed in this PR |
| M-2 | Dockerfile runs as root | Fixed in this PR |
| M-3 | `/metrics` unauthenticated | Deferred — needs design decision on scraper auth |
| L-1 | docker-compose all-interface bind | Deferred — documentation/config change |
| L-2 | Session cookie missing `Secure` flag | Deferred — env-var gating needed |
| L-3 | pip/setuptools CVEs in build env | Deferred — Dockerfile update + image rebuild |
