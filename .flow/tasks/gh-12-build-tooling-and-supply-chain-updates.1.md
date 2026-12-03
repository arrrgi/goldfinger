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

R4 (Actions review of ci.yml, publish.yml, release.yml). Already good, no change: every action pinned to a commit SHA, top-level `permissions: {}`, `persist-credentials: false`, job timeouts, concurrency groups. Applied: publish.yml now builds once, scans each platform in a read-only job and only then tags the release (R5). Left as is: `uses: $/.github/workflows/ci.yml` in publish.yml is GitHub's self-repository syntax, which zizmor recommends over `./`, and the v0.1.0 publish run executed it. Correction: I first called it a typo and changed it to `./`; lint showed that was wrong, and it is reverted. Follow-ups that need a repository setting or are outside this spec: (1) zizmor auditor persona flags `secrets-outside-env` for `RELEASE_PLEASE_TOKEN` in release.yml; moving it into a protected GitHub environment is a settings change. (2) The `setup-ko` version in publish.yml duplicates the `ko` pin in mise.toml; Renovate updates only the mise one. (3) If branch protection lists required checks, add `Image scan (linux/amd64)` and `Image scan (linux/arm64)`.

R5: Decision: add Trivy, through `aquasecurity/trivy-action` (your call) pinned to the commit of its immutable v0.36.0 release, with Trivy `v0.76.2` set explicitly, which Renovate's own github-actions manager tracks. Reason: govulncheck covers reachable Go vulnerabilities in source, and nothing scanned the shipped image's OS packages or the Go version recorded in the binary. Design (revised after the first review, so ko builds once): publish.yml builds and pushes the image once, under a candidate tag `sha-<commit>` only, and attests it; a read-only matrix job then scans that exact digest for each platform with the Trivy action, and only when both scans pass does a last job move the release tags and `latest` onto the same digest with `docker buildx imagetools create`. Every step is a GitHub Actions step, with no mise task on that path. Every HIGH or CRITICAL finding fails the scan job, fixed or not (accepted ones go in `.trivyignore`), and a failed database download makes Trivy exit non-zero, so it fails closed. A failed scan leaves the candidate tag and its attestations in GHCR and no release tag. The scanner runs in a job with no write permission and no signing identity. The ci.yml image job is removed, so pull requests no longer get a Trivy result. Cache is off so no cache restores into a release run. Measured against a local registry: ko pushes only the candidate tag (plus its `.sbom` tags), and `docker buildx imagetools create` then makes the candidate, version and `latest` tags resolve to one digest with both platforms intact. Not run: Trivy was not installed locally, and the scan job (including `TRIVY_PLATFORM` against a multi-platform digest) first runs in CI on a release tag. Lint passes (jactionlint, zizmor, including its auditor persona).

R6: Decision: ko keeps creating the SBOM during the image build in publish.yml, and the existing SPDX attestation publishes it. Reason: it names the exact pushed index digest, and no scanner runs in the job that holds packages and id-token write access. The attested index SBOM lists the index, the base image and each platform digest; it has no Go modules or OS packages, and the README now says so. Trivy covers the OS packages and Go modules by scanning the image.

stage: impl-review - ran [3 reviewers, 1 fix pass, 1 re-review] SHIP (model: gpt-6.2-sol)
stage: completion-review - skipped(policy: single-task, per-task SHIP covers spec surface)

stage: plan-sync - skipped(config: planSync.enabled != true)
## Evidence
- Commits: 6f5e134e8a048cc9d439fae7acd6b9d6fc1865d1, a4e084bd4db010f398660c6d8e47332eba966cd9, 4ba21fb8f606f8a9ab097643fa6522614414dae4, ba927eccd0b09605c3ea8f07454e82887fd6d52c, c088b77dc46bc75ef18a888399b666a49062f7ae
- Tests: mise run lint; mise run renovate-validate; ko build to a local registry then docker buildx imagetools create (candidate and release tags on one digest)
- PRs: