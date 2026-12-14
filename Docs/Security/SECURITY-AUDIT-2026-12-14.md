# ClearView Security Audit — 2026-12-14

**Auditor:** Automated daily audit (Claude Code)
**Branch audited:** `main` → `security/audit-2026-12-14`
**Previous report:** None (inaugural audit)
**Deferred items carried over:** None

---

## Severity Summary

| Severity | New | Fixed in this PR | Deferred |
|----------|-----|-----------------|----------|
| High     | 1   | 1               | 0        |
| Medium   | 3   | 2               | 1        |
| Low      | 2   | 0               | 2        |
| Info     | 1   | 0               | 1        |

---

## High Findings

### H-1 · Dockerfile runs container as root — FIXED

**File/location:** `Dockerfile` (entire image)
**Risk:** If the Python process or any dependency is exploited, the attacker gains root inside the container. Combined with a volume mount to `/data`, a compromised process could overwrite any file accessible from that mount. Container breakout primitives (kernel exploits, runc bugs) also have higher impact when already running as root.
**Remediation applied:** Added a `clearview` system user and `USER clearview` directive before the final CMD. The `/data` volume directory is `chown`-ed to that user at build time.

```dockerfile
RUN adduser --disabled-password --gecos '' clearview \
    && mkdir -p /data && chown clearview /data
USER clearview
```

---

## Medium Findings

### M-1 · Non-constant-time admin token comparison — FIXED

**File/location:** `app/main.py:299` — `_admin_auth()`
**Risk:** `token != expected` is a string comparison that short-circuits on the first differing byte, creating a timing oracle. An attacker on the same LAN or with many parallel requests could statistically distinguish correct prefix bytes and brute-force the `CLEARVIEW_ADMIN_TOKEN` character-by-character.
**Remediation applied:** Replaced with `secrets.compare_digest(token, expected)`, which runs in constant time regardless of how many bytes match.

### M-2 · `/metrics` Prometheus endpoint unauthenticated — FIXED

**File/location:** `app/main.py:2538` — `GET /metrics`
**Risk:** The endpoint returns counters grouped by `tier`, `provider`, `status`, and `team_id` label tuples, plus total spend and token counts. This leaks the operator's LLM provider mix, spending rate, team identifiers, and error patterns to any unauthenticated caller. In a network-accessible deployment (see L-1) this is externally reachable.
**Remediation applied:** Added `_admin_auth(request)` as the first statement in the handler (and added `request: Request` to the signature). Protected by `CLEARVIEW_ADMIN_TOKEN` when set; remains open in dev mode (no token configured) for Prometheus scraper convenience.

### M-3 · `cv_session` cookie missing `secure=True` — DEFERRED

**File/location:** `app/main.py:2651` — `chat_login` / `resp.set_cookie`
**Risk:** The session cookie is set with `httponly=True` and `samesite="lax"` but no `secure=True`. Without `secure=True`, the browser will transmit the cookie over plain HTTP, enabling a network attacker to steal the team bearer token from an HTTP request (e.g., HTTP redirect before HTTPS, or a misconfigured load balancer).
**Proposed design:** Add `secure=True` unconditionally, or add an env var `CLEARVIEW_COOKIE_SECURE` (default `1` in production, `0` for local HTTP dev) and pass it as the `secure` argument. A simple approach:
```python
secure = os.environ.get("CLEARVIEW_COOKIE_SECURE", "1") != "0"
resp.set_cookie("cv_session", token, ..., secure=secure, httponly=True, ...)
```
**Not fixed now:** Hardcoding `secure=True` breaks HTTP-only local dev (the cookie is never sent back), which is the dominant use-case described in the README. Needs operator awareness and env-var scaffolding.

---

## Low Findings

### L-1 · docker-compose publishes port 8000 on all interfaces — DEFERRED

