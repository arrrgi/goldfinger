# Weekly Renovate with scoped automerge and a mise lockfile

## Conversation Evidence

> user (turn 2): "what are the current automerge rules then for the current renovate config?"
> user (turn 4): "check the branch protection settings for the repo and report back if they are configured correctly to properly support automerge"
> user (turn 6): "Check whether mise manager in Renovate now includes arbitre, I think I saw support for it in the last PR to update abitre version"
> user (turn 8): "the project needs some CI changes:"
> user (turn 8): "add mise lock"
> user (turn 8): "remove and validate the custom manager is no longer required for arbitre"
> user (turn 8): "add the "schedule:weekly" to Renovate config so there is a regular update"
> user (turn 8): "allow auto merge in the repo with renovate configured to support squash as the merge strategy"
> user (turn 8): "keep auto merge scoped only to digest and patch updates, don't broaden further"

## Goal & Context

Renovate opens update pull requests at any time, nothing it opens merges without a person, and the repository does not allow GitHub's auto-merge. The owner wants updates to arrive on a regular weekly rhythm, wants only the lowest-risk kinds (digest and patch) to merge themselves, and wants the tools mise installs pinned by a committed lockfile. [paraphrase] [strategy:Automated testing and packaging]

The Renovate config carries a custom manager for arbitre that exists only until Renovate's built-in mise manager reads arbitre. The owner believes that support has arrived; a local Renovate 45.49.6 extraction of `mise.toml` with only the mise manager enabled reads arbitre 3.1.0 as `jdx/arbitre` from GitHub releases, so the custom manager is now redundant. [paraphrase]

<!-- Source: 35% user / 50% [paraphrase] / 15% [strategy] -->

## Architecture & Data Models

Three places hold the behaviour. `.github/renovate.json` decides when Renovate raises pull requests, which updates it merges, and how; `mise.toml` pins the tools that developers, the git hooks and CI all use, and the new `mise.lock` beside it records the resolved versions and checksums of those pins; and a repository setting on GitHub decides whether auto-merge may be switched on for a pull request at all. The setting is not a file in the repository. [paraphrase]

Renovate runs as the hosted GitHub app, so nothing in the repository starts it. CI installs mise tools with `jdx/mise-action` in `ci.yml` and `vulnerability-scan.yml`. `main` requires the checks Lint, Test, Security scans, DCO and Image scan before a merge, requires signed commits and linear history, and requires no approving review. [paraphrase]

## Edge Cases & Constraints

- Renovate's own lockfile maintenance already runs weekly through the `config:best-practices` preset, so `mise.lock` refreshes already arrive on the weekly rhythm; they are a lockfile-maintenance update, which is neither a digest nor a patch update. [inferred]
- Renovate raises pull requests for security vulnerabilities regardless of the schedule, so the weekly schedule delays ordinary updates only. [inferred]
- A digest update is not a pin update: the first pinning of an action or image digest (`pinDigest`) is a separate update type and stays manual. [inferred]
- Digest and patch cover more than GitHub Action digests: Go module patches, mise tool patches (Go itself, golangci-lint, Renovate), and the pinned ko base image digest all become eligible. The owner asked for exactly this scope. [inferred]
- Platform auto-merge merges a pull request only when branch protection is satisfied, so the five required checks remain the gate. The `renovate/stability-days` status and the code scanning statuses are not required checks and stay that way here. [inferred]
- The repository allows squash and rebase merges and no merge commits; a squash merge takes the pull request title as the commit title, which keeps Renovate's conventional-commit titles intact for release-please. [inferred]
- Changing the repository's auto-merge setting needs repository administration rights. If the change is refused, stop and report it; do not work around it. [inferred]
- Renovate updates `mise.lock` only when the mise version it runs supports safe mode (2026.7.12 or newer); otherwise it skips the lockfile and still updates `mise.toml`. `min_version` in `mise.toml` is 2026.12.12. [inferred]

## Acceptance Criteria

- **R1:** A `mise.lock` is committed at the repository root, recording every tool pinned in `mise.toml`, for at least the linux-x64 and macos-arm64 platforms; `mise lock --dry-run` afterwards reports every entry unchanged. Errors: a pinned tool with no lockfile entry fails this; a tool mise cannot lock is named in the pull request instead of being dropped silently. [paraphrase] [strategy:Automated testing and packaging]
- **R2:** With the lockfile in place, `mise install` then `mise run lint` and `mise run test` pass on this machine and leave `mise.lock` unchanged. Errors: no error surface beyond a failing task or a changed lockfile.  [inferred]
- **R3:** Renovate's extraction of `mise.toml` with `mise.lock` present reports a locked version for each tool the lockfile covers. Errors: a pinned tool with a lockfile entry but no locked version fails this. [inferred]
- **R4:** The `arbitre` entry is removed from `customManagers` in `.github/renovate.json`, `mise run renovate-validate` passes, and a Renovate extraction using the repository's config reports arbitre once, from the mise manager, with the `mise.toml` pin as its current value. Errors: arbitre extracted by no manager, or by two, fails this; the hk and ko grouping rules and the other custom managers keep working unchanged. [paraphrase]
- **R5:** `schedule:weekly` is in the `extends` of `.github/renovate.json`, `mise run renovate-validate` passes, and the resolved Renovate configuration shows a weekly schedule. Errors: no error surface beyond a failing validation. [paraphrase]
- **R6:** The `extends` of `.github/renovate.json` include `:automergeDigest` and `:automergePatch`, no `packageRules` entry of its own enables automerge, and the resolved configuration automerges the `digest`, `patch`, `pin` and `lockFileMaintenance` update types only. Minor, major, pinDigest and replacement updates remain manual. Errors: any other update type, manager or package that resolves to automerge fails this. [paraphrase]
- **R7:** The Renovate config sets squash as the automerge strategy. Errors: no error surface beyond R6, since the repository already allows squash merges. [paraphrase]
- **R8:** The repository's auto-merge setting is on, shown by `gh api repos/arrrgi/goldfinger --jq .allow_auto_merge` printing `true`. Errors: a refused change is reported with the reason and the setting is left as it was. [paraphrase]

## Boundaries

- No change to branch protection, rulesets, required checks, or the merge methods the repository allows. [paraphrase]
- Automerge comes only from the `:automergeDigest` and `:automergePatch` presets, with no automerge setting at any wider level, no timezone, no automerge schedule and no pull request or concurrency limits. The stability-days gate is out of scope. [paraphrase]
- No tool or version in `mise.toml` changes; the lockfile records today's pins. No workflow change unless a CI job cannot pass with the lockfile present. [inferred]

## Decision Context

The arbitre custom manager came with its own note to remove it once the built-in manager read arbitre, which is what the owner is acting on. Squash is the merge method the owner named, and its commit title is the pull request title, which release-please reads. Automerge is limited to digest and patch because the owner said not to widen it. The owner then chose the two presets over a hand-written rule to keep the config small, accepting that they also automerge pin and lockFileMaintenance updates and set `separateMinorPatch`. The five existing required checks stay the only gate; the owner descoped a stability-days gate. The `.mise/locks` sidecar directory is committed state, not a cache: mise and Renovate both document committing it with `mise.lock`. [paraphrase]

## Parked unknowns

- Whether the hosted Renovate runs a mise new enough to update `mise.lock` along with a pin bump; the first Renovate pull request that bumps a mise pin after this lands shows it.
- Whether CI's `jdx/mise-action` uses `mise.lock` and its cache without a workflow change; the first CI run on the pull request shows it.
