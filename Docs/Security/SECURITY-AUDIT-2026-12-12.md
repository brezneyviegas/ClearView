# ClearView Security Audit — 2026-12-12

**Auditor:** Automated daily audit (Claude Code scheduled task)
**Branch audited:** `main` @ `e8ad2e3`
**Previous report:** `Docs/Security/SECURITY-AUDIT-2026-12-11.md` (PR #102, still open)
**Carried-over deferred findings:** L-1 (chat cookie missing `Secure` flag)

---

## ⚠️ Operational Alert: 102 Unmerged Security Audit PRs

Main has not changed since yesterday's audit (`e8ad2e3`). All four
previously-identified High/Medium findings (H-1 through M-2) remain on
`main` because **none of the 102 accumulated security audit PRs have been
merged**. PRs #1–102 are open with remediations dating back to
`security/audit-2026-06-10`. The fixes from PR #102 (yesterday) are
correct and ready. Recommend merging PR #102 at minimum, then closing
the stale backlog.

---

## Severity Summary

| Severity | Count | Fixed this run | Deferred | Pending prior PR |
|----------|------:|---------------:|---------:|-----------------:|
| High     | 2     | 0              | 0        | 2 (PR #102)      |
| Medium   | 2     | 0              | 0        | 2 (PR #102)      |
| Low      | 1     | 0              | 1        | 0                |
| **Total**| **5** | **0**          | **1**    | **4**            |

No new findings. All open findings originate from the 2026-12-11 audit.

---

## Findings Carried from Previous Audit (Pending PR #102 Merge)

### H-1 · Non-constant-time admin token comparison — timing side-channel

| Field | Value |
|-------|-------|
| **File** | `app/main.py:301` (`_admin_auth`) |
| **Risk** | `token != expected` performs a short-circuit string comparison. An attacker with many requests and sub-millisecond timing resolution can binary-search `CLEARVIEW_ADMIN_TOKEN` one byte at a time, eventually recovering it without brute force. |
| **Remediation** | Replace with `secrets.compare_digest(token, expected)`. Fix is on PR #102. |
| **Status** | ⏳ Fix pending — PR #102 not yet merged. Issue still present on `main`. |

---

### H-2 · Dockerfile runs application as root

| Field | Value |
|-------|-------|
| **File** | `Dockerfile` |
| **Risk** | No `USER` directive; the container process runs as UID 0. Any RCE or path-traversal vulnerability gives the attacker root inside the container. |
| **Remediation** | Add non-root user + `USER` directive before `CMD`. Fix is on PR #102. |
| **Status** | ⏳ Fix pending — PR #102 not yet merged. Issue still present on `main`. |

---

### M-1 · `/metrics` endpoint unauthenticated — leaks team IDs and cost data

| Field | Value |
|-------|-------|
| **File** | `app/main.py:2538` (`metrics`) |
| **Risk** | Exposes `team_id` label values, provider names, cumulative spend totals, and token counts to any client that can reach the service with no authentication. |
| **Remediation** | Add `_admin_auth(request)` gating. Fix is on PR #102. |
| **Status** | ⏳ Fix pending — PR #102 not yet merged. Issue still present on `main`. |

---

### M-2 · docker-compose publishes port on all interfaces (0.0.0.0)

| Field | Value |
|-------|-------|
| **File** | `docker-compose.yml:7` |
| **Risk** | `ports: ["8000:8000"]` binds to `0.0.0.0`, making the gateway reachable from any host on the network, not just localhost. |
| **Remediation** | Change to `"127.0.0.1:8000:8000"`. Fix is on PR #102. |
| **Status** | ⏳ Fix pending — PR #102 not yet merged. Issue still present on `main`. |

---

## Low Findings (Deferred — Carried Over)

### L-1 · Chat session cookie missing `Secure` flag

| Field | Value |
|-------|-------|
| **File** | `app/main.py:2651–2655` (`chat_login`) |
| **Risk** | `set_cookie(… httponly=True, samesite="lax")` does not set `secure=True`. The `cv_session` token may be transmitted over unencrypted connections. |
| **Proposed design** | Add a `CLEARVIEW_SECURE_COOKIES=1` env var (default `0` for dev). When set, pass `secure=True` to `set_cookie`. |
| **Status** | ⏳ Deferred — proposed design above, unchanged from 2026-12-11. |

---

## Minimum Sweep Results (All Clean)

| Check | Result |
|-------|--------|
| Route auth gates | All routes gated or intentionally open with documentation (`/health`, `/v1/models`, `/chat/login`, `/feedback`). `/metrics` unauthenticated — tracked as M-1 above. |
| `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, `yaml.load(` | None found |
| SQL parameterization | `teams.py:218` and `telemetry.py:268-279` use f-strings to assemble code-controlled WHERE/SET clauses only; all user-originated values pass via `?` parameters |
| Tracked secrets (`sk-`, `AKIA`, `ghp_`, `.env`, `.key`, `.pem`) | None found (`.env.example` and `clearview-client.env.example` only) |
| Constant-time comparison | `app/main.py:301` still uses `!=` — tracked as H-1 above |
| Token generation | `secrets.token_hex()` used throughout (no `random` module for security tokens) |
| Dockerfile non-root USER | Missing — tracked as H-2 above |
| docker-compose loopback binding | Still `0.0.0.0` — tracked as M-2 above |
| `pip-audit` CVE scan | **No known vulnerabilities found** |

---

## Positive Observations

- **Injection scan clean.** No `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, or unsafe `yaml.load(` anywhere in Python sources.
- **SQL is parameterized.** All user-originated values use `?` placeholders.
- **Token generation correct.** `secrets.token_hex()` used for all security tokens.
- **No tracked secrets.** Only example files in `git ls-files`; no live-looking keys.
- **Admin endpoints consistently gated.** All `/admin/*` routes call `_admin_auth(request)`.
- **Dependency audit clean.** `pip-audit` reports no known CVEs.

---

## Remediation Status

| ID  | Severity | Description                                 | Status               | Reference |
|-----|----------|---------------------------------------------|----------------------|-----------|
| H-1 | High     | Non-constant-time admin token compare       | ⏳ Pending PR merge  | PR #102   |
| H-2 | High     | Dockerfile runs as root                     | ⏳ Pending PR merge  | PR #102   |
| M-1 | Medium   | `/metrics` unauthenticated                  | ⏳ Pending PR merge  | PR #102   |
| M-2 | Medium   | docker-compose exposes port on 0.0.0.0      | ⏳ Pending PR merge  | PR #102   |
| L-1 | Low      | Chat cookie missing `Secure` flag           | ⏳ Deferred          | Proposed design in L-1 section |

---

*Report generated by automated daily audit. Never includes `.env` contents or database token values.*
