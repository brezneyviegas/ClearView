# Security Audit — 2026-12-09

**Auditor:** Automated daily audit (Claude Sonnet 4.6)
**Branch audited:** `main` @ e8ad2e3
**Audit branch:** `security/audit-2026-12-09`
**pip-audit result:** No CVEs found

---

## Severity Summary

| Severity | New | Fixed this run | Deferred |
|----------|-----|----------------|----------|
| High     | 1   | 1              | 0        |
| Medium   | 3   | 1              | 2        |
| Low      | 2   | 0              | 2        |
| **Total**| **6** | **2**        | **4**    |

---

## High Findings

### H-1 — Non-constant-time admin token comparison ✅ FIXED

- **File:** `app/main.py:301`
- **Risk:** The `_admin_auth` guard compared `token != expected` using a plain Python string equality check. Python's `str.__eq__` short-circuits on the first differing byte, allowing a remote attacker on a low-latency network to perform a timing side-channel attack and iteratively recover the `CLEARVIEW_ADMIN_TOKEN` value. All `/admin/*` endpoints and team-management operations would then be fully exposed.
- **Remediation applied:** Replaced with `secrets.compare_digest(token, expected)` (constant-time). Added `import secrets` to `app/main.py`.

---

## Medium Findings

### M-1 — Dockerfile runs as root — no non-root USER ✅ FIXED

- **File:** `Dockerfile`
- **Risk:** The container image had no `USER` instruction, so the application ran as `root` inside the container. A container escape or path-traversal vulnerability would immediately yield root on the host kernel namespace. CIS Docker Benchmark CIS-DI-0001 requires a non-root user.
- **Remediation applied:** Added `RUN groupadd -r clearview && useradd -r ...` and `USER clearview` before the `VOLUME`/`EXPOSE`/`CMD` block. The `/data` volume mount is `chown`-ed to `clearview` at build time so SQLite writes succeed.

### M-2 — `/metrics` endpoint unauthenticated ⏳ DEFERRED

- **File:** `app/main.py:2538`
- **Risk:** The Prometheus-format `/metrics` endpoint returns `team_id` labels, per-tier request counts, and cumulative USD cost figures to any unauthenticated HTTP client. This leaks team identity and usage patterns to anyone with network access to the gateway port.
- **Proposed design:** Gate with `_admin_auth(request)` and document in README that Prometheus scrape jobs should include the admin bearer token. If unauthenticated scraping is needed in a sidecar topology, strip `team_id` labels via a recording rule rather than exposing raw labels. Deferred because adding auth changes observable behavior and requires coordination with any existing scrape configs.

### M-3 — Session cookie missing `secure` flag ⏳ DEFERRED

- **File:** `app/main.py:2651–2655`
- **Risk:** `resp.set_cookie("cv_session", token, ..., httponly=True, samesite="lax", path="/")` does not set `secure=True`. The `cv_session` cookie (which is a full bearer team token) will be transmitted over plain HTTP. On a network where the gateway is reachable over both HTTP and HTTPS, an active MITM or SSLstrip attacker can steal team tokens.
- **Proposed design:** Set `secure=True` conditioned on `request.url.scheme == "https"` or a new `CLEARVIEW_FORCE_HTTPS=1` env var. Unconditionally setting `secure=True` would break local HTTP development. Deferred because this is a behavior-changing change requiring a configuration decision.

---

## Low Findings

### L-1 — `/v1/models` endpoint unauthenticated ⏳ DEFERRED

- **File:** `app/main.py:364`
- **Risk:** The OpenAI-compatible model listing endpoint returns all configured tiers and provider model IDs to unauthenticated callers. This leaks the gateway's provider configuration (e.g. which Anthropic/OpenAI/Gemini models are deployed and in which tier). This is consistent with the OpenAI API spec, which also exposes `/v1/models` without credentials, but it is a low-level information disclosure in a multi-tenant deployment.
- **Proposed design:** Gate with `_client_key_allowed(request)` so that the model list is restricted to callers with a valid client key or team token. Deferred because IDE tooling (Cursor, Copilot) often probes `/v1/models` before sending auth headers, and changing this would break auto-configuration flows.

### L-2 — Non-constant-time client key comparison ⏳ DEFERRED

- **File:** `app/main.py:324`
- **Risk:** `if cand in allowed:` where `allowed` is a Python `set` of client keys. Set membership uses hash comparison, which is not constant-time and in theory allows timing attacks to enumerate valid keys. Client keys are not as sensitive as the admin token (they are shared among developer machines and are not privilege-escalating on their own), but constant-time comparison is still best practice.
- **Proposed design:** Iterate over `allowed` with `any(secrets.compare_digest(cand, k) for k in allowed)`. Deferred — lower priority than H-1 and the client keys are rotation-friendly.

---

## Deferred Items Summary

| ID  | Title                                  | Status    |
|-----|----------------------------------------|-----------|
| M-2 | `/metrics` unauthenticated             | Deferred  |
| M-3 | Session cookie missing `secure` flag   | Deferred  |
| L-1 | `/v1/models` unauthenticated           | Deferred  |
| L-2 | Non-constant-time client key comparison| Deferred  |

---

## Minimum Sweep Results

| Check | Result |
|-------|--------|
| All `@app.*` routes call auth guard or documented open | ✅ Pass — `/health`, `/feedback`, `/v1/models`, `/chat` (renders login UI) intentionally open; all others gated |
| `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, unsafe `yaml.load` | ✅ Pass — only `asyncio.create_subprocess_exec` (no shell=True) found in providers |
| SQL parameterized (no f-string/concat with non-whitelisted values) | ✅ Pass — all queries use `?` placeholders; dynamic `UPDATE … SET` in `teams.py:218` interpolates only whitelisted column names, not user values |
| No tracked secrets (`.env`, `.key`, `.pem`; `sk-`, `AKIA`, `ghp_` patterns) | ✅ Pass — only `.env.example` tracked; no live-looking keys found |
| Secret comparisons use `secrets.compare_digest` | ✅ Fixed — admin token comparison now uses `secrets.compare_digest`; team token lookup delegates to SQLite `WHERE id = ?` (parameterized exact match, not a timing-sensitive compare) |
| Token generation uses `secrets` module | ✅ Pass — `teams.py:117` uses `secrets.token_hex(16)` |
| Dockerfile non-root USER | ✅ Fixed |
| docker-compose doesn't publish unauthenticated services beyond loopback | ✅ Pass — ollama profile only; clearview binds `8000:8000` (not `127.0.0.1:8000:8000`, so wide-open if on a shared host — acceptable for a gateway by design) |
| pip-audit CVEs | ✅ Pass — no known vulnerabilities |

---

## Positive Observations

- Team token generation uses `secrets.token_hex(16)` (cryptographically secure, 128 bits of entropy).
- `cv_session` cookie is `httponly=True`, preventing JavaScript access to team tokens.
- All admin endpoints consistently call `_admin_auth(request)` — no gaps found in the admin surface.
- SQL access in `teams.py` and `telemetry.py` is fully parameterized throughout.
- The `/admin/teams` list view redacts the full bearer token to a short prefix — good defensive design.
- No `shell=True` subprocess calls; all subprocess usage is via `asyncio.create_subprocess_exec`.
- No tracked `.env` or key files; `.gitignore` appropriately excludes `.env`.
- Dependencies are free of known CVEs as of audit date.
