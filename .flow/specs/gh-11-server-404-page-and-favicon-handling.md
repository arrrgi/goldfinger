# Server 404 page and favicon handling

## Conversation Evidence

> user (turn 1): "determine whether sending nocontent is appropriate for requests to load favicon or leave as a 404"
> user (turn 1): "rename the notfound.html to 404.html"
> user (turn 2): "Create three specs instead"

## Goal & Context

Browsers request `/favicon.ico` on their own when someone opens a Goldfinger URL, and Goldfinger answers every path it does not serve with the embedded 404 page and logs it. The operator wants a decision on whether that request deserves a `204 No Content` instead, and wants the embedded page's file name to say what it is. Both changes sit in the HTTP handler and its tests, and neither touches the WebFinger contract. [paraphrase] [strategy:A small, robust application]

<!-- Source: 55% user / 35% [paraphrase] / 10% [inferred] -->

## Architecture & Data Models

The router sends `/.well-known/webfinger`, `/healthz` and `/robots.txt` to handlers and every other path to the 404 page. The page is compiled into the binary from a single HTML file. This spec adds at most one more known path (`/favicon.ico`) and renames that file. [paraphrase]

## API Contracts

- `GET` and `HEAD /favicon.ico` return the status the decision in R1 names.
- Every other unknown path keeps returning `404` with `Content-Type: text/html; charset=utf-8` and the embedded page.
- If `/favicon.ico` becomes a known path, other methods on it get `405` with `Allow: GET, HEAD`, as the three existing known paths do. [inferred]

## Edge Cases & Constraints

- The request log records every request at info level with its status, so a `404` for each browser tab load adds a log line per visit. That is the cost of leaving it as a 404. [inferred]
- The `X-Robots-Tag` header is set on every response and stays on a `204`. [inferred]

## Acceptance Criteria

- **R1:** A decision between `204 No Content` (empty body) and the current `404` page for `GET` and `HEAD /favicon.ico` is made, and its reason is recorded in a comment at the route and in the task's done summary. The handler and tests implement the chosen behaviour. Errors: a `404` decision leaves behaviour unchanged and adds a test that pins it; a `204` decision returns no body and `405` with `Allow: GET, HEAD` for other methods. [paraphrase] [strategy:A small, robust application]
- **R2:** The embedded page file is renamed from `notfound.html` to `404.html` with its content unchanged, and the embed directive, the doc comment that mentions the 404 page, and any test or document referring to the old name use the new one. Every unknown path still returns `404` with that page. Errors: a missing file fails the build at compile time, so no runtime error surface. [paraphrase]

## Boundaries

- No new routes besides `/favicon.ico`, and no favicon image is served. [inferred]
- The WebFinger, health and robots responses do not change.

## Decision Context

The decision in R1 is open and belongs to this spec's worker to settle with evidence. A lean: `204` stops browsers from logging a failed request on every visit and is a common pattern for services with no UI, while `404` keeps the rule that Goldfinger answers three paths and nothing else. Neither is costly to reverse. [inferred]
