# README logo, docker-compose rename and domain clarity

## Conversation Evidence

> user (turn 1): "make the logo for the README span the full head of the Github front page of the project repo"
> user (turn 1): "rename the compose directory and file to \"docker-compose\""
> user (turn 1): "improve the clarity of the documentation and examples so that it's clear the solution works on either a separate identity apex domain or a subdomain of the apex"
> user (turn 2): "Create three specs instead"

## Goal & Context

A visitor to the repository on GitHub should see the logo as a full-width header, find the Compose example under the name Docker users expect, and learn without reading closely that Goldfinger works either on a dedicated identity domain (an apex such as `example.id`) or on a subdomain of an apex that already serves a website (such as `id.example.com`). Today the README states both, but the subdomain case sits under a "Do not run it on a domain that serves a website" heading, and the compose example's `.env.example` says the domain "must not serve a website at its apex". [paraphrase] [strategy:Documentation]

<!-- Source: 50% user / 35% [paraphrase] / 15% [inferred] -->

## Architecture & Data Models

The README opens with `assets/goldfinger-logo.svg` as a Markdown image. The Compose example is the directory `examples/compose` holding `compose.yaml`, `.env.example` and a git-ignored `secrets` directory. The Fly example sits beside it in `examples/fly`. [paraphrase]

## Edge Cases & Constraints

- GitHub renders the README column at a fixed maximum width, so "span the full head" means the image fills that column at any viewport width and stays legible in light and dark themes. The SVG's own proportions may need to change to look right at that width. [inferred]
- Docker Compose finds `docker-compose.yaml` in the working directory without `-f`, so the README commands keep working after the rename. [inferred]
- Goldfinger answers only the exact domain of the administrator email. A subdomain deployment answers `acct:admin@id.example.com` and returns `404` for the parent apex, so the sign-up address must be on that subdomain. Tailscale's own documentation does not say whether it accepts a subdomain as a tailnet domain, and the README already says so. [inferred]

## Acceptance Criteria

- **R1:** The README header image spans the full width of the README column on github.com at desktop and phone widths, with no cropping, and reads correctly in light and dark themes. The logo asset is adjusted if its proportions need it. Errors: an asset that cannot span at readable size is reported with the proportions the header needs. [paraphrase] [strategy:Documentation]
- **R2:** The `examples/compose` directory becomes `examples/docker-compose` and `compose.yaml` becomes `docker-compose.yaml`. Every reference in the README, the example files' own comments, `.env.example` and any lint or CI configuration uses the new names, and no tracked file still names the old path. `docker compose --env-file .env.example config`, run in the new directory, passes. Errors: a leftover reference to the old path is a failure. [paraphrase]
- **R3:** The README and the example files state that Goldfinger serves either a dedicated identity apex domain or a subdomain of an apex that serves a website. The README shows the two setups side by side with their `--issuer-admin-email` values, and the Compose `.env.example`, the Compose file comments and `fly.toml` comments no longer imply that only a dedicated apex works. The Compose example's `DOMAIN` is shown working with a subdomain value, and `docker compose config` passes with one. The README keeps its warning that Goldfinger cannot share a host with a website. Errors: the Tailscale subdomain caveat stays in the README. [paraphrase]

## Boundaries

- No change to Goldfinger's behaviour or its settings; the code already accepts a subdomain. [inferred]
- No change to the Compose services themselves (Traefik, Pocket ID, Goldfinger) beyond the rename and the wording. [inferred]
- The rename keeps the example's contents unchanged. [inferred]

## Decision Context

"Rename the compose directory and file to docker-compose" is read as `examples/docker-compose/docker-compose.yaml`, the filename Docker Compose picks up by default. The other two specs from this batch (server 404 page, build tooling and supply chain) do not depend on this one, though the supply chain spec may touch the README's "Verify the image" section, which this spec leaves alone. [inferred]
