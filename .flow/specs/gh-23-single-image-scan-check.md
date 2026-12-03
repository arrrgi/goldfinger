# Single image scan check

## Conversation Evidence

> user (turn 1): "we need a small fix to the CI pipeline so there is a singular image scan check instead of two named Image scan checks per platform to add to the mail branch policy"

## Goal & Context

The image scan runs once for each platform, so CI reports two checks, `Image scan (linux/amd64)` and `Image scan (linux/arm64)`. A branch policy requires checks by name, so it would need both names and would break whenever a platform is added or removed. The goal is one check named `Image scan` that stands for the scan on every platform, so the owner can add that one name to the policy for `main`. [paraphrase] [strategy:Automated testing and packaging]

<!-- Source: 40% user / 50% [paraphrase] / 10% [inferred] -->

## Architecture & Data Models

The platform scans keep running in parallel as they do today, and keep their per-platform names, because GitHub adds the matrix values to a matrix job's name whatever the name says. A final CI job named `Image scan`, which is not a matrix job, waits for all of them and reports one result for the whole scan; that is the name the branch policy requires. [paraphrase]

## Edge Cases & Constraints

- GitHub treats a skipped required check as passing, so the single check must run even when a platform scan fails, is cancelled or is skipped, and must itself report failure then. [inferred]
- No platform scan job may use the name `Image scan`; a matrix job named `Image scan` was tried and CI still reported it as `Image scan (linux/amd64)` and `Image scan (linux/arm64)`. [inferred]
- A platform added to or removed from the scan later changes nothing about the required name. [paraphrase]

## Acceptance Criteria

- **R1:** CI reports one check named `Image scan` that passes only when the image scan passed on every platform. Errors: a platform scan that failed, was cancelled or was skipped makes `Image scan` fail; it never reports success while any platform scan did not succeed. [paraphrase] [strategy:Automated testing and packaging]
- **R2:** `Image scan` is reported on every pull request and every push to `main` that runs CI, so it can be required on `main`. (No error surface beyond R1.) [inferred]

## Boundaries

- The image scan itself does not change: the same platforms, scanner, severity gate and build. [inferred]
- The other pull request checks do not change. [paraphrase]
- Adding `Image scan` to the required checks on `main` is the repository owner's settings step, done after the check exists, and is not part of this change. [paraphrase]

## Decision Context

Required checks match a job by its name, and a matrix job takes one name per platform. The first build named the matrix job `Image scan`, and its pull request showed CI still reporting `Image scan (linux/amd64)` and `Image scan (linux/arm64)`, because GitHub appends the matrix values to a matrix job's name. A final job that depends on the platform scans is therefore the only way to get one name. It needs no new action: the job runs whatever the platform scans did and fails unless they all succeeded. Rejected: running every platform in one job (the scans run in parallel on purpose). A reviewer raised that a leg cancelled before it gets a runner might leave a successful result; GitHub's documentation lists `cancelled` as a result and no source supports the claim, so it was accepted as written. [inferred]
