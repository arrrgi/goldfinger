# Goldfinger documentation and deployment examples

## Conversation Evidence

> user (turn 4): "We should provide an example fly.toml just so I know how this service could be configured standalone, with the recommended settings for a quick cold start on request to the service."
> user (turn 4): "Our docs should also be clear that this is unsuitable for hosting on a domain which serves a website at the domain apex because the service will be listening there already and we're not building a reverse proxy."
> user (turn 4): "The pattern is to provide one TLD for OIDC (Webfinger and the PocketID app), and it can be the identify provider for another domains services that use custom OIDC."
> user (turn 4): "a separate project combining PocketID, S3 backing and our GHCR container definition will deploy these services together."
> user (turn 5): "I think a good example would include Traefik, PocketID and our Go service"
> user (turn 5): "If it's where the service should be hosted geographically then for now use whatever region definition is within or closest to Australia"
> user (turn 6): "In your Docker Compose example you can use `ghcr.io/arrrgi/goldfinger`"
> user (turn 7): "The Traefik layout should be two-host with `oidc.<domain>`"
> user (turn 12): "The Traefik example can use HTTP-01 challenge"
> user (strategy interview): "Providing the problem definition, answering how Goldfinger solves that and sharing how to use the app in a small set of scenarios in the documentation"
> user (spec amendment 1): "Use latest in the usage examples but make a note for users that version pinning is best practice"
> user (spec amendment 2): "Add a short verify the image section to the docs"
> user (spec amendment 3): "I have included an unstaged SVG file in the assets directory, it is the logo and header for the README"

## Goal & Context

Operators and self-hosters need to understand the problem Goldfinger solves, see how to run it, and avoid the one deployment mistake the design makes easy: placing it on an apex that already serves a website. This spec covers the README and two example configurations, a Docker Compose stack and a standalone Fly.io app. Both are illustrations. A separate project combining PocketID, S3 backing, and the published image does the real deployment.

<!-- Source: 60% user / 30% [paraphrase] / 10% [inferred] -->

## Architecture & Data Models

The compose example runs three services on one network. Traefik terminates TLS and routes by host. The apex host goes to Goldfinger and the `oidc.<domain>` host goes to PocketID. PocketID's issuer URL is `https://oidc.<domain>`, which is the value Goldfinger serves. [paraphrase]

## Edge Cases & Constraints

- PocketID's `TRUST_PROXY` setting takes proxy IP addresses or CIDR ranges, not a boolean. The compose network therefore has a fixed subnet so the value is stable. [inferred]
- PocketID requires `ENCRYPTION_KEY` (at least 16 bytes) and accepts `ENCRYPTION_KEY_FILE` for Docker secrets. [inferred]
- Goldfinger's image has no shell, so its compose health check uses the binary's `--healthcheck` flag. [inferred]
- Fly's `suspend` mode is not guaranteed to resume, discards its snapshot on every deploy, and can lose a few log lines. `stop` is the simpler default. [inferred]
- Tailscale requires the WebFinger host to be the domain of the sign-up email. The issuer URL can be a different host, but Goldfinger requires that host to be the email domain or a subdomain of it. [inferred]

## Acceptance Criteria

- **R1:** The README opens with the logo and header image `assets/goldfinger-logo.svg`, then states the problem, how Goldfinger solves it, the settings reference (flags, variables, defaults), and a small set of usage scenarios: running locally with flags and checking it with `curl`, the compose stack, a standalone Fly app, and several instances on one host. Errors: no error surface beyond the examples in R3 to R5. [paraphrase] [strategy:Documentation]
- **R2:** The README states that Goldfinger cannot share a host, such as a domain apex, with a website, because it listens on the whole origin and does not reverse proxy. It recommends one dedicated domain for OIDC, hosting WebFinger and PocketID, which can act as the identity provider for services on other domains. It also shows a subdomain, such as `id.example.com`, as the way to keep a website on the apex: the administrator email is then on that subdomain, Goldfinger answers only that exact domain, and the README makes no claim about how Tailscale itself treats a subdomain beyond its guide. [paraphrase]
- **R3:** The compose example runs Traefik, PocketID (`ghcr.io/pocket-id/pocket-id`), and Goldfinger (`ghcr.io/arrrgi/goldfinger`). Traefik uses the HTTP-01 challenge, routes the apex host to Goldfinger and `oidc.<domain>` to PocketID, and redirects HTTP to HTTPS. [paraphrase]
- **R4:** In the compose example, PocketID sets `APP_URL`, a `TRUST_PROXY` CIDR that matches the fixed subnet, the encryption key through a secret, and `ANALYTICS_DISABLED`. Goldfinger runs with a read-only filesystem, all capabilities dropped, and `no-new-privileges`, and has a health check. The repository ships only an example environment file with placeholders. [inferred]
- **R5:** A standalone `fly.toml` example uses the GHCR image, sets `ISSUER_URL` and `ISSUER_ADMIN_EMAIL`, listens on the `PORT` Goldfinger uses, forces HTTPS, and sets `primary_region = "syd"`, `auto_stop_machines = "stop"`, `auto_start_machines = true`, `min_machines_running = 0`, a `shared-cpu-1x` machine with `256mb`, and an HTTP check on `/healthz`. Comments show `suspend` and `min_machines_running = 1` as alternatives, with the `suspend` caveats. [paraphrase]
- **R6:** The README explains how to confirm the endpoint before signing up, using the WebFinger Lookup tool that Tailscale's custom OIDC guide links to (`webfinger.net/lookup`, which is not run by Tailscale) or the **Get OIDC Issuer** button on Tailscale's sign-up page. [inferred]
- **R7:** The compose file passes `docker compose config`, and the image names in the examples match the published image. Errors: a mismatch fails the check. [inferred]
- **R8:** The usage examples (the README commands, the compose file, and `fly.toml`) pull `ghcr.io/arrrgi/goldfinger:latest`. The README notes that pinning a version tag (such as `0.1.0` or `0.1`) or an image digest is the best practice for anything beyond trying it out, because `latest` moves with every stable release. [paraphrase]
- **R9:** The README has a short "Verify the image" section. It shows how to check the build provenance and the SBOM attestation of `ghcr.io/arrrgi/goldfinger` with `gh attestation verify oci://ghcr.io/arrrgi/goldfinger:latest --repo arrrgi/goldfinger`, and the same command with `--predicate-type https://spdx.dev/Document/v2.3` for the SBOM. It says the GitHub CLI must be installed and signed in, and that the repository check accepts an attestation from any workflow in the repository, with `--signer-workflow arrrgi/goldfinger/.github/workflows/publish.yml` narrowing it to the release workflow. Because a tag can move before the image is run, it also shows how to resolve the tag to one digest, verify both attestations for that digest, and run that same digest. Errors: a failed verification exits non-zero, and the section says to treat the image as untrusted in that case. [paraphrase]

## Boundaries

- This is not the combined PocketID, S3, and GHCR deployment project. The examples are illustrative. [paraphrase]
- No real secrets or real `.env` files in the repository. [inferred]
- The only image in the README is the committed logo SVG, which contains no scripts or external references. [inferred]
- The existing `LICENSE` stays as is. [paraphrase]
- DNS-01 certificate challenges, S3 storage, and PocketID administration are out of scope. [inferred]

## Decision Context

The two-host layout fits Tailscale: WebFinger must live on the email domain's host, while the issuer can sit on a subdomain of it. Goldfinger refuses to start when the issuer host is neither the email domain nor a subdomain of it. Path-based routing on one host would also work behind Traefik, but it makes the 404 page unreachable at that host and ties the two routers together. [inferred]

HTTP-01 needs no DNS provider credentials, so the example stays portable. [paraphrase]

Fly region `syd` is the Sydney region. It was chosen as the closest region to Australia. Latency to Tailscale's control plane does not matter because lookups are rare. [paraphrase]

The release pipeline publishes the image as `0.1.0`-style tags, `X.Y` and `latest`, with no `v` prefix, as one index for `linux/amd64` and `linux/arm64`. The examples use `latest` so a first try needs no version lookup, and the README says to pin for real use. The published attestations were checked against the `latest` tag, so the verify command in R9 works as written. [paraphrase]

Siblings from the same origin: "Goldfinger WebFinger service" (the settings the docs describe) and "Goldfinger release and quality automation" (the image the examples pull).
