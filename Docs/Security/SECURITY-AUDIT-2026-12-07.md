# Security Audit — 2026-12-07

**Repository:** ClearView (Python/FastAPI LLM gateway)
**Auditor:** Automated daily audit
**Branch audited:** `main` @ `e8ad2e3`
**Previous report:** None (first audit run)

---

## Severity Summary

| Severity | New | Fixed this run | Deferred |
|----------|-----|---------------|----------|
| High     | 1   | 1             | 0        |
| Medium   | 2   | 1             | 1        |
| Low      | 1   | 0             | 1        |

---

## High Findings

### H-1 — Dockerfile runs as root (FIXED)

**File/location:** `Dockerfile` (no `USER` directive)
**Risk:** If the FastAPI process is compromised via any vulnerability, the attacker gains root privileges inside the container. Combined with common container misconfigurations (privileged mode, volume mounts of sensitive paths), this widens blast radius significantly.
**Remediation applied:** Added `useradd appuser` and `USER appuser` before the `CMD` instruction. The `/data` volume directory is `chown`-ed to `appuser` during image build so the DB file remains writable.

---

## Medium Findings

### M-1 — Non-constant-time admin token comparison (FIXED)

**File/location:** `app/main.py:303` (`_admin_auth`)
**Risk:** The comparison `token != expected` is a standard Python string equality check, which short-circuits on the first mismatched byte. When `CLEARVIEW_ADMIN_TOKEN` is set and the service is network-accessible, a timing oracle allows an attacker to recover the token one character at a time by measuring response latency across many requests.
**Remediation applied:** Replaced with `secrets.compare_digest(token, expected)`, which runs in constant time regardless of where the strings first differ. Added `import secrets` to the module imports.

### M-2 — `/metrics` endpoint exposes usage data without authentication (DEFERRED)

**File/location:** `app/main.py:2538` (`metrics` route)
**Risk:** The Prometheus `/metrics` endpoint returns per-tier/provider/status/team counters, cumulative cost totals, output token counts, and drift percentages to any unauthenticated HTTP caller. When ClearView is on a shared network this leaks operational and billing telemetry.
**Proposed design:** Gate with `_admin_auth` when `CLEARVIEW_ADMIN_TOKEN` is set, while providing a separate `CLEARVIEW_METRICS_TOKEN` env var so a Prometheus scraper can be granted narrow access without the full admin credential. Deferred because adding auth to an existing metrics endpoint is a potentially breaking change for running scrapers.

---

## Low Findings

### L-1 — `/v1/models` lists configured model tiers without authentication (DEFERRED)

**File/location:** `app/main.py:364` (`list_models` route)
**Risk:** The endpoint returns all configured virtual model names and underlying provider models to any caller. This discloses which LLM providers and tiers are active on the instance. The OpenAI API specification leaves this endpoint open by design; protecting it would break IDE clients (Continue, Cline, Cursor).
**Proposed design:** Accept this risk as a known trade-off of the OpenAI-compatibility surface. Document in SECURITY.md that the model list is considered public information. If confidentiality of provider configuration is required, deploy ClearView behind a network boundary or VPN.

---

## Minimum Sweep Results

| Check | Result |
|-------|--------|
| All `@app.*` routes call `_admin_auth`, `_client_key_allowed`, `_resolve_team`, or `_require_chat_team`, or have a documented reason to be open | **Pass** — 15 `/admin/*` routes gated by `_admin_auth`; 6 client-facing routes gated by `_client_key_allowed`+`_resolve_team`; `/chat/*` gated by `_require_chat_team`; `/health`, `/v1/models`, `/metrics`, `/feedback` are intentionally open (see findings M-2, L-1) |
| `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, `yaml.load` | **Pass** — none found in `app/` |
| SQL parameterization (no f-string interpolation of user-controlled values) | **Pass** — `app/teams.py:218` and `app/telemetry.py:268,275` use f-strings only for hardcoded WHERE/SET clause structure; all user-supplied values go through `?` placeholders |
| No tracked secrets (`.env`, key files, live-looking API keys) | **Pass** — no `.env`, `.key`, `.pem` files tracked; no `sk-`, `AKIA`, `ghp_` patterns in tracked files |
| Secret comparisons use `secrets.compare_digest` | **Fixed** — M-1 above |
| Token generation uses `secrets` module | **Pass** — `teams.py:117` uses `secrets.token_hex(16)`; `chat.py:62` uses `secrets.token_hex(8)` |
| Dockerfile has non-root `USER` | **Fixed** — H-1 above |
| docker-compose does not publish unauthenticated services beyond intended scope | **Pass** — port 8000 is intentionally published for LLM gateway access; ollama only enabled under `--profile local` |
| pip-audit CVE scan | **Pass** — 0 CVEs found across all 97 installed packages |

---

## Deferred Items Carried Over

None — this is the first audit run.

---

## Positive Observations

- Team tokens generated with `secrets.token_hex(16)` (128 bits of entropy) — excellent.
- Admin endpoints consistently gated; `_admin_auth` gracefully degrades to open in dev mode (no token set) while enforcing in production.
- Cookie-based chat auth uses `httponly=True, samesite="lax"` — good XSS/CSRF posture.
- No use of `shell=True`, `os.system`, `eval`, `exec`, or `pickle` anywhere in the codebase.
- All SQL queries use parameterized `?` placeholders for values; f-strings only interpolate hardcoded structural fragments.
- No tracked secrets or key files found.
- Full pip-audit scan clean.

---

## Remediation Status

| ID  | Description | Status |
|-----|-------------|--------|
| H-1 | Dockerfile non-root USER | **Fixed** on `security/audit-2026-12-07` |
| M-1 | `_admin_auth` timing-safe comparison | **Fixed** on `security/audit-2026-12-07` |
| M-2 | `/metrics` unauthenticated | **Deferred** — proposed design above |
| L-1 | `/v1/models` unauthenticated | **Deferred** — accepted trade-off (OpenAI compat) |
