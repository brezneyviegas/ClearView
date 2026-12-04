# Security Audit — 2026-12-04

**Auditor:** automated daily audit (scheduled task)
**Branch reviewed:** `main` @ `e8ad2e3`
**Audit branch:** `security/audit-2026-12-04`
**Previous report:** none (first audit run; `Docs/Security/` directory created this run)

---

## Severity Summary

| Severity | New | Fixed this run | Deferred |
|----------|-----|----------------|----------|
| High     | 0   | 0              | 0        |
| Medium   | 3   | 3              | 0        |
| Low      | 2   | 0              | 2        |

---

## Medium Findings

### M-1 — Non-constant-time admin token comparison (FIXED)

**File/location:** `app/main.py:301` (`_admin_auth`)

**Risk:** `token != expected` is a standard string equality check and can leak timing information, allowing an attacker to brute-force `CLEARVIEW_ADMIN_TOKEN` one character at a time via a timing side-channel. While local deployments may not be practically exposed, deployments behind a network with measurable round-trips are vulnerable.

**Remediation (applied):** Replaced `token != expected` with `not secrets.compare_digest(token, expected)`. Added `import secrets` to the module's stdlib imports.

---

### M-2 — `/metrics` endpoint unauthenticated (FIXED)

**File/location:** `app/main.py:2538–2570` (`metrics`)

**Risk:** The Prometheus `/metrics` endpoint exposed total request counts broken down by tier, provider, status, and team; cumulative cost in USD; total output tokens; and savings rate — all without any authentication check. An unauthenticated caller could enumerate provider names, understand traffic volumes, and extract business-sensitive cost data.

**Remediation (applied):** Added `_admin_auth(request)` as the first statement in the `metrics` handler, consistent with every other admin endpoint. The function signature was updated to accept `request: Request`.

---

### M-3 — Dockerfile runs container as root (FIXED)

**File/location:** `Dockerfile`

**Risk:** The image had no `USER` instruction, so the application process ran as `root` inside the container. If a vulnerability in any dependency allowed code execution, the attacker would have full root access within the container and could more easily escape or escalate.

**Remediation (applied):** Added `RUN adduser --disabled-password --gecos "" appuser` during the build stage, created `/data` and chowned it to `appuser`, and added `USER appuser` before the `CMD` instruction.

---

## Low Findings (Deferred)

### L-1 — pip 24.0 known CVEs in build environment

**Location:** `.venv` (build/dev environment); Docker build stage via `python:3.12-slim` base image.

**CVEs:** PYSEC-2026-1795, PYSEC-2026-1796, PYSEC-2026-196, PYSEC-2026-2875, PYSEC-2026-2876, PYSEC-2026-3721. **Fix version:** pip 26.1.2+.

**Risk:** pip is a build-time tool, not a runtime application dependency. Exploitability requires an attacker to influence the package installation step (e.g., a compromised package index or malicious sdist). No exploitable path in normal production operation.

**Proposed design:** Pin `pip` version in `pyproject.toml` or `Dockerfile` via `RUN pip install --upgrade pip==26.1.2`. Deferred — requires base image upgrade coordination; no code-level change needed.

---

### L-2 — setuptools 79.0.1 known CVEs

**Location:** `.venv`; Docker build stage.

**CVEs:** PYSEC-2026-3447, GHSA-xmj3-9gf7-h52w. **Fix version:** 84.1.0+.

**Risk:** setuptools is primarily a build/install tool. Exploitability requires malicious package metadata during installation. Same category and risk level as L-1.

**Proposed design:** Pin `setuptools>=84.1.0` in `pyproject.toml` build dependencies or upgrade in Dockerfile. Deferred alongside pip upgrade.

---

## Checklist Attestation

| Check | Result |
|-------|--------|
| Auth coverage: all `@app.*` routes gated or documented open | ✅ Pass — all `/admin/*` and `/chat/*` endpoints gated; `/metrics` now gated (M-2 fixed); `/health`, `/feedback`, `/v1/models`, chat-compat shims open by documented design |
| Injection: `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, unsafe `yaml.load` | ✅ Pass — only `create_subprocess_exec` (safe; no shell) in providers |
| SQL parameterization | ✅ Pass — all queries use `?` placeholders; f-string used only for static WHERE-clause structure, never to interpolate user values |
| Tracked secrets: `env`/`key`/`pem` files, live-looking keys | ✅ Pass — no tracked `.env` files with live values; no `sk-`, `AKIA`, `ghp_` matches in tracked files |
| Token handling: `secrets.compare_digest`, `secrets` module for generation | ✅ Pass (after M-1 fix) — `cv_team_` tokens generated via `secrets.token_hex`; admin comparison now uses `compare_digest` |
| Dockerfile `USER` (non-root) | ✅ Pass (after M-3 fix) |
| docker-compose: no unauthenticated services beyond loopback | ⚠️ Note — port 8000 is published to all interfaces; auth is off by default in dev mode (CLEARVIEW_ADMIN_TOKEN unset = open). Acceptable for local dev; operator must set CLEARVIEW_ADMIN_TOKEN in production. Documented in README and .env.example. Not a new finding. |
| Dependency CVEs (pip-audit) | ⚠️ See L-1, L-2 — build-tool CVEs deferred |

---

## Positive Observations

- All `/admin/*` endpoints consistently call `_admin_auth`; the gating is a single-function pattern making it easy to audit.
- Team token generation uses `secrets.token_hex(16)` — cryptographically strong.
- Team tokens are redacted in list views (`_team_to_redacted_dict`), preventing token leakage via the explorer UI.
- SQL access in all telemetry endpoints uses parameterized queries throughout.
- No `shell=True` subprocess calls; provider CLI adapters use `create_subprocess_exec` safely.
- No secrets committed to the tracked repository.
- Budget enforcement is in place with per-team daily/monthly caps.

---

## Remediation Status

| Finding | Status |
|---------|--------|
| M-1: non-constant-time admin token compare | **Fixed** — `secrets.compare_digest` applied |
| M-2: `/metrics` unauthenticated | **Fixed** — `_admin_auth` added |
| M-3: Dockerfile runs as root | **Fixed** — `USER appuser` added |
| L-1: pip 24.0 CVEs | **Deferred** — build-tool, low runtime risk; upgrade pip in Dockerfile |
| L-2: setuptools 79.0.1 CVEs | **Deferred** — build-tool, low runtime risk; pin setuptools≥84.1.0 |
