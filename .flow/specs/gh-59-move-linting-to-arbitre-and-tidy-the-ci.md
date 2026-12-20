# Move linting to arbitre and tidy the CI tooling

## Conversation Evidence

> user (turn 1): "we've landed a stable version but there is housekeeping and some exploration to do"
> user (turn 1): "jactionlint has now been renamed to arbitre and is potentially equal or more feature rich than zizmor. I want to understand any caveats to switching and whether it will add more complexity to the CI pipeline as it stands"
> user (turn 1): "at the very least we need to bump jactionlint 2.x now to arbitre 3.0 in the mise config"
> user (turn 1): "the renovate config is not aligning the hk config file with the version in mise, this should align"
> user (turn 1): "the min_version for mise should be set to what is currently available on this machine"
> user (turn 1): "I can't tell if packages are being cached after mise installs them, let's review whether it's necessary in the pipeline, and use context7 to find the current version documentation on setting this up if it would benefit"
> user (turn 2): "some GitHub actions which also have corresponding tools don't meet version alignment, Renovate would ideally be configured to group these updates together when the opportunity exists to prevent the drift observed"
> user (turn 2): "If mise action fails, then nothing else should really be allowed to continue. We won't continue with R4."
> user (turn 2): "The decision is landed to move to arbitre"
> user (turn 3): "update the GH-59 spec to fix the pipeline problem by failing fast when the mise install actions don't exit clean, so Linting, Testing and Security are never attempted with missing tools"

## Goal & Context

The first stable version has shipped, and this is the tooling housekeeping that follows. jactionlint, the workflow linter pinned in `mise.toml`, has been renamed arbitre (v3), and Renovate's update to it (PR #54) fails in all three CI jobs that install tools. The owner has decided to move to arbitre. [paraphrase] [strategy:Automated testing and packaging]

The owner's first request compared arbitre with zizmor, which audits the same workflows for security. This spec reads "move to arbitre" as arbitre taking over both jobs, so it replaces zizmor as well as jactionlint. [inferred]

Three smaller problems ride along. The hk config pins a different hk release than `mise.toml`. The ko pin in two workflows differs from the ko pin in `mise.toml`. `mise.toml` sets no minimum mise version. The owner also asked whether mise's tool cache earns its place in CI. [paraphrase]

<!-- Source: 55% user / 30% [paraphrase] / 15% [inferred] -->

## Architecture & Data Models

The same tools run in three places: a developer's machine, the git hooks, and CI. `mise.toml` pins the tool versions and defines the tasks; `hk.pkl` defines the lint steps that `mise run lint` and the hooks call; `.github/renovate.json` decides which of these pins Renovate keeps current. `hk.pkl` names the hk release in its package URL, so the hk version lives in two files. The ko version lives in `mise.toml` and in the `version` input of the setup-ko action in `ci.yml` and `publish-image.yml`. [paraphrase]

In `ci.yml`, the Lint and Security jobs run zizmor today: Lint through the hk step with a token that turns its online audits on, Security through a task that writes SARIF for code scanning. [paraphrase]

The Lint, Test and Security jobs of `ci.yml`, and the Go code job of `vulnerability-scan.yml`, each install their tools with `jdx/mise-action` before they use them. In `ci.yml`, two later steps depend on files an earlier step writes: the Codecov uploads on `coverage.out`, and the code scanning uploads on `govulncheck.sarif` and `zizmor.sarif`. The image scan jobs install no tools through mise. [paraphrase]

## Edge Cases & Constraints

- hk's `arbitre` builtin first ships in hk 2.18.0; hk 2.17.0, the current pin, has only the `jactionlint` builtin, which runs a `jactionlint` binary that arbitre does not install. Moving to arbitre therefore also moves hk. [inferred]
- mise refuses the jactionlint 3.1.0 release because it is signed by the renamed `jdx/arbitre` workflow, and the `jactionlint` tool entry expects the old repository's identity. Pinning the `arbitre` tool is the fix; pinning `jactionlint` at v2 would only keep the old name. [inferred]
- arbitre 3.1.0 exists (published 2026-12-18) but this machine's mise hides it under its minimum release age. The owner asked for 3.0, so the pin is 3.0.0 and Renovate proposes later versions. [inferred]
- mise-action installs the newest mise release that is at least 24 hours old, so CI used mise 2026.12.11 on 2026-12-19 and does not have 2026.12.12 (published 2026-12-18 16:58 UTC) until that day passes. A minimum version of 2026.12.12 would fail CI until then unless the action's `version` input names it. [inferred]
- A tool release younger than this machine's minimum release age may be refused when pinned; check each new pin installs here before relying on it. [inferred]
- Upload steps that run after a failed test or scan, as the Codecov step's comment says they should, must keep doing so. Only the case where the install failed and nothing was produced changes. [paraphrase]
- arbitre runs offline unless asked, where zizmor goes online whenever it finds a token. Keeping the audits CI runs today means turning arbitre's online checks on in CI. [inferred]
- arbitre exits 1 on findings even with `--format sarif`, where the zizmor task is told not to fail on findings. The SARIF step must not stop the job before the upload. [inferred]
- arbitre reports to code scanning under its own tool name and category, so GitHub opens its findings as new alerts and keeps the zizmor analyses, which hold no alerts, as history. [inferred]
- This repo has no `zizmor.yml` and no jactionlint config, baseline or ignore comments, so nothing needs translating. [inferred]

## Acceptance Criteria

- **R1:** `mise.toml` pins arbitre at 3.0.0 in place of jactionlint, and `mise run lint` checks the workflows with arbitre through hk and passes. No `jactionlint` pin, hk step or comment remains. Errors: the install does not fail with the signer-identity error that PR #54 shows. [paraphrase] [strategy:Automated testing and packaging]
- **R2:** The hk version in `hk.pkl` equals the hk pin in `mise.toml`, at a release whose builtins include arbitre, and the ko version in `ci.yml` and `publish-image.yml` equals the ko pin in `mise.toml`. Renovate raises one grouped update for each such pair, so a GitHub Action that carries a tool version moves together with the pin of that tool elsewhere. Errors: a Renovate change that moves one side of a pair and not the other is the failure this removes; today hk differs (2.11.1 in `hk.pkl`, 2.17.0 in `mise.toml`) and so does ko (v0.19.1 in the workflows, 0.19.2 in `mise.toml`). [paraphrase] [strategy:Automated testing and packaging]
- **R3:** `mise.toml` sets `min_version` to the mise version on this machine, 2026.12.12, and CI installs a mise that satisfies it. Errors: an older mise is refused by mise itself, and CI never fails on this setting. [paraphrase] [inferred]
- **R5:** The CI configuration states whether the mise tool cache is on, using mise-action's documented cache inputs, and the choice is supported by hit and install-time numbers from recent runs, recorded in the pull request. Errors: if the cache is kept, a cache that never hits is not kept. [paraphrase] [inferred]
- **R6:** Before zizmor is removed, the workflows are checked by arbitre (default and pedantic profiles) and by zizmor side by side. The differences and any audit that zizmor reports and arbitre does not are listed in the pull request. [paraphrase]
- **R7:** zizmor is retired: `mise.toml`, `hk.pkl`, the mise tasks and the workflows keep no zizmor pin, step, task or token variable. The Lint job still fails on workflow findings, and the Security job still uploads workflow findings to code scanning as SARIF, now from arbitre, with the online checks on. Errors: a job that fails on findings still reaches its SARIF upload. [inferred] [strategy:Automated testing and packaging]

- **R8:** When a mise install step does not exit clean, nothing after it in that job runs that uses the tools or the files they would produce, so the Lint, Test and Security jobs are never attempted with missing tools and each reports the install failure alone. This holds for every job that installs through mise-action, in `ci.yml` and in `vulnerability-scan.yml`. Errors: after a failed install the Codecov steps and their final failure step, and the code scanning uploads, are skipped; after a failed test or scan step they still run. [paraphrase] [strategy:Automated testing and packaging]

## Boundaries

- No change to what the application does, to how the container image is built or scanned, or to the release workflow. [inferred]
- The image scan jobs and the other jobs keep running when a mise install fails in a different job; R8 limits what runs inside the job whose install failed. [inferred]
- The zizmor analyses already in GitHub code scanning stay as history; deleting them is optional and only possible through the API. [inferred]

## Decision Context

Arbitre is the rename of jactionlint and v3 is a rewrite in Rust. Its documentation states that every rule, finding, flag and config key keeps its name and only the tool name changes, so the jactionlint move is a rename plus the hk change in R2. The owner has decided to move to arbitre. [paraphrase]

R4 (skip the later steps of a job when the mise install fails) was first dropped by the owner and then asked for again as a fail-fast fix, now R8; the R4 ID is not reused. The PR #54 run showed the cause: the Codecov steps and the code scanning uploads use `!cancelled()`, so they ran after the install failed and reported "No coverage reports found" and "Path does not exist". The owner called the image scans continuing while Lint, Test and Security fail technically fine, so R8 stops at the job whose install failed and does not cancel other jobs. That scope is read from "never attempted with missing tools"; a wider rule that cancels the whole run on one failed install is not in this spec. [inferred]

arbitre has a rule for each zizmor 1.33.1 audit, under the same ID except two. That is why R7 can retire zizmor, and R6 checks the claim on this repo's workflows before the removal. Its own pipeline guidance adds one mise install and one command per job, the shape the jobs already have. [inferred]

On the cache, mise-action turns it on by default (`cache: true`, saving after install). In the recent runs the entry for the key made from `mise.toml` is about 370 MB, a pull request that changes `mise.toml` (every Renovate bump) cannot hit it, and the three jobs that share one key race to save it. The documented inputs are `cache`, `cache_save`, `cache_key_prefix` and `cache_save_post`. The decision itself waits on the numbers in R5. [inferred]

## Resolved via Research

- hk's arbitre builtin: added in hk 2.18.0 (changelog entries for hk pull requests 2095 and 2096); 2.17.0 has none.
- mise-action cache inputs and defaults, and mise's `min_version` (a plain version string, or a table with `hard` and `soft`): from the current docs through context7.
- arbitre against zizmor: arbitre's documentation pages on migrating from jactionlint (v3), on zizmor parity and on CI.

## Parked unknowns

- How Renovate matches the package URL in `hk.pkl` and the `version` input of the setup-ko action, and whether its built-in managers already read the latter. Resolved by reading the current Renovate docs through context7 before writing the rules.
