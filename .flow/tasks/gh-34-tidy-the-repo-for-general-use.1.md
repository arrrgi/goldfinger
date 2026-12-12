---
satisfies: [R1, R2, R3, R4, R5, R6, R7, R8, R9]
---
# gh-34-tidy-the-repo-for-general-use.1 Implement Tidy the repo for general use

## Description
TBD

## Acceptance
Every R-ID in the parent spec's ## Acceptance Criteria is satisfied; judge this task against the spec's criteria directly.

## Done summary
Comments, README, Fly.io example and CodeRabbit config tidied for general use. No runtime behaviour, dependency, test assertion or workflow logic changed. R1 to R9 are covered.

R1 comments: shortened in the Go source, five workflows, mise.toml, hk.pkl, rumdl.toml (scaffold template comments removed), .ko.yaml and the Compose and Fly.io examples. Comments that record a real constraint stay, shortened. The mise.toml `trust_policy_excludes` exception for `@yarnpkg/libzip@3.2.2` is a deliberate trust bypass and keeps its comment; it is reported below, not changed. One non-comment line changed in vulnerability-scan.yml: the registry error match now reads its input through a here-string instead of a pipe, because the current shellcheck rejects the pipe (SC2337) and blocks the pre-commit hook. It sorts the three registry outcomes as before (not found: skip, anonymous token 403: skip, network error: fail).

R2 README statements for review (nothing was silently rewritten):
- README line 22 says Goldfinger returns "a plain `404`" for another domain. The response is the embedded HTML 404 page (`Content-Type: text/html`), which the Endpoints table calls "a small 404 page". Imprecise, not false.
- The pinned-version examples (`0.1.0`, `0.1`) are stale: the latest release is 0.2.1, `0.2` and `latest` resolve to it, and `0.1` still resolves to 0.1.0. Not false.
- Unverified from the repository: the Tailscale sign-up page and its "Get OIDC Issuer" button, the Tailscale guide's silence on subdomain tailnet domains, the webfinger.net lookup tool, Chainguard's signed SBOM attestation for the pinned base digest, and Pocket ID's `ANALYTICS_DISABLED`.
- Checked and true: every flag, variable, default and exit code in Settings (run against a built binary); each endpoint's status, headers and body; `rel` filtering; the `Host` header is ignored; the three tag forms and their digests; both attestation commands, the `--signer-workflow` paths for 0.1.0 and later, and the SBOM contents (index, base image, two platform digests; no Go modules); non-root user (uid 65532); Image scan is a required check on main; `docker compose --env-file .env.example config`; Pocket ID key length, `_FILE` variable, `TRUST_PROXY`, `/setup` and `encryption-key-rotate` against its docs; the Fly.io `suspend` and billing statements against its docs.

R3 and R4: the README went from 247 lines and 2,412 words to 225 lines and 2,111 words before the Fly.io paragraph was added; the two subsections that repeated the domain table and a duplicate `docker run` are gone. The README and remaining comments went through the humanizer rules (no dashes, no contrast or closer patterns in added text).

R5 health check: valid. `--healthcheck` GETs `http://127.0.0.1:<port>/healthz`, follows no redirects, times out at 3 seconds, exits 0 on 200 and 1 otherwise, and takes the port from `--port` or `PORT`. `/healthz` returns 200 `ok` for GET and HEAD and 405 for POST. The README description, the Compose service and the Fly.io check agree with this. In the published image the exec-form check `/ko-app/goldfinger --healthcheck` exits 0, Docker reports the Compose service `healthy`, and the image has no shell. No fix was needed.

R6: `.coderabbit.yaml` has `reviews.path_filters: ["!.flow/**"]`. `coderabbit config validate --agent` returns ok against the v2 schema. The CLI's non-interactive path only sets the review style, so the key was added by hand and then validated.

R7 `/ko-app`: the published image's entrypoint is `/ko-app/goldfinger`, so the Compose health check path is correct. That path is ko's fixed layout (the binary lands at `/ko-app/<name>`; ko's documentation names no setting to move it), and the image's PATH includes `/ko-app`. A bare `goldfinger --healthcheck` also exits 0 in the container, so the health check could drop the path if you want it layout-independent. Landing the binary in `/app` would mean leaving ko for a Dockerfile or another builder, which changes the image build, the SBOM and the attestations; out of scope here. Recommendation: keep `/ko-app`.

R8 Fly.io health check against scale to zero (from Fly's documentation; not measured on a live app):
- It does not restart or stop anything. A service-level check only gates routing: a machine that fails it receives no traffic, and with no healthy machine a connection waits for one.
- It should not keep an idle machine awake. Autostop works from traffic the proxy sees, health checks run from the proxy over the private network, and Fly does not list them as load (a self-ping through the public hostname does not prevent autostop either). This is inferred; Fly does not state it for health checks. `auto_stop_machines = "stop"` therefore still applies.
- There is one real tension with the "quick cold start" claim: `grace_period = "5s"` delays the first check after a start, and the proxy routes only to a healthy machine, so a cold start may take about 5 seconds (inferred). Goldfinger answers `/healthz` 19 to 33 ms after launch (measured locally, three runs). Recommendation: lower `grace_period`, for example to `1s`. The value is not changed here; the finding is stated in the `fly.toml` comment and the README.
- `force_https` does not break the check: Fly runs it against the machine directly, and Goldfinger never redirects.

R9 `release.yml` line 67: `uses: $/.github/workflows/publish-image.yml` is valid. GitHub's workflow syntax documentation lists `$/.github/workflows/{filename}` as the recommended way to call a reusable workflow in the same repository, with `./.github/workflows/{filename}` as the other same-repository form; `$/` is not available on GitHub Enterprise Server. The Publish job ran and succeeded in the 0.2.1 release. No change was made. An earlier note in this work called the line a likely bug; that was wrong, and it was withdrawn once the documentation was read.

Follow-ups found, not changed:
- The local shellcheck is newer than the one in CI, so `mise run lint` could fail on SC2337 where CI passed before the here-string change.
- `mise run renovate-validate` prints a `re2` module error and still reports the config valid.
- To run on GitHub Enterprise Server later, `release.yml` would need `./.github/...` instead of `$/`.

stage: impl-review - skipped(policy: risk - comment, documentation and config-key edits; the one executable change is an equivalent shell rewrite checked against the same registry outcomes)
stage: plan-sync - skipped(config: planSync.enabled != true)
## Evidence
- Commits: d1f1cf473b9765f833ba303da5b781ac9f086217
- Tests: mise run lint; Fly.io docs lookups (health checks, autostop, grace period); local readiness timing (3 runs, 19-33 ms); GitHub workflow syntax docs for $/ references
- PRs: