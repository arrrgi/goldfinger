# Build tooling and supply chain updates

## Conversation Evidence

> user (turn 1): "configure Mise to auto-install the Hk hooks"
> user (turn 1): "update the renovate configuration to best practice for Golang and review the Github actions for any recommendations"
> user (turn 1): "use a YML definition for Ko instead of hardcoded shell script values"
> user (turn 1): "investigate adding Trivy for the container image scanning"
> user (turn 1): "decide where the SBOM should be created for the project"
> user (turn 2): "You already confirmed there was no change required to release please so R3 and R4 can be dropped. Create three specs instead"

## Goal & Context

Contributors should get the git hooks without remembering a setup command, and the release pipeline should keep its build settings in one declared file, scan the image it ships, and say where its SBOM comes from. The pipeline today passes `--bare`, `--platform`, `--tags`, `--sbom` and `--sbom-dir` to `ko` from a shell step in the publish workflow, while `.ko.yaml` holds only the base image and one build. The hooks are registered by a separate `mise run setup` task that nothing calls. [paraphrase] [strategy:Automated testing and packaging]

<!-- Source: 50% user / 35% [paraphrase] / 15% [inferred] -->

## Architecture & Data Models

Four files carry the work: `mise.toml` (tool pins and tasks), `.ko.yaml` (image build settings, and the file Renovate's custom manager reads for the base image digest), `.github/renovate.json`, and the three workflows (`ci.yml`, `publish.yml`, `release.yml`). The publish workflow runs the CI workflow as a reusable workflow before it builds. [paraphrase]

## Edge Cases & Constraints

- `.github/workflows/publish.yml` references the reusable workflow as `$/.github/workflows/ci.yml`. That is GitHub's self-repository syntax, which zizmor recommends over `./`, and the v0.1.0 publish run executed it. The Actions review leaves it as it is.
- The `ko` version is pinned twice, in `mise.toml` and in the publish workflow, with a comment saying to keep them equal. [inferred]
- The attestation steps read the SBOM at `sbom/goldfinger-index.spdx.json`. Moving SBOM generation moves that path, and the README's "Verify the image" section describes the SBOM attestation. [inferred]

## Acceptance Criteria

- **R1:** After a fresh clone and `mise install`, the hk git hooks are registered without running `mise run setup`, and running `mise install` again changes nothing. Errors: where hk cannot register hooks (not a git work tree, or `mise install` in CI), tool installation still succeeds and the failure does not stop the job. [paraphrase] [strategy:Automated testing and packaging]
- **R2:** The `ko` build settings that `.ko.yaml` can express (platforms, build flags and any other option `ko` reads from the file) live there, and the publish workflow's `ko build` step drops the matching command-line flags. The image the release publishes keeps the same platforms (`linux/amd64`, `linux/arm64`), bare name, tags and SBOM output. Flags `ko` cannot read from the file stay on the command line and are listed in the done summary. Errors: if `ko` rejects the file, the publish job fails before anything is pushed. [paraphrase]
- **R3:** The Renovate configuration follows current Renovate guidance for Go projects, with each adopted practice traced to Renovate's documentation in the done summary, and still passes `mise run renovate-validate`. After R2, the custom manager still finds and updates the pinned base image digest in `.ko.yaml`. Errors: a configuration the validator rejects fails the check. [paraphrase]
- **R4:** The three workflows are reviewed against current GitHub Actions guidance. Each recommendation is applied or declined, with the reason, in the done summary. `mise run lint` (actionlint and zizmor) passes on the result. Errors: a recommendation that cannot be applied without a repository setting change is listed as a follow-up, not applied. [paraphrase]
- **R5:** A decision on adding Trivy for container image scanning is recorded with its reason. If adopted, the release scans the image it builds before anything is pushed, pins the scanner the way other tools are pinned, states the severity at which a finding fails the release, and states whether a failure to fetch the vulnerability database fails the release. If declined, no workflow changes. Errors: with Trivy adopted, a finding at or above the threshold stops the release before anything is pushed or attested. [paraphrase]
- **R6:** A decision on where the project's SBOM is created (for example at image build by `ko`, by the scanner, or from the source tree) and where it is published is recorded with its reason. The release workflow and the README's "Verify the image" section match the decision, and the SBOM attestation verification in the README still works for a release built from it. Errors: a decision that changes the SBOM path updates the attestation step's input path with it. [paraphrase]

## Boundaries

- The release-please configuration and the changelog are out of scope; the person who asked for this work said no change is needed there.
- No change to the Go application code. [inferred]
- No repository or organisation settings change (branch protection, Actions permissions). [inferred]

## Decision Context

Trivy (R5) and the SBOM location (R6) touch the same publish step, so they share this spec. Adopting Trivy would give a second SBOM source, which is why R6 is decided with R5 in view. The hooks (R1) sit here because they are build-tool configuration in `mise.toml`, like the pinned tools. The other two specs from this batch (server 404 page, docs) do not depend on this one.

Decided after the first build, by the person who asked for this work: nothing reaches GHCR until Trivy has passed, with no new tool. The CI image job builds each platform to a tarball with `ko`, scans it with the Trivy action, and runs on every pull request, so it can block a merge once it is a required check. `publish.yml` reuses it through the checks, then builds again with `ko` and pushes, so a failed scan leaves no candidate tag and no attestation in GHCR. The cost is a second build of each platform, which is a few seconds for this binary. Builds are reproducible, so `publish.yml` compares the platform digests that `ko` writes into the SBOM with the digests the scan checked, and the attestations only happen when they match. That check runs after the push, so in a pipeline bug that made the builds differ, the image would be in GHCR without attestations, and its tags would exist. Pushing the build artifact itself needs a tool `ko` lacks (`skopeo`, `crane`), which was rejected. Go stamps `vcs.modified` into a binary when the checkout has untracked files, which changes the digest, so the CI job writes its tarballs to the runner's temp directory and builds both before Trivy writes its cache into the workspace. Also decided: the project ships one image-level SBOM and no separate application SBOM, because the shipped binary imports no third-party module (the only `go.mod` dependency is test-only, so an SBOM built from `go.mod` would list a module that does not ship). `ko` stays the source of that SBOM. The base image moves from Google's distroless static to Chainguard's static image, pinned by digest, which is also `ko`'s own default; Chainguard publishes signed SPDX, SLSA provenance and apko attestations for that pinned base digest (checked against its registry), so the OS-package list lives there. This SBOM records the base image and `.ko.yaml` pins its digest. Known `ko` quirk: in the index SBOM the base package's `name` carries a synthetic digest that does not exist in the registry, and only `versionInfo` holds the pinned digest; the per-platform SBOMs name the real platform manifest.

## Parked unknowns

- Whether `mise install` can register hooks only inside a git work tree without a custom guard, which the worker settles by running it in a fresh clone and in CI.
