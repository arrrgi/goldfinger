---
satisfies: [R1, R2, R3, R4, R5, R6, R7, R8, R9, R10, R11, R12, R13, R14, R15, R16]
---
# gh-15-publish-from-the-release-workflow.1 Implement Publish from the release workflow

## Description
TBD

## Acceptance
Every R-ID in the parent spec's ## Acceptance Criteria is satisfied; judge this task against the spec's criteria directly.

## Done summary
Publishing is now a job of release.yml that runs only when release-please created a release, and release-please authenticates with a private GitHub App token so the release pull request's commits are signed and its checks start without approval.

- release.yml: creates an App installation token from the RELEASE_AUTOMATION_CLIENTID variable and RELEASE_AUTOMATION_KEY secret (contents, issues, pull requests write), can be started by hand, and calls publish-image.yml with the tag and commit when a release was created. The personal access token is no longer referenced.
- publish-image.yml (renamed from publish.yml): callable only, no CI gate, checks out the tagged commit, stops when that commit is not the run's commit, computes tags from the release tag, and moves the minor tag and latest only for the newest release. Both attestations and their verification are kept.
- ci.yml: the reuse trigger and its Codecov secret input are removed. README: the release rescan claim is gone and the signer-workflow path is the new file name.

stage: impl-review - ran: round 1 three reviewers NEEDS_WORK (6 findings); two fixed (full tag ref then commit checkout; publish a created release despite a later job failure); round 2 one reviewer NEEDS_WORK on the declined findings #3 alias rollback, #4 provenance commit and #6 legacy tag-triggered publisher; fixed on the person's instruction (newest-release check, commit guard, rename to publish-image.yml); no re-review after those fixes (model: gpt-6.2-sol).
Declined: #5 an already-open unsigned release PR needs a one-time owner cutover step, in the PR body.
Not run: a live release, the first App-created release PR's Verified badge, and whether disabling the old publish.yml survives its deletion. These are the first-release checks in the spec's Parked unknowns.

stage: plan-sync - skipped(config: planSync.enabled != true)
## Evidence
- Commits: f28454499e9d9051be8067b461cd60090135fa25, b54e458847f9939865097c3180c0bd8dcbb4203e, ae8c18d5d9f7c797f3c6d7a786c2f63f4afb0d15
- Tests: mise run lint (zizmor, jactionlint, rumdl, biome)
- PRs: