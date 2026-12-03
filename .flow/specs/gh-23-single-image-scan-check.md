# Single image scan check

## Conversation Evidence

> user (turn 1): "we need a small fix to the CI pipeline so there is a singular image scan check instead of two named Image scan checks per platform to add to the mail branch policy"

## Goal & Context

The image scan runs once for each platform, so CI reports two checks, `Image scan (linux/amd64)` and `Image scan (linux/arm64)`. A branch policy requires checks by name, so it would need both names and would break whenever a platform is added or removed. The goal is one check named `Image scan` that stands for the scan on every platform, so the owner can add that one name to the policy for `main`. [paraphrase] [strategy:Automated testing and packaging]

<!-- Source: 40% user / 50% [paraphrase] / 10% [inferred] -->

## Architecture & Data Models

The platform scans keep running in parallel as they do today. Each reports under the same name, `Image scan`, with no platform in it, so the branch policy requires that one name. [paraphrase]

## Edge Cases & Constraints

- GitHub's documentation warns that several jobs with one name can give ambiguous required-check results, and it does not say what happens for two jobs of one workflow. Whether a failing platform scan blocks a required `Image scan` has therefore not been confirmed; it is checked on a pull request where one platform fails, before the name is added to the policy. [inferred]
- No other job in the workflow may use the name `Image scan`. [inferred]
- A platform added to or removed from the scan later changes nothing about the required name. [paraphrase]

## Acceptance Criteria

- **R1:** Every platform scan reports under the single check name `Image scan`, with no platform in the name, so requiring that name gates the merge on the scan for every platform. Errors: a platform scan that fails makes the `Image scan` check fail; this is confirmed on a pull request with a failing platform before the name is required. [paraphrase] [strategy:Automated testing and packaging]
- **R2:** `Image scan` is reported on every pull request and every push to `main` that runs CI, so it can be required on `main`. (No error surface beyond R1.) [inferred]

## Boundaries

- The image scan itself does not change: the same platforms, scanner, severity gate and build. [inferred]
- The other pull request checks do not change. [paraphrase]
- Adding `Image scan` to the required checks on `main` is the repository owner's settings step, done after the check exists, and is not part of this change. [paraphrase]

## Decision Context

Required checks match a job by its name, and a matrix job takes one name per platform. The owner chose to take the platform out of the matrix job's name so every platform reports as `Image scan`, and to leave out a separate job that collects the platform results, which would add a job beside the scans. Rejected: running every platform in one job (the scans run in parallel on purpose). Considered and set aside by the owner's choice: a final job named `Image scan` that depends on the platform scans and fails unless all succeeded, the usual pattern for one required name; GitHub documents that a skipped required check counts as passing, so such a job has to run whatever the scans did. The open point is that GitHub does not document two same-named jobs of one workflow, so the first pull request with a failing platform settles whether the name gates the merge. [paraphrase]
