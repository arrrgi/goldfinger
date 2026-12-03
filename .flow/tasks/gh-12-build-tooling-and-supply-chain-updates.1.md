---
satisfies: [R1, R2, R3, R4, R5, R6]
---
# gh-12-build-tooling-and-supply-chain-updates.1 Implement Build tooling and supply chain updates

## Description
TBD

## Acceptance
Every R-ID in the parent spec's ## Acceptance Criteria is satisfied; judge this task against the spec's criteria directly.

## Done summary
R1: `[hooks] postinstall` in `mise.toml` runs the existing `setup` task after every `mise install`, so mise-action registers the hk hooks in CI too. It skips outside a git work tree, where `hk install` exits 1. Measured: after removing the three `hook.hk-*` git config sections, `mise install` printed `[setup] $ hk install --mise`, restored all six keys and exited 0; the hook command exits 0 in a non-git directory; re-running `hk install --mise` rewrites the same keys.

R2: `.ko.yaml` has `defaultPlatforms` (linux/amd64, linux/arm64) and the publish step drops `--platform`. `--bare`, `--tags`, `--sbom=spdx` and `--sbom-dir` stay on the command line because ko reads no config for them. Measured: `ko build` with no `--platform` built linux/arm64/v8 and linux/amd64 and wrote the index SBOM `goldfinger-index.spdx.json` the attestation step reads.

R3: `config:best-practices` replaces `config:recommended` plus the hand-listed GitHub Actions pinning (it already contains it, and adds Docker digest pinning, config migration, abandonment checks and a minimum release age for npm). Go: `gomodTidy`, `gomodUpdateImportPaths`, and `constraintsFiltering: strict` for gomod. Source: Renovate gomod manager and upgrade best-practices docs. Measured: `mise run renovate-validate` passes; a local dry run extracts the `.ko.yaml` base image digest, the gomod dependencies and the pinned `aquasecurity/trivy-action`.

R4 (Actions review of ci.yml, publish.yml, release.yml). Already good, no change: every action pinned to a commit SHA, top-level `permissions: {}`, `persist-credentials: false`, job timeouts, concurrency groups. Applied: the new per-platform `Image scan` job (R5). Left as is: `uses: $/.github/workflows/ci.yml` in publish.yml is GitHub's self-repository syntax, which zizmor recommends over `./`, and the v0.1.0 publish run executed it. Correction: I first called it a typo and changed it to `./`; lint showed that was wrong, and it is reverted. Follow-ups that need a repository setting or are outside this spec: (1) zizmor auditor persona flags `secrets-outside-env` for `RELEASE_PLEASE_TOKEN` in release.yml; moving it into a protected GitHub environment is a settings change. (2) The `setup-ko` version in publish.yml duplicates the `ko` pin in mise.toml; Renovate updates only the mise one. (3) If branch protection lists required checks, add `Image scan (linux/amd64)` and `Image scan (linux/arm64)`.

R5: Decision: add Trivy, through `aquasecurity/trivy-action` (your call) pinned to the commit of its immutable v0.36.0 release, with Trivy `v0.76.2` set explicitly and tracked by a Renovate regex manager. Reason: govulncheck covers reachable Go vulnerabilities in source, and nothing scanned the shipped image's distroless OS packages or the Go version recorded in the binary. A matrix job builds each release platform with GitHub Actions steps only (`setup-go`, `setup-ko`, then `ko build --tarball`) and feeds the tarball to the Trivy action, with no mise task on that path; every HIGH or CRITICAL finding fails the job, fixed or not (accepted ones go in `.trivyignore`); a failed database download makes Trivy exit non-zero, so it fails closed. publish.yml reuses ci.yml, so a failing scan stops a release before the image is pushed. Cache is off so no cache restores into a release run. Not run: Trivy was not installed locally and the action first runs in CI on the pull request. Measured: the workflow's `ko build --push=false --tarball` command builds linux/amd64 and linux/arm64 tarballs; lint passes (jactionlint, zizmor offline).

R6: Decision: ko keeps creating the SBOM during the image build in publish.yml, and the existing SPDX attestation publishes it. Reason: it names the exact pushed index digest, and no scanner runs in the job that holds packages and id-token write access. The attested index SBOM lists the index, the base image and each platform digest; it has no Go modules or OS packages, and the README now says so. Trivy covers the OS packages and Go modules by scanning the image.

stage: impl-review - ran [3 reviewers, 1 fix pass, 1 re-review] SHIP (model: gpt-6.2-sol)
stage: completion-review - skipped(policy: single-task, per-task SHIP covers spec surface)

stage: plan-sync - skipped(config: planSync.enabled != true)
## Evidence
- Commits: 6f5e134e8a048cc9d439fae7acd6b9d6fc1865d1, a4e084bd4db010f398660c6d8e47332eba966cd9, 4ba21fb8f606f8a9ab097643fa6522614414dae4, ba927eccd0b09605c3ea8f07454e82887fd6d52c, c088b77dc46bc75ef18a888399b666a49062f7ae
- Tests: mise run lint; mise run renovate-validate; ko build --push=false --tarball (amd64 and arm64)
- PRs: