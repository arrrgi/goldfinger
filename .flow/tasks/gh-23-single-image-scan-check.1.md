---
satisfies: [R1, R2]
---
# gh-23-single-image-scan-check.1 Implement Single image scan check

## Description
TBD

## Acceptance
Every R-ID in the parent spec's ## Acceptance Criteria is satisfied; judge this task against the spec's criteria directly.

## Done summary
The image scan matrix job in ci.yml now reports under the single name `Image scan`, with no platform in the name, so the branch policy can require one name.

An earlier commit added a collector job named Image scan that waited for the platform scans. The reviewer found one issue with it, a leg cancelled before a runner might leave a successful result, which GitHub's documentation and three write-ups do not support. The owner then chose to drop the collector and the platform suffix. The spec records the open point: GitHub does not document two same-named jobs of one workflow, so a pull request with a failing platform confirms the name gates the merge before it is required.

stage: impl-review - ran: one reviewer NEEDS_WORK on the collector job (1 finding, unsupported by GitHub's docs); the collector was removed on the owner's decision, so no re-review ran on the final shape (model: gpt-6.2-sol).
OVERRIDDEN: the owner decided to name every platform scan Image scan and to leave out the collector job, after the docs and web checks; the duplicate-name behaviour is unverified and is recorded in the spec.
stage: completion-review - skipped(policy: owner-directed redesign after review; the check is confirmed on a pull request with a failing platform before it is required).
Not run: a live CI run; a platform forced to fail.

stage: plan-sync - skipped(config: planSync.enabled != true)
## Evidence
- Commits: ae468ba56d61a58b4496a42ef7f70314e6a9073c, c5880650dd791ae93ab835730ebbf0f132db63b4
- Tests: mise run lint (zizmor, jactionlint, rumdl, biome)
- PRs: