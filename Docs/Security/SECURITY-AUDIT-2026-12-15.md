# Security Audit — 2026-12-15

**Repository:** ClearView (Python/FastAPI LLM gateway)
**Auditor:** Automated daily audit (Claude Code)
**Branch audited:** `main` @ `e8ad2e3`
**Previous report:** None (first audit)

---

## Severity Summary

| Severity | New | Deferred from prior | Fixed this run |
|----------|-----|---------------------|----------------|
| High     | 1   | —                   | 1              |
| Medium   | 3   | —                   | 0 (deferred)   |
| Low      | 2   | —                   | 0 (deferred)   |

---

## High Findings

### H-1 — Non-constant-time admin token comparison (FIXED)

**File:** `app/main.py:300`
**Risk:** `_admin_auth` compared the incoming bearer token to `CLEARVIEW_ADMIN_TOKEN` using Python's `!=` operator, which short-circuits on the first differing byte. This enables a remote timing oracle: an attacker sending many requests with different token prefixes can recover the admin token byte-by-byte without network noise.
**Remediation:** Replaced `token != expected` with `not secrets.compare_digest(token, expected)`. Added `import secrets` to the module imports.
**Status: FIXED in this run.**

---

## Medium Findings

### M-1 — Dockerfile runs as root

**File:** `Dockerfile`
**Risk:** The image has no `USER` directive, so the FastAPI process runs as UID 0 inside the container. If the application is compromised (e.g. via a path traversal or deserialization bug in a dependency), the attacker has root inside the container, lowering the bar for container-escape exploits.
**Remediation:** Add a non-root user before `CMD`:
```dockerfile
RUN adduser --disabled-password --gecos "" appuser
USER appuser
```
Note: the `/data` volume must be `chown`-ed to the new UID, so this needs a small migration or a startup-entrypoint script.
**Status: DEFERRED** — requires volume-permission coordination. Proposed: add a `docker-entrypoint.sh` that `chown`s `/data` as root then `exec`s as `appuser`.

### M-2 — `/metrics` endpoint unauthenticated

**File:** `app/main.py:2538`
**Risk:** The Prometheus `/metrics` endpoint exposes `team_id` label values in `clearview_requests_total`. Those `team_id` values are the `cv_team_<hex>` Bearer tokens used by team clients. An unauthenticated caller on the network can harvest all active team tokens from the metrics page.
**Remediation:** Add `_admin_auth(request)` to the `metrics()` handler, or at minimum strip `team_id` from the Prometheus label set and move it to a separate admin-only endpoint.
**Status: DEFERRED** — adding auth here is a breaking change for existing Prometheus scrape configs. Recommend stripping `team_id` from the label (a backward-compatible change) in a follow-up PR.

### M-3 — docker-compose publishes port 8000 to all interfaces

**File:** `docker-compose.yml:8`
**Risk:** `ports: - "8000:8000"` binds to `0.0.0.0`, so the gateway is reachable from any host on the network, not just the local machine. When `CLEARVIEW_ADMIN_TOKEN` and `CLEARVIEW_CLIENT_KEYS` are unset (the default for local dev), all endpoints are open to the network.
**Remediation:** Change to `"127.0.0.1:8000:8000"` for local dev, or document that operators must configure auth tokens before exposing to a network.
**Status: DEFERRED** — behavior-changing for multi-host setups (e.g. ollama on a separate machine). Will add a warning comment to docker-compose.yml and README in a follow-up.

---

## Low Findings

### L-1 — `cv_session` cookie missing `Secure` flag

**File:** `app/main.py:2651–2655`
**Risk:** The session cookie is set with `httponly=True, samesite="lax"` but no `secure=True`. If the server is ever accessed over plain HTTP (e.g. behind a misconfigured reverse proxy), the team token is transmitted in cleartext.
**Remediation:** Add `secure=True` to `set_cookie`. Gate on a `CLEARVIEW_COOKIE_SECURE` env var so local HTTP dev isn't broken.
**Status: DEFERRED** — currently localhost-focused; would break plain HTTP dev setups without the env-var gate.

### L-2 — `/v1/models` unauthenticated

**File:** `app/main.py:364`
**Risk:** The models list exposes the full provider/model/tier structure to any caller without authentication, which reveals the operator's routing configuration.
**Remediation:** Call `_client_key_allowed(request)` at the top of `list_models()` when `CLEARVIEW_CLIENT_KEYS` is set.
**Status: DEFERRED** — intentionally open for IDE/client auto-discovery (OpenAI-compatible clients require this endpoint without auth). Document as a known accepted risk.

---

## Carried-Over Deferred Items

None (first audit).

---

## Minimum Sweep Results

| Check | Result |
|-------|--------|
| All `/admin/*` routes call `_admin_auth` | PASS — all 13 admin routes gated |
| `/v1/chat/completions` calls `_client_key_allowed` + `_resolve_team` | PASS |
| `/chat/*` routes call `_require_chat_team` (except `/chat` page and `/chat/login`) | PASS |
| `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, `yaml.load` | PASS — none found |
| SQL parameterization: f-strings only for static column names, values as `?` params | PASS |
| Tracked secrets (`.env`, `.key`, `.pem` files) | PASS — none tracked |
| Live-looking keys (`sk-`, `AKIA`, `ghp_`) in tracked files | PASS — none found |
| Token generation uses `secrets` module | PASS — `secrets.token_hex()` in `teams.py` and `chat.py` |
| `pip-audit` CVEs | PASS — no known vulnerabilities |

---

## Positive Observations

- All admin endpoints consistently gated by `_admin_auth`; chat endpoints consistently gated by `_require_chat_team`.
- Token generation uses `secrets.token_hex()` throughout — cryptographically strong.
- No `shell=True` subprocess calls; no `eval`/`exec`; no `pickle` deserialization.
- SQL queries consistently parameterized — f-strings used only for static WHERE-clause scaffolding, never to interpolate user values directly into query text.
- No API keys, PEM files, or `.env` files tracked in git.
- `httponly=True` on session cookie prevents JS token theft.
- Budget enforcement and team tier-gating enforce multi-tenant isolation at the application layer.
- `pip-audit` returned zero CVEs against the declared dependency set.

---

## Remediation Status

| ID  | Description                              | Status   | PR / Branch |
|-----|------------------------------------------|----------|-------------|
| H-1 | Non-constant-time admin token compare    | FIXED    | This PR     |
| M-1 | Dockerfile runs as root                  | Deferred | —           |
| M-2 | `/metrics` exposes team tokens           | Deferred | —           |
| M-3 | docker-compose binds to all interfaces   | Deferred | —           |
| L-1 | Cookie missing `secure` flag             | Deferred | —           |
| L-2 | `/v1/models` unauthenticated             | Deferred | —           |