**File/location:** `docker-compose.yml:8` — `ports: - "8000:8000"`
**Risk:** Binds to `0.0.0.0:8000`, making the service reachable on every network interface of the host. In a cloud VM or shared host this can expose the API to the public internet or to co-tenants. Even with `CLEARVIEW_CLIENT_KEYS` set, the admin and metrics endpoints (before M-2 fix) were open.
**Proposed design:** Change to `"127.0.0.1:8000:8000"` as the default; document that operators override this for multi-host setups. For the ollama service, the same loopback binding applies.
**Not fixed now:** The docker-compose file is a convenience wrapper; operators running in production should use a reverse proxy (nginx/Caddy) in front of ClearView and not expose it directly. The behavior change would break docker-only single-machine setups without explanation.

### L-2 · `GET /v1/models` and `GET /health` unauthenticated — DEFERRED (INFO)

**File/location:** `app/main.py:364` (`GET /v1/models`), `app/main.py:2413` (`GET /health`)
**Risk:** `/v1/models` returns the full list of underlying provider model IDs (e.g., `anthropic/claude-opus-4-7`, `openai/gpt-4o`), revealing the operator's provider configuration to any caller. `/health` is a pure liveness probe with no sensitive data.
**Proposed design:** Gate `/v1/models` with `_client_key_allowed(request)` so that only callers with valid client keys can enumerate models. Leave `/health` open (standard practice for liveness probes).
**Not fixed now:** OpenAI-compatible clients (VS Code Copilot, Continue, etc.) call `GET /v1/models` to populate model pickers and may not send credentials on that request. Gating it would break those integrations without additional configuration.

---

## Minimum Sweep Results

| Check | Result |
|-------|--------|
| All `@app.get/post/delete` routes call an auth helper or are documented open | Pass — all admin routes call `_admin_auth`; all `/chat/*` data routes call `_require_chat_team`; `/v1/*` client routes call `_client_key_allowed` + `_resolve_team`; `/metrics` fixed (M-2); open routes documented above (L-2) |
| `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, unsafe `yaml.load` | None found |
| SQL parameterization | Pass — all queries use `?` placeholders; f-string SQL fragments (`{where}`, `{', '.join(sets)}`) interpolate only hardcoded column-name strings, never user-controlled values |
| Tracked secrets (`.env`, `.key`, `.pem` files; `sk-`, `AKIA`, `ghp_` patterns) | None found |
| Secret comparisons use `secrets.compare_digest` | Fixed (M-1); token generation already used `secrets.token_hex` throughout |
| Dockerfile non-root `USER` | Fixed (H-1) |
| docker-compose loopback binding | Deferred (L-1) |
| pip-audit CVEs | No known vulnerabilities found |

---

## Positive Observations

- All subprocess calls use `asyncio.create_subprocess_exec` (not `shell=True`) in every provider CLI adapter.
- Team tokens are generated with `secrets.token_hex(16)` (32 hex chars), providing 128 bits of entropy.
- Conversation IDs use `secrets.token_hex(8)`, preventing enumeration.
- Budget enforcement and tier-gating are applied server-side before upstream dispatch, not relying on client claims.
- The `/admin/teams` list endpoint redacts the full bearer token, returning only an 18-char prefix — preventing token leakage through operator logs.
- `httponly=True` and `samesite="lax"` on the session cookie are correct and reduce XSS and CSRF exposure.
- No `eval()`, `exec()`, `pickle`, or `yaml.load(Loader=None)` in any app code.

---

## Remediation Status

| ID | Description | Status |
|----|-------------|--------|
| H-1 | Dockerfile non-root USER | Fixed — `security/audit-2026-12-14` |
| M-1 | Constant-time admin token compare | Fixed — `security/audit-2026-12-14` |
| M-2 | `/metrics` auth gate | Fixed — `security/audit-2026-12-14` |
| M-3 | `cv_session` cookie `secure=True` | Deferred — needs env-var design |
| L-1 | docker-compose all-interface binding | Deferred — needs operator docs |
| L-2 | `/v1/models` model enumeration | Deferred — breaks OpenAI client compat |
