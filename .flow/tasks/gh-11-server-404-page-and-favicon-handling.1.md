---
satisfies: [R1, R2]
---
# gh-11-server-404-page-and-favicon-handling.1 Implement Server 404 page and favicon handling

## Description
TBD

## Acceptance
Every R-ID in the parent spec's ## Acceptance Criteria is satisfied; judge this task against the spec's criteria directly.

## Done summary
R1: `GET` and `HEAD /favicon.ico` now return `204 No Content` with an empty body and no content type; other methods return `405` with `Allow: GET, HEAD`, as on the other known paths. Decision: 204, because browsers send this request unprompted and Goldfinger has no icon, so a 204 says "no icon" without sending the 404 page or logging a failed lookup on every tab load. The reason is in the doc comment on `favicon` in `internal/server/server.go`. Unknown paths, including `/favicon.png` and `/favicon.ico/x`, still return the 404 page.

R2: `internal/server/notfound.html` is renamed to `404.html` with `git mv` (content unchanged), and the embed directive and the package doc comment follow. A new test reads `404.html` from disk and compares it with the served page.

Tests: failing tests committed first (059f741), then the fix (5bc5283). Ran `go test -race -tags integration ./internal/server/ ./internal/app/` and `go vet ./...`, both green. Ran the built binary and requested `/favicon.ico` with GET, HEAD and POST, and `/nope`: 204, 204, 405 with `Allow: GET, HEAD`, 404 page.

stage: impl-review - skipped(policy: risk - one small route and a file rename, no persisted state, concurrency, or security surface)

stage: plan-sync - skipped(config: planSync.enabled != true)
## Evidence
- Commits: 059f7415caeddba1e4b833608aaeea62a385f586, 5bc5283ea10fa7f3321c867871e254b3cb4bdc5c
- Tests: go test -race -tags integration ./internal/server/ ./internal/app/
- PRs: