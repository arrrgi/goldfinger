---
satisfies: [R1, R2, R3, R5, R6, R7, R8]
---
# gh-59-move-linting-to-arbitre-and-tidy-the-ci.1 Implement Move linting to arbitre and tidy the CI tooling

## Description
TBD

## Acceptance
Every R-ID in the parent spec's ## Acceptance Criteria is satisfied; judge this task against the spec's criteria directly.

## Done summary
Moved workflow linting from jactionlint and zizmor to arbitre 3.0.0 and tidied the CI tooling (R1, R2, R3, R5, R6, R7, R8).

What changed:
- mise.toml: arbitre 3.0.0 replaces jactionlint and zizmor; hk 2.18.0 (first release with the arbitre builtin); `min_version = "2026.12.12"`; the `zizmor-sarif` task became `arbitre-sarif` (exit status 1 means findings, so only a failure to run fails it).
- hk.pkl: package URLs at hk 2.18.0; one arbitre step with `--strict-exit` so warn and info findings still fail lint, as zizmor's did.
- ci.yml: lint and SARIF steps run arbitre online (`ARBITRE_ONLINE` plus the workflow token); the Security job uploads `arbitre.sarif` under category `arbitre`; each mise-action step has `id: mise` and `cache: true`; the Codecov OIDC step and both SARIF uploads run only when `steps.mise.outcome == 'success'` (the Codecov token and failure steps follow from the OIDC step's outcome).
- vulnerability-scan.yml: `cache: true` only; its upload step already uses the default success gating, so R8 holds there with no further change.
- ko in ci.yml and publish-image.yml moves from v0.19.1 to v0.19.2 to equal mise.toml.
- renovate.json: groups `hk` (mise.toml plus both hk.pkl URLs) and `ko` (mise.toml plus the setup-ko version input); a manager for the arbitre pin, because Renovate's mise registry snapshot does not list arbitre and skips it.

Evidence for the pull request:
- R1: `mise run lint` passes (8 steps, arbitre through hk 2.18.0).
- R2: Renovate lookup on a copy with older pins raised one `renovate/hk` branch (mise.toml plus both hk.pkl URLs, 2.17.0 to 2.18.0) and one `renovate/ko` branch (mise.toml plus the setup-ko input), and the arbitre manager raised arbitre updates. Renovate's own replacement code keeps the module names in the hk URLs after the review fix.
- R3: mise 2026.12.12 was published 2026-12-18 16:58 UTC, so mise-action (newest release at least 24 hours old) installs it or newer.
- R5: over 14 recent CI runs, 30 successful installs: 6 cache hits averaged 8.8s, 24 misses averaged 34.7s. A pull request that changes mise.toml misses, and jobs sharing the key race to save it ("Failed to save" is harmless). Decision: keep the cache on.
- R6 (before zizmor was removed, same workflows): zizmor 1.33.1 regular persona 0 findings offline and online; arbitre default 0 findings; zizmor auditor persona 3 `secrets-outside-env` warnings, all 3 also reported by arbitre pedantic (ci.yml:75, ci.yml:84, release.yml:40). Arbitre pedantic adds 25 more with no zizmor equivalent: `mutable-runner-label` for `ubuntu-latest` and `require-shell`. No audit zizmor reports is missing from arbitre.
- R7: no zizmor or jactionlint reference remains outside `.flow/`; the SARIF task exits 0 on findings and the upload then reports them; a failing run (exit 3, bad operand) fails the task.
- R8: not run on Actions (needs a failing install); the conditions are checked by arbitre's step-id validation, which reports nothing.

Follow-ups, not part of this change:
- First arbitre upload opens its findings as new alerts. Zizmor's 129 past analyses stay in code scanning history with no open alerts, and zizmor stops uploading, so nothing needs deleting.
- Once Renovate's mise registry lists arbitre, remove the arbitre manager in renovate.json.
- arbitre pedantic findings (`ubuntu-latest`, missing `shell:`) are optional hardening.

stage: impl-review - ran [codex fan-out of 3, then 1 re-review: NEEDS_WORK then SHIP] (model: gpt-6.2-sol)

stage: plan-sync - skipped(config: planSync.enabled != true)
## Evidence
- Commits: 55088af4abb09f29e1d4e9a9ac687135be31982c, 1f829491c58332ff080e15d0f772ec3d0d54d4b5
- Tests: mise run lint, renovate --platform=local --dry-run=lookup (scratch copy with older pins)
- PRs: