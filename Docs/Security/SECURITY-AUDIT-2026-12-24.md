# Security Audit — 2026-12-24

Scope: full codebase; baseline is `SECURITY-AUDIT-2026-06-10.md`.
Method: diff since last audit, plus the standard sweep (auth coverage, injection, secrets, token handling, container/network, dependencies).

## Summary

| Severity | New | Carried over |
|----------|-----|--------------|
| High     | 0   | 0            |
| Medium   | 0   | 2 (M4, M5)   |
| Low      | 1   | 2 (L3, L4)   |

No new code has landed on `main` since the 2026-06-10 audit (HEAD `e8ad2e3`). The 2026-06-10 remediation branch (`security/audit-2026-06-10`, commit `aba4368`) was never merged, so H1, H2, M1, M2, M3, M6, L1 and L2 are still present on `main`. This PR re-applies that commit (cherry-picked unchanged) together with the audit skill and today's report. Prior daily PRs (through 2026-12-23) also remain unmerged; no other changes landed on `main`.

## High
None new. H1 and H2 from 2026-06-10 are fixed in this PR (still open on `main` until merged).

## Medium
None new.

## Low

### L5 — `/v1/models` and `/health` are unauthenticated
`app/main.py`: `list_models()` returns the static virtual-model list and `/health` returns liveness. Neither exposes tenant data or spends provider keys.
**Decision:** documented as intentionally open (client discovery, container healthchecks). No change.

## Sweep results (all clean)
- Auth: LLM-facing routes delegate to `_handle_*` helpers that call `_client_key_allowed` / `_resolve_team`. Only `/v1/models`, `/health`, `/chat/login`, `/chat/logout` are open, each by design.
- Injection: no `shell=True`, `os.system`, `eval(`, `exec(`, `pickle`, or `yaml.load`. The one f-string SQL (`teams.update`) interpolates whitelisted columns only.
- Secrets: only `.env.example` and `clearview-client.env.example` are tracked, and no live-looking keys (`sk-`, `AKIA`, `ghp_`) appear in tracked files.
- Token handling: admin compare uses `secrets.compare_digest` (on this branch); `random` is used only for shadow sampling.
- Container: Dockerfile has `USER clearview` (on this branch); compose publishes ollama on loopback only. ClearView `8000:8000` stays published, mitigated by the startup warning added in M2.
- Dependencies: `pip-audit` reports no known vulnerabilities.

## Carried over (deferred, need design sign-off)
- **M4** — team tokens stored in plaintext as primary keys. Proposed: store SHA-256 of the token, look up by hash, show plaintext only at creation, with a migration that invalidates or re-hashes existing rows.
- **M5** — no rate limiting on `/chat/login`. Proposed: per-IP sliding-window throttle plus failed-attempt logging.
- **L3** — no CI dependency scanning. The daily audit runs pip-audit; a CI step is still recommended.
- **L4** — refusal-marker escalation is spoofable (cost amplification, bounded by budget caps).

## Positive observations
- SQL is parameterized throughout; CLI providers use exec-form subprocess with prompts via stdin.
- Token generation uses `secrets`; prompt cache keys include `team_id`; Jinja autoescaping is on.
- Test suite: 359 passed on this branch; pip-audit: no known vulnerabilities.

## Remediation status
Fixes for H1, H2, M1, M2, M3, M6, L1 and L2 are carried in this PR (from `aba4368`). Deferred: M4, M5, L3, L4.
