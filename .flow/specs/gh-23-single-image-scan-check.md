# Single image scan check

## Conversation Evidence

> user (turn 1): "we need a small fix to the CI pipeline so there is a singular image scan check instead of two named Image scan checks per platform to add to the mail branch policy"

## Goal & Context

The image scan runs once for each platform, so CI reports two checks, `Image scan (linux/amd64)` and `Image scan (linux/arm64)`. A branch policy requires checks by name, so it would need both names and would break whenever a platform is added or removed. The goal is one check named `Image scan` that stands for the scan on every platform, so the owner can add that one name to the policy for `main`. [paraphrase] [strategy:Automated testing and packaging]

<!-- Source: 40% user / 50% [paraphrase] / 10% [inferred] -->

## Architecture & Data Models

The platform scans keep running in parallel as they do today. A final CI job named `Image scan` waits for all of them and reports one result for the whole scan. [paraphrase]

## Edge Cases & Constraints

- GitHub treats a skipped required check as passing, so the single check must run even when a platform scan fails, is cancelled or is skipped, and must itself report failure then. [inferred]
- The single check's name must not match the name of any platform scan, or a required check named `Image scan` could be satisfied by the wrong job. [inferred]
- A platform added to or removed from the scan later changes nothing about the required name. [paraphrase]

## Acceptance Criteria

- **R1:** CI reports one check named `Image scan` that passes only when the image scan passed on every platform. Errors: a platform scan that failed, was cancelled or was skipped makes `Image scan` fail; it never reports success while any platform scan did not succeed. [paraphrase] [strategy:Automated testing and packaging]
- **R2:** `Image scan` is reported on every pull request and every push to `main` that runs CI, so it can be required on `main`. (No error surface beyond R1.) [inferred]

## Boundaries

- The image scan itself does not change: the same platforms, scanner, severity gate and build. [inferred]
- The other pull request checks do not change. [paraphrase]
- Adding `Image scan` to the required checks on `main` is the repository owner's settings step, done after the check exists, and is not part of this change. [paraphrase]

## Decision Context

Required checks match a job by its name, and a matrix job takes one name per platform. Giving both platform jobs the same name was rejected: two checks with one name let a passing platform hide a failing one. Running every platform in one job was rejected because the scans run in parallel on purpose. A final job that depends on the platform scans gives one stable name. It needs no new action: the job runs whatever the platform scans did and fails unless they all succeeded, so no added dependency or tool. [inferred]
