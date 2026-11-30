---
name: Goldfinger
last_updated: 2026-11-26
generator: flow-next-strategy
---

# Goldfinger Strategy

## Target problem

Tailscale operators who want to authenticate with a custom OIDC provider are shoehorned into running a full web server to handle WebFinger requests. Many operators have home lab environments, and tweaking Caddyfile and Nginx config requires domain or application specific knowledge.

## Our approach

Goldfinger is deliberately not a web server requiring configuration knowledge. It does one thing, responding to OIDC WebFinger requests, and can be deployed anywhere a container can run.

## Who it's for

**Primary:** An operator familiar with PaaS platforms, containers and identity providers who wants to manage access to a Tailscale network and its resources at a granular user level. They're hiring Goldfinger to link Tailscale to a BYO OIDC identity platform such as PocketID, by providing the WebFinger endpoint Tailscale requires when creating a new account with a custom OIDC provider.

## Key metrics

- **Operator registers and signs in** — The operator can register and sign in to a new Tailscale account using their own identity provider.
- **WebFinger responder running** — The operator has a deployed, running container that responds to OIDC WebFinger requests.
- **Observable health** — The operator can review real-time Goldfinger logs and see whether the container is healthy.
- **Additional users connect** — Users provisioned through the custom OIDC provider can sign in and connect to the resources on the tailnet tied to their identity.

These are pass/fail checks, not trended measures: a payback measure isn't definable, and for operators the product working as intended is a boolean.

<!-- worth revisiting -->

## Tracks

### A small, robust application

The Goldfinger service itself: it must pass failure-testing gates before it is packaged into a release, operate as expected, and give the operator feedback when it is misconfigured or hitting errors.

_Why it serves the approach:_ doing one thing reliably is what lets an operator without web-server knowledge trust and diagnose it.

### Automated testing and packaging

The automation that tests the application and packages it into a release.

_Why it serves the approach:_ the testing gates make a release trustworthy, and packaging as a container lets it be deployed anywhere a container can run.

### Documentation

The problem definition, how Goldfinger solves it, and how to use the app in a small set of scenarios.

_Why it serves the approach:_ operators who lack configuration knowledge can succeed from the docs alone.
