# ClearView Security Audit — 2026-12-11

**Auditor:** Automated daily audit (Claude Code scheduled task)
**Branch audited:** `main` @ `e8ad2e3`
**Previous report:** None (first audit)
**Carried-over deferred findings:** None

---

## Severity Summary

| Severity | Count | Fixed this run | Deferred |
|----------|------:|---------------:|---------:|
| High     | 2     | 2              | 0        |
| Medium   | 2     | 2              | 0        |
| Low      | 1     | 0              | 1        |
| **Total**| **5** | **4**          | **1**    |

---

## High Findings

### H-1 · Non-constant-time admin token comparison — timing side-channel

| Field | Value |
|-------|-------|
| **File** | `app/main.py:301` (`_admin_auth`) |
| **Risk** | `token != expected` performs a short-circuit string comparison. An attacker with many requests and sub-millisecond timing resolution can binary-search `CLEARVIEW_ADMIN_TOKEN` one byte at a time, eventually recovering it without brute force. |
| **Remediation** | Replace with `secrets.compare_digest(token, expected)`. |
| **Status** | ✅ Fixed — `import secrets` added; comparison changed to `secrets.compare_digest`. |

---

### H-2 · Dockerfile runs application as root

| Field | Value |
|-------|-------|
| **File** | `Dockerfile` |
| **Risk** | No `USER` directive; the container process runs as UID 0. Any RCE or path-traversal vulnerability in the app gives the attacker root inside the container, reducing the isolation benefit of containerisation and enabling trivial escape via misconfigured mounts. |
| **Remediation** | Create a non-root system user and switch to it before the `CMD`. |
| **Status** | ✅ Fixed — `RUN adduser … appuser` + `USER appuser` added; `/data` chown'd so the volume remains writable. |

---

## Medium Findings

### M-1 · `/metrics` endpoint unauthenticated — leaks team IDs and cost data

| Field | Value |
|-------|-------|
| **File** | `app/main.py:2538` (`metrics`) |
| **Risk** | The Prometheus `/metrics` endpoint exposes `team_id` label values, provider names, cumulative spend totals, and token counts to any client that can reach the service — no bearer token required. An attacker or competing tenant on a shared network can enumerate team identifiers and infer usage patterns. |
| **Remediation** | Add `_admin_auth(request)` to the handler (guarded by `CLEARVIEW_ADMIN_TOKEN`; dev mode stays open). Requires adding `request: Request` to the function signature. |
| **Status** | ✅ Fixed — `request: Request` parameter added; `_admin_auth(request)` called at top of handler. |

---

### M-2 · docker-compose publishes port on all interfaces (0.0.0.0)

| Field | Value |
|-------|-------|
| **File** | `docker-compose.yml:7` |
| **Risk** | `ports: ["8000:8000"]` binds to `0.0.0.0`, making the gateway reachable from any host on the network, not just localhost. If `CLEARVIEW_ADMIN_TOKEN` and `CLEARVIEW_CLIENT_KEYS` are unset (the documented dev default), the service and its admin endpoints are fully open to the LAN. |
| **Remediation** | Change to `"127.0.0.1:8000:8000"` so the port is loopback-only by default; operators who need LAN/WAN access can override explicitly in their environment. |
| **Status** | ✅ Fixed. |

---

## Low Findings (Deferred)

### L-1 · Chat session cookie missing `Secure` flag

| Field | Value |
|-------|-------|
| **File** | `app/main.py:2651–2655` (`chat_login`) |
| **Risk** | `set_cookie(… httponly=True, samesite="lax")` does not set `secure=True`. When the service is accessed over plain HTTP (common in local dev and some internal deployments), the browser will send the `cv_session` token over unencrypted connections, enabling passive interception. |
| **Proposed design** | Add a `CLEARVIEW_SECURE_COOKIES=1` env var (default `0` for dev). When set, pass `secure=True` to `set_cookie`. Alternatively, proxy via nginx/Caddy with TLS and configure the cookie there. No mechanical fix applied because unconditionally adding `secure=True` would break local HTTP dev mode — this change needs operator sign-off on the deployment model. |
| **Status** | ⏳ Deferred — proposed design above. |

---

## Positive Observations

- **Token generation is correct.** `cv_team_` tokens use `secrets.token_hex(16)` (`app/teams.py:117`) and `cv_chat_` IDs use `secrets.token_hex(8)` (`app/chat.py:62`). No use of `random` for security-sensitive tokens.
- **No tracked secrets or key files.** `git ls-files` finds only `.env.example` and `clearview-client.env.example`; neither contains live-looking keys.
- **Injection scan clean.** No `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, or unsafe `yaml.load(` in any Python source. CLI providers use `asyncio.create_subprocess_exec` (argument list, not shell string).
- **SQL is parameterized.** All SQLite queries pass user-originated values via `?` placeholders; f-strings are used only to assemble fixed WHERE-clause fragments from code-controlled literals.
- **Dependency audit clean.** `pip-audit` reports no known CVEs in the installed dependency set.
- **Admin endpoints consistently gated.** All `/admin/*` routes call `_admin_auth(request)` at entry. `/chat/*` endpoints that mutate state call `_require_chat_team(request)`.
- **Team token redaction.** `_team_to_redacted_dict` truncates the token to an 18-char prefix in list responses, preventing operator log / shoulder-surf exposure.
- **Cookie hygiene.** `httponly=True` and `samesite="lax"` are set on the session cookie (H2/CSRF mitigation in place, though `Secure` flag is deferred above).

---

## Remediation Status

| ID  | Severity | Description                                 | Status    | Commit |
|-----|----------|---------------------------------------------|-----------|--------|
| H-1 | High     | Non-constant-time admin token compare       | ✅ Fixed  | This PR |
| H-2 | High     | Dockerfile runs as root                     | ✅ Fixed  | This PR |
| M-1 | Medium   | `/metrics` unauthenticated                  | ✅ Fixed  | This PR |
| M-2 | Medium   | docker-compose exposes port on 0.0.0.0      | ✅ Fixed  | This PR |
| L-1 | Low      | Chat cookie missing `Secure` flag           | ⏳ Deferred | See proposed design in L-1 |

---

*Report generated by automated daily audit. Never includes `.env` contents or database token values.*
