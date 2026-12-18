# Security Audit — 2026-12-18

Scope: full codebase (`app/`, `eval/`, Dockerfile, docker-compose.yml, env handling, dependencies).
Method: minimum sweep from the daily-audit checklist (route auth coverage, injection greps, SQL, tracked secrets, secret comparison, container/network, `pip-audit`) plus diff review against the last audit (2026-06-10).

## Summary

| Severity | New | Carried over (deferred) |
|----------|-----|-------------------------|
| High     | 0   | 0                       |
| Medium   | 0   | 3 (M2 partial, M4, M5)  |
| Low      | 0   | 2 (L3 partial, L4)      |

**No new findings.** `pip-audit`: no known vulnerabilities. Test suite: 359 passed.

## Baseline note (important)

The 2026-06-10 audit branch (`security/audit-2026-06-10`) was **never merged to `main`**, so `main` still carried H1, H2, M1, M3, M6, L1, L2 and did not contain the audit skill or prior report. This run branches off `main` and cherry-picks the 06-10 remediation commit (clean pick, tests green), so merging this PR lands those previously reviewed fixes together with the report. The 2026-06-10 report is preserved alongside this one.

## Sweep results

- **Route auth coverage:** all admin routes call `_admin_auth`; `/metrics` gated (H1 fix); `/feedback` calls `_client_key_allowed`. `/v1/messages`, `/v1/responses`, and the four Gemini routes delegate to `_handle_chat_completions`, which calls `_client_key_allowed`. Intentionally open: `/health`, `/v1/models` (static model list), `/chat/login`, `/chat/logout`, and `/chat` (page shell only; data endpoints use `_require_chat_team`).
- **Injection:** no `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, or `yaml.load(` in tracked Python. SQL unchanged since last audit (parameterized).
- **Secrets:** only `.env.example` and `clearview-client.env.example` are tracked; no live-looking keys (`sk-`, `AKIA`, `ghp_`).
- **Token handling:** admin comparison uses `secrets.compare_digest`; `random` used only for shadow sampling.
- **Container/network:** Dockerfile has non-root `USER clearview`; ollama published on `127.0.0.1` only.
- **Dependencies:** `pip-audit` clean.

## Carried over (deferred — not re-reported as new)

- **M2 — open-by-default posture.** Startup warning and env docs added in the 06-10 fix; compose still publishes `8000:8000`. Proposed design: default compose to `127.0.0.1:8000:8000` or require an admin token when `CLEARVIEW_HOST=0.0.0.0`. Behavior-changing; needs sign-off.
- **M4 — team tokens stored in plaintext as primary keys** (`app/teams.py`). Proposed: store SHA-256 of token, lookup by hash, show plaintext once at creation, with a migration.
- **M5 — no rate limiting on `/chat/login`.** Proposed: per-IP throttle plus failed-attempt logging.
- **L3 — no CI dependency scanning.** Daily audit runs `pip-audit`; a CI step is still absent.
- **L4 — refusal-marker escalation spoofable.** Bounded by budget caps.

## Positive observations

- Parameterized SQL throughout; CLI providers use exec-form subprocess with stdin prompts.
- No tracked secrets; CSPRNG token generation; constant-time admin token compare.
- Body-size cap, optional `Secure` cookie flag, and non-root container now present (via 06-10 fixes).

## Remediation status

No new fixes this run. Previously prepared 06-10 fixes (H1, H2, M1, M2-warning, M3, M6, L1, L2) are included in this PR for the first time on a mergeable branch. Resolved since last report: none newly resolved on `main` (they were unmerged).
