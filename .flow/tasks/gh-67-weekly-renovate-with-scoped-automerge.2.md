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
TBD

## Evidence
- Commits:
- Tests:
- PRs:
