# Security Audit — 2026-12-22

Scope: full codebase (`app/`, `eval/`, Dockerfile, docker-compose.yml, env handling, dependencies).
Method: daily-audit minimum sweep (route auth coverage, injection greps, SQL, tracked secrets, secret comparison, container/network, `pip-audit`) plus diff review against the last audit (2026-12-21).

## Summary

| Severity | New | Carried over (deferred) |
|----------|-----|-------------------------|
| High     | 0   | 0                       |
| Medium   | 0   | 3 (M2 partial, M4, M5)  |
| Low      | 0   | 2 (L3 partial, L4)      |

**No new findings.** `pip-audit`: no known vulnerabilities. Test suite: 359 passed (with the 06-10 fixes applied).

## Baseline note

`main` (e8ad2e3) has had no commits since the 2026-06-10 audit (unchanged on 2026-12-22), so there is no new code to review. The 06-10 remediations (H1, H2, M1, M3, M6, L1, L2) are still **unmerged** into `main`; this branch carries them (cherry-pick) so the PR is self-contained. Audit PRs #92–#112 are duplicates of each other — please merge one and close the rest.

## Sweep results

- **Route auth coverage:** 39 routes in `app/main.py`. Admin routes call `_admin_auth`; `/metrics` gated; `/feedback` calls `_client_key_allowed`; chat/LLM routes go through `_handle_chat_completions` (`_client_key_allowed`); chat data endpoints use `_require_chat_team`. Intentionally open: `/health`, `/v1/models`, `/chat/login`, `/chat/logout`, `/chat` (page shell only).
- **Injection:** no `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, `yaml.load(` (only `create_subprocess_exec`). SQL parameterized.
- **Secrets:** only `.env.example` and `clearview-client.env.example` tracked; no live-looking keys.
- **Token handling:** admin comparison uses `secrets.compare_digest`; `secrets` for token generation.
- **Container/network:** non-root `USER clearview`; ollama published on `127.0.0.1` only; `8000:8000` still published (see M2).
- **Dependencies:** `pip-audit` clean.

## Carried over (deferred — not re-reported as new)

- **M2 — open-by-default posture.** Startup warning and env docs added; compose still publishes `8000:8000`. Proposed: default to `127.0.0.1:8000:8000` or require an admin token when `CLEARVIEW_HOST=0.0.0.0`. Behavior-changing; needs sign-off.
- **M4 — team tokens stored in plaintext as primary keys** (`app/teams.py`). Proposed: store SHA-256, look up by hash, show plaintext once, with migration.
- **M5 — no rate limiting on `/chat/login`.** Proposed: per-IP throttle plus failed-attempt logging.
- **L3 — no CI dependency scanning.** Daily audit runs `pip-audit`; no CI step yet.
- **L4 — refusal-marker escalation spoofable.** Bounded by budget caps.

## Positive observations

- Parameterized SQL; exec-form subprocess with stdin prompts; no tracked secrets; CSPRNG tokens; constant-time admin compare; body-size cap, optional `Secure` cookie, non-root container (via 06-10 fixes).

## Remediation status

No new fixes this run. The unmerged 06-10 fixes (H1, H2, M1, M2-warning, M3, M6, L1, L2) are included in this PR. Resolved on `main` since last report: none.
