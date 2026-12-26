---
satisfies: [R6]
---
# gh-67-weekly-renovate-with-scoped-automerge.2 Use the automerge digest and patch presets

## Description
Replace the hand-written digest and patch automerge packageRule in `.github/renovate.json` with the `:automergeDigest` and `:automergePatch` presets in `extends`, as the owner chose. Leave the squash strategy, schedule and everything else unchanged. Verify the resolved config with Renovate's own preset resolver.

## Acceptance
- `extends` lists `:automergeDigest` and `:automergePatch`; no packageRule of this repo enables automerge.
- The resolved config automerges only digest, patch, pin and lockFileMaintenance, with no top-level automerge.
- `mise run renovate-validate` passes and `automergeStrategy` stays `squash`.


## Done summary
Replaced the hand-written digest and patch automerge rule with the `:automergeDigest` and `:automergePatch` presets, as the owner chose.

- R6: Renovate's own preset resolver shows automerge for `digest`, `patch`, `pin` and `lockFileMaintenance` only, with no top-level automerge. The presets also set `separateMinorPatch`, which the owner accepted. The squash strategy and weekly schedule are unchanged.
- `mise run renovate-validate` and `mise run lint` pass, and `mise.lock` is unchanged.
- Review: skipped (policy: ten-line config swap, verified with the resolver, after the first task's three-reviewer SHIP).
- Stability days: descoped by the owner. The resolver confirms a 3-day age rule applies to npm only, so the check would be absent on most PRs.
- `.mise/locks/` stays committed: mise and Renovate docs both say to commit the sidecar with `mise.lock`.

stage: plan-sync - skipped(config: planSync.enabled != true)
## Evidence
- Commits: 14d61d7bb62b061546e48fbc2d86153673640d52
- Tests: mise run renovate-validate, mise run lint
- PRs: