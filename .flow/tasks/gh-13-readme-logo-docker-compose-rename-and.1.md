---
satisfies: [R1, R2, R3]
---
# gh-13-readme-logo-docker-compose-rename-and.1 Implement README logo, docker-compose rename and domain clarity

## Description
TBD

## Acceptance
Every R-ID in the parent spec's ## Acceptance Criteria is satisfied; judge this task against the spec's criteria directly.

## Done summary
R1: the README header is `<img src="assets/goldfinger-logo.svg" alt="Goldfinger" width="100%">`. GitHub's own renderer (`gh api markdown`, gfm, in this repository's context) returns it with `width="100%" style="max-width: 100%;"`, so the logo fills the README column at desktop and phone widths. The SVG carries its own navy background, so it reads the same in light and dark themes, and its 774 by 132 proportions scale cleanly (SVG, no cropping). Not seen: a browser screenshot of github.com, since the page can't be opened from here. rumdl needed `[MD033] allowed-elements = ["img"]` in `rumdl.toml` and a one-line `rumdl-disable-next-line MD041` on the header, with the reason in a comment.

R2: `examples/compose` is now `examples/docker-compose` and `compose.yaml` is `docker-compose.yaml`, moved with `git mv`. README links, the `cd` command and the `docker-compose.yaml` mention follow. `.gitignore` also named the old path, so it now names `examples/docker-compose/.env` and `.../secrets/`; `git check-ignore -v` confirms both are ignored there and `.env.example` is not. `rg --hidden` finds no remaining reference to `examples/compose` or `compose.yaml` outside CHANGELOG and `.flow` history. `docker compose --env-file .env.example config`, run in the new directory, passes.

R3: the README section "Where to run it: a separate apex domain or a subdomain" sets `example.id` and `id.example.com` side by side in one table (answers at, issuer URL, `--issuer-admin-email`, website), with a sub-section for each. The warning that Goldfinger cannot share a host with a website stays, and so does the Tailscale subdomain caveat. The Compose section, the Fly section, `.env.example` (placeholders now `example.id`, with the subdomain pair in a comment), the compose header and `fly.toml` all say either works. Measured: `docker compose config` with `DOMAIN=id.example.com` gives Goldfinger `Host(id.example.com)` and Pocket ID `Host(oidc.id.example.com)` with matching `ISSUER_URL` and `APP_URL`. The built binary with `--issuer-url https://oidc.id.example.com --issuer-admin-email admin@id.example.com` returns 200 for `acct:admin@id.example.com` and 404 for `acct:admin@example.com` and `acct:admin@sub.id.example.com`, as the README says.

Tests: no Go code changed; `mise run lint` passes (go_fmt, rumdl, biome, gomod_tidy, jactionlint, zizmor, renovate, golangci_lint). Merge note: spec gh-12 also edits README.md (one paragraph in "Verify the image"); the regions do not overlap.

stage: impl-review - skipped(policy: risk - docs and example files only; the one change with a security bearing, the .gitignore path, was checked with git check-ignore)
stage: completion-review - skipped(policy: single-task, per-task review covers spec surface)

stage: plan-sync - skipped(config: planSync.enabled != true)
## Evidence
- Commits: d36ab48732f5feca16db5cdb77842633648a4e3e
- Tests: mise run lint; docker compose --env-file .env.example config (apex and subdomain values); gh api markdown render of the README header
- PRs: