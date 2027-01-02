# Security Audit — 2027-01-02

Scope: full codebase; baseline is `SECURITY-AUDIT-2027-01-01.md`.
Method: diff since last audit, plus the standard sweep (auth coverage, injection, secrets, token handling, container/network, dependencies).

## Summary

| Severity | New | Carried over |
|----------|-----|--------------|
| High     | 0   | 0            |
| Medium   | 0   | 2 (M4, M5)   |
| Low      | 0   | 3 (L3, L4, L5) |

`main` is still at `e8ad2e3` (unchanged since the 2026-06-10 audit). No audit remediation branch has been merged, so H1, H2, M1, M2, M3, M6, L1 and L2 remain present on `main`. This branch is based on `security/audit-2027-01-01` (fixes unchanged) and adds today's report only. Earlier audit PRs remain unmerged; **please merge the newest (it contains everything) and close the rest.**

## High
None new. H1 and H2 are fixed on this branch (open on `main` until merged).

## Medium
None new.

## Low
None new.

## Sweep results (all clean)
- Auth: 42 `@app.get/post/delete/put` routes plus `/admin/tune` (`api_route`) and `PATCH /admin/teams/{team_id}` reviewed; no app code changed since the last audit. Admin routes call `_admin_auth`; LLM-facing routes use `_client_key_allowed` / `_resolve_team`; chat routes use `_require_chat_team`. The Anthropic/OpenAI/Gemini compatibility shims (`/v1/messages`, `/v1/responses`, `generateContent`/`streamGenerateContent`) carry no direct gate but delegate to `_handle_chat_completions`, which calls `_client_key_allowed`. Only `/v1/models`, `/health`, `/chat/login`, `/chat/logout` are open, each by design.
- Injection: no `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, `yaml.load`. Subprocess use is `create_subprocess_exec` only. The one f-string SQL interpolates whitelisted columns.
- Secrets: only `.env.example` and `clearview-client.env.example` tracked; no `sk-`, `AKIA`, `ghp_` patterns in tracked files.
- Token handling: `secrets.compare_digest` for admin compare; `secrets` for token generation.
- Container: Dockerfile has `USER clearview`; ollama published on loopback only; ClearView `8000:8000` stays published (mitigated by startup warning from M2).
- Dependencies: `pip-audit` reports no known vulnerabilities.

## Carried over (deferred, need design sign-off)
- **M4** — team tokens stored in plaintext as primary keys. Proposed: store SHA-256 of the token, look up by hash, show plaintext only at creation, with a migration that invalidates or re-hashes existing rows.
- **M5** — no rate limiting on `/chat/login`. Proposed: per-IP sliding-window throttle plus failed-attempt logging.
- **L3** — no CI dependency scanning; recommend a pip-audit CI step.
- **L4** — refusal-marker escalation is spoofable (cost amplification, bounded by budget caps).
- **L5** — `/v1/models` and `/health` unauthenticated by design; no tenant data exposed.

## Positive observations
- SQL parameterized throughout; CLI providers use exec-form subprocess with prompts via stdin.
- Prompt cache keys include `team_id`; Jinja autoescaping on.
- Test suite: 359 passed (2027-01-02 run); pip-audit clean.

## Remediation status
No new findings, no new code fixes. Fixes for H1, H2, M1, M2, M3, M6, L1, L2 are carried from earlier branches. Deferred: M4, M5, L3, L4.
