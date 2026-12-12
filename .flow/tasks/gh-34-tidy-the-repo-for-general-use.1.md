---
satisfies: [R1, R2, R3, R4, R5, R6, R7]
---
# gh-34-tidy-the-repo-for-general-use.1 Implement Tidy the repo for general use

## Description
TBD

## Acceptance
Every R-ID in the parent spec's ## Acceptance Criteria is satisfied; judge this task against the spec's criteria directly.

## Done summary
Comments, README and CodeRabbit config tidied for general use. No runtime behaviour, dependency, test assertion or workflow logic changed. R1 to R7 are covered.

R1 comments: shortened in the Go source, five workflows, mise.toml, hk.pkl, rumdl.toml (scaffold template comments removed), .ko.yaml and the Compose and Fly.io examples. Comments that record a real constraint stay, shortened. The workaround comments removed or trimmed: the release.yml note about the old publish.yml path, and ci.yml wording about matrix naming. The mise.toml `trust_policy_excludes` exception for `@yarnpkg/libzip@3.2.2` is a deliberate trust bypass and keeps its comment; it is reported below, not changed. One non-comment line changed in vulnerability-scan.yml: the registry error match now reads its input through a here-string instead of a pipe, because the current shellcheck rejects the pipe (SC2337) and blocks the pre-commit hook. It sorts the three registry outcomes as before (not found: skip, anonymous token 403: skip, network error: fail).

R2 README statements for review (nothing was silently rewritten):
- README line 22 says Goldfinger returns "a plain `404`" for another domain. The response is the embedded HTML 404 page (`Content-Type: text/html`), which the Endpoints table calls "a small 404 page". Imprecise, not false.
- The pinned-version examples (`0.1.0`, `0.1`) are stale: the latest release is 0.2.1, `0.2` and `latest` resolve to it, and `0.1` still resolves to 0.1.0. Not false.
- Unverified from the repository: the Tailscale sign-up page and its "Get OIDC Issuer" button, the Tailscale guide's silence on subdomain tailnet domains, the webfinger.net lookup tool, Chainguard's signed SBOM attestation for the pinned base digest, and Pocket ID's `ANALYTICS_DISABLED`.
- Checked and true: every flag, variable, default and exit code in Settings (run against a built binary); each endpoint's status, headers and body; `rel` filtering; the `Host` header is ignored; the three tag forms and their digests; both attestation commands, the `--signer-workflow` paths for 0.1.0 and later, and the SBOM contents (index, base image, two platform digests; no Go modules); non-root user (uid 65532); Image scan is a required check on main; `docker compose --env-file .env.example config`; Pocket ID key length, `_FILE` variable, `TRUST_PROXY`, `/setup` and `encryption-key-rotate` against its docs; the Fly.io `suspend` and billing statements against its docs.

R3 and R4: the README went from 247 lines and 2,412 words to 225 lines and 2,111 words; the two subsections that repeated the domain table and a duplicate `docker run` are gone. The README and remaining comments went through the humanizer rules (no dashes, no contrast or closer patterns in added text).

R5 health check: valid. `--healthcheck` GETs `http://127.0.0.1:<port>/healthz`, follows no redirects, times out at 3 seconds, exits 0 on 200 and 1 otherwise, and takes the port from `--port` or `PORT`. `/healthz` returns 200 `ok` for GET and HEAD and 405 for POST. The README description, the Compose service and the Fly.io check agree with this. In the published image the exec-form check `/ko-app/goldfinger --healthcheck` exits 0, Docker reports the Compose service `healthy`, and the image has no shell. No fix was needed.

R7 `/ko-app`: the published image's entrypoint is `/ko-app/goldfinger`, so the Compose health check path is correct. That path is ko's fixed layout (the binary lands at `/ko-app/<name>`; ko's documentation names no setting to move it), and the image's PATH includes `/ko-app`. A bare `goldfinger --healthcheck` also exits 0 in the container, so the health check could drop the path if you want it layout-independent. Landing the binary in `/app` would mean leaving ko for a Dockerfile or another builder, which changes the image build, the SBOM and the attestations; out of scope here. Recommendation: keep `/ko-app`.

R6: `.coderabbit.yaml` has `reviews.path_filters: ["!.flow/**"]`. `coderabbit config validate --agent` returns ok against the v2 schema. The CLI's non-interactive path only sets the review style, so the key was added by hand and then validated.

Follow-ups found, not changed:
- release.yml line 67 reads `uses: $/.github/workflows/publish-image.yml`. The Publish job ran and succeeded in the 0.2.1 release run, but the documented local form is `./.github/workflows/publish-image.yml`.
- The local shellcheck is newer than the one in CI, so `mise run lint` can fail on SC2337 where CI passes.
- `mise run renovate-validate` prints a `re2` module error and still reports the config valid.

stage: impl-review - skipped(policy: risk - comment, documentation and config-key edits; the one executable change is an equivalent shell rewrite checked against the same registry outcomes)
stage: plan-sync - skipped(config: planSync.enabled != true)
## Evidence
- Commits: 187fbe5cdecd66a1d5f911e6fb0f10cedecf7772
- Tests: mise run lint; mise run build; mise run test (go test -race -tags integration ./...); built binary run against the README endpoints; docker compose service healthy; gh attestation verify on latest
- PRs: