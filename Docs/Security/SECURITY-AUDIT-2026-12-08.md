# Security Audit — 2026-12-08

**Repository:** ClearView (Python / FastAPI LLM gateway)
**Auditor:** Automated daily audit
**Branch audited:** `main` (HEAD `e8ad2e3`)
**Audit branch:** `security/audit-2026-12-08`

---

## Severity Summary

| Severity | New | Fixed this run | Deferred |
|----------|-----|----------------|----------|
| High     | 1   | 1              | 0        |
| Medium   | 2   | 1              | 1        |
| Low      | 2   | 0              | 2        |

**CVEs (pip-audit):** 0 known vulnerabilities found.

---

## Findings

### HIGH

#### H-1 — Non-constant-time admin token comparison [FIXED]

| Field | Detail |
|-------|--------|
| File | `app/main.py:299` |
| Risk | Timing oracle allows an attacker to brute-force the `CLEARVIEW_ADMIN_TOKEN` one character at a time by measuring response latency differences. Affects every admin endpoint when the token is configured. |
| Remediation | Replace `token != expected` with `not secrets.compare_digest(token, expected)`. Added `import secrets` to the module. |
| Status | **Fixed in this run.** |

---

### MEDIUM

#### M-1 — Dockerfile runs as root (no non-root USER) [FIXED]

| Field | Detail |
|-------|--------|
| File | `Dockerfile` |
| Risk | Container process runs as UID 0. If the app is compromised (e.g. via a malicious provider response parsed unsafely), the attacker gains root within the container, making escape or lateral movement easier. |
| Remediation | Added `RUN useradd -r -u 1001 clearview && mkdir -p /data && chown clearview:clearview /data` and `USER clearview` before the `VOLUME` directive. New named volumes created from this image will be owned by the `clearview` user. |
| Status | **Fixed in this run.** |

#### M-2 — `/metrics` endpoint is unauthenticated [DEFERRED]

| Field | Detail |
|-------|--------|
| File | `app/main.py:2538` |
| Risk | The Prometheus `/metrics` endpoint exposes operational data including provider names, tier routing distribution, team IDs, and accumulated cost counters without any authentication. An external observer can enumerate internal architecture (which AI providers are in use, how many teams exist, approximate traffic volume). |
| Remediation | Gate `/metrics` with `_admin_auth(request)` or a separate `CLEARVIEW_METRICS_TOKEN` env var, consistent with the existing admin-token pattern. Alternatively, do not publish `ports: 8000:8000` to the external interface in production docker-compose (use a separate internal metrics scrape path). |
| Status | **Deferred** — requires a decision on whether to use the existing `CLEARVIEW_ADMIN_TOKEN` for metrics or introduce a separate token; either approach is a minor behavior change for existing Prometheus scrapers. |

---

### LOW

#### L-1 — Session cookie missing `secure=True` flag [DEFERRED]

| Field | Detail |
|-------|--------|
| File | `app/main.py:2651` |
| Risk | The `cv_session` cookie (which carries the full `cv_team_*` bearer token) is set without `secure=True`. Browsers will transmit it over plain HTTP connections, enabling token theft via network interception on non-TLS deployments. |
| Remediation | Add `secure=True` to `resp.set_cookie(...)`. Gate it on a `CLEARVIEW_COOKIE_SECURE` env var (default `True` in production, `False` for local dev) so local HTTP development still works. |
| Status | **Deferred** — the app is typically run locally over HTTP; a blanket `secure=True` would break the default dev setup. Needs a config flag. |

#### L-2 — docker-compose publishes Ollama on 0.0.0.0:11434 (local profile) [DEFERRED]

| Field | Detail |
|-------|--------|
| File | `docker-compose.yml:21` |
| Risk | When running with `--profile local`, Ollama binds to all interfaces on port 11434. Any host on the same network can query Ollama directly, bypassing ClearView's auth and budget controls. |
| Remediation | Change `"11434:11434"` to `"127.0.0.1:11434:11434"` so the port is only reachable from localhost. The ClearView container can still reach Ollama via the internal Docker network using `OLLAMA_BASE_URL=http://ollama:11434`. |
| Status | **Deferred** — the `local` profile is intended for single-machine dev; changing the bind address is low-risk but should be verified not to break any CI or integration setup. |

---

## Minimum Sweep Results

| Check | Result |
|-------|--------|
| All `@app.get/post/delete` routes call `_admin_auth`, `_client_key_allowed`, `_resolve_team`, or `_require_chat_team` — or have documented reason to be open | ✓ Pass — `/health`, `/v1/models`, `/feedback`, and the Gemini/Anthropic/OpenAI compat shims are intentionally open (client-facing or health-check). `/metrics` noted as M-2. |
| `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, `yaml.load` | ✓ None found. `create_subprocess_exec` used in CLI adapters (safe). |
| SQL parameterization — no f-string/concat with non-whitelisted values | ✓ All dynamic WHERE clauses use `?` placeholder binding; f-strings inject only static clause text, never user values. |
| Tracked secrets (`.env`/`.key`/`.pem` files, live-looking keys) | ✓ None found. |
| Token generation uses `secrets` module | ✓ `app/teams.py:117` uses `secrets.token_hex(16)`. |
| Secret comparisons use `secrets.compare_digest` | Fixed (H-1). |
| Dockerfile non-root USER | Fixed (M-1). |
| docker-compose unauthenticated services beyond loopback | M-2 (metrics), L-2 (ollama). |
| pip-audit CVEs | ✓ No known vulnerabilities. |

---

## Positive Observations

- **Parameterized SQL throughout:** All 10+ SQLite query sites in `main.py` build WHERE clauses dynamically but always bind values via `?` parameters — no SQL injection surface.
- **`secrets.token_hex` for team tokens:** Team bearer tokens (`cv_team_*`) are generated with 128 bits of cryptographic randomness.
- **Team token redaction in list API:** `_team_to_redacted_dict` truncates the token to an 18-char prefix in the listing response, preventing token leakage via the admin UI.
- **`create_subprocess_exec` over `shell=True`:** All three CLI provider adapters (`claude_cli`, `codex_cli`, `gemini_cli`) use `asyncio.create_subprocess_exec` with separate argument lists, eliminating shell injection risk.
- **Budget caps enforced before upstream call:** Daily/monthly spend caps are checked before each request is forwarded, limiting runaway cost from a compromised client key.
- **HttpOnly cookie:** The `cv_session` cookie is set with `httponly=True`, blocking JavaScript access.

---

## Deferred Items Carried Forward

| ID | Description | First seen |
|----|-------------|------------|
| M-2 | `/metrics` endpoint unauthenticated | 2026-12-08 |
| L-1 | Session cookie missing `secure=True` | 2026-12-08 |
| L-2 | docker-compose Ollama binds 0.0.0.0:11434 | 2026-12-08 |

---

## Remediation Status

| Finding | Commit |
|---------|--------|
| H-1 `secrets.compare_digest` for admin token | This PR |
| M-1 Dockerfile non-root USER | This PR |
