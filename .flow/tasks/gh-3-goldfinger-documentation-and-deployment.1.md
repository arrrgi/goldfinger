---
satisfies: [R1, R2, R3, R4, R5, R6, R7, R8, R9]
---
# gh-3-goldfinger-documentation-and-deployment.1 Implement Goldfinger documentation and deployment examples

## Description
TBD

## Acceptance
Every R-ID in the parent spec's ## Acceptance Criteria is satisfied; judge this task against the spec's criteria directly.

## Done summary
Wrote the documentation and example deployments (R1-R9): a README with the logo header, the problem, the solution, the apex warning, a settings and endpoint reference, and scenarios for local use, Docker Compose with Traefik and Pocket ID, Fly.io and several instances on one host. It also covers checking the endpoint before sign-up, pinning the image version, and verifying the image's attestations. Added `examples/compose/compose.yaml` with `.env.example`, and `examples/fly/fly.toml`. Supporting changes: rumdl no longer checks paragraph or code block line length (the owner's header line already failed the 80-column rule), `.gitignore` covers the generated compose `.env` and `secrets/`, and the spec corrected R6 (the lookup tool is webfinger.net/lookup, not Tailscale's) and the issuer-host rule (it must be the email domain or a subdomain).

Checked against the published image `ghcr.io/arrrgi/goldfinger` (non-root user 65532, entrypoint `/ko-app/goldfinger`): WebFinger, `rel` filtering, 404 and 400 responses, `/healthz`, `--healthcheck`, startup errors, two instances on one host, and `gh attestation verify` for provenance, SBOM and `--signer-workflow`. `docker compose --env-file .env.example config` passes. `fly.toml` parses as TOML and its fields match Fly's reference; `fly config validate` was not run because it needs a Fly login. The full stack was not deployed (HTTP-01 needs public DNS).

stage: impl-review - ran (3 codex reviewers, then 1 re-review; 9 findings, 8 fixed, 1 withdrawn, 1 new carried over) (model: gpt-6.2-sol)

OVERRIDDEN: 1 finding accepted by the owner. The re-review kept one P1 (R3): the compose example exposes Pocket ID's first-administrator setup page publicly until the operator creates the account, and the reviewer wants an allowlist on by default. The owner chose "Keep the warning and optional allowlist": the README warns to create the administrator straight away and the compose file ships commented-out allowlist labels (tested valid when uncommented).

stage: completion-review - skipped(policy: single-task, per-task review covers spec surface)

stage: plan-sync - skipped(config: planSync.enabled != true)
## Evidence
- Commits: c3d764bfd75a0d301e1a97b1c1afc9a08aec445b, 8638e15363555e239c984807d312468fcddc43ec, 9525ab36a82a2e3a480fd56d279d3888620c5dd0, 14a23f8356d0048ab26d930aac3412c415b49034
- Tests: mise run lint, mise run test, docker compose --env-file .env.example config --quiet
- PRs: