---
satisfies: [R1, R2, R3, R4, R5, R6, R7, R8]
---
# gh-67-weekly-renovate-with-scoped-automerge.1 Implement Weekly Renovate with scoped automerge and a mise lockfile

## Description
TBD

## Acceptance
Every R-ID in the parent spec's ## Acceptance Criteria is satisfied; judge this task against the spec's criteria directly.

## Done summary
Added `schedule:weekly`, a digest-and-patch-only automerge rule with the squash strategy, and a committed `mise.lock` with its `npm:renovate` sidecar. Removed the arbitre custom manager, which the built-in mise manager now covers. Turned on the repo auto-merge setting.

- R1-R3: `mise.lock` covers all 11 pins on 7 platforms. `mise lock --dry-run` reports 0 of 77 entries changing, and install, lint and test leave it unchanged. Renovate 45.49.6 reports a locked version for every pin.
- R4: arbitre is extracted once, by the mise manager. `renovate-validate` passes.
- R5-R7: the schedule resolves to Mondays 00:00-03:59 UTC. One automerge rule matches `digest` and `patch`. `automergeStrategy` is `squash`.
- R8: `allow_auto_merge` is true on REST and GraphQL.
- Review: codex, three reviewers (correctness, contracts, integration), all SHIP, no findings.
- Known limits: the local Renovate validator falls back from RE2 to JS RegExp, as it did before the lockfile. Two spec unknowns (hosted Renovate updating `mise.lock`, CI `mise-action` honoring it) show up only on the first PR and the first Renovate bump.

stage: plan-sync - skipped(config: planSync.enabled != true)
## Evidence
- Commits: f47ef4f3016b8e02f517c86836be134f5802741a
- Tests: mise run lint, mise run test
- PRs: