<!-- rumdl-disable-next-line MD041 -->
<img src="assets/goldfinger-logo.svg" alt="Goldfinger" width="100%">

# Goldfinger

A small Go helper utility to provide a simple OIDC Webfinger endpoint. Self-host or PaaS, your choice.

## The problem

Tailscale can sign users in through your own OIDC identity provider, such as [Pocket ID](https://pocket-id.org). At sign-up you enter an administrator email address, and Tailscale asks [WebFinger](https://datatracker.ietf.org/doc/html/rfc7033) for the identity provider's issuer URL. It makes that request at the domain of the email address, at `https://<domain>/.well-known/webfinger`, and the issuer in the answer must exactly match the one in the provider's `/.well-known/openid-configuration` ([Tailscale's custom OIDC guide](https://tailscale.com/docs/integrations/identity/custom-oidc)).

Most identity providers do not answer WebFinger. Adding the endpoint to your website is awkward when the domain already serves something else.

## How Goldfinger solves it

Goldfinger is a single static binary, shipped as a container image, that answers that one lookup and nothing else:

```text
GET /.well-known/webfinger?resource=acct:admin@example.com
```

It returns the issuer URL you configured for the one domain in your administrator email, and a plain `404` for any other domain. That domain can be a separate identity apex domain such as `example.id` or a subdomain of an apex you already use, such as `id.example.com`. Goldfinger never looks at the request's `Host` header, so it works on whichever host the domain's traffic reaches. It has no database, no state and no outbound calls.

## Where to run it: a separate apex domain or a subdomain

Goldfinger listens on the whole origin and is not a reverse proxy. The host it answers on cannot also serve a website, because Goldfinger takes over every request to that host. It works at either of two kinds of domain, with the same flags:

| | Separate identity apex domain | Subdomain of your existing apex |
| --- | --- | --- |
| Example domain | `example.id` | `id.example.com` |
| Goldfinger answers at | `https://example.id` | `https://id.example.com` |
| Identity provider, which is the issuer URL | `https://oidc.example.id` | `https://oidc.id.example.com` |
| `--issuer-admin-email` | `admin@example.id` | `admin@id.example.com` |
| Your website | Is not on this domain | Stays on `example.com` |

Pick the subdomain when a website already owns the apex. Pick a separate apex domain when you want a domain only for identity.

### A separate identity apex domain

One dedicated domain handles OIDC:

- Goldfinger answers WebFinger at the domain itself, for example `https://example.id`.
- Your identity provider sits on a subdomain such as `https://oidc.example.id`, and that is the issuer URL.
- Your Tailscale administrator email is an address at that domain, such as `admin@example.id`.

That one domain can also be the identity provider for services on other domains that use custom OIDC.

### A subdomain of your existing apex

If a website already owns the apex, give Goldfinger a subdomain instead. Use an administrator email on that subdomain, and keep the issuer on or beneath it:

```bash
docker run --rm -p 8080:8080 ghcr.io/arrrgi/goldfinger:latest \
  --issuer-url https://oidc.id.example.com \
  --issuer-admin-email admin@id.example.com
```

A lookup for `acct:admin@id.example.com` returns `200` with the issuer. Lookups for `acct:admin@example.com` and `acct:admin@sub.id.example.com` return `404`, because Goldfinger answers only the exact domain of the administrator email. Tailscale looks for WebFinger at the domain of the sign-up email address, so the addresses you sign up with must be on that subdomain. Tailscale's guide does not say whether it accepts a subdomain as a tailnet domain, so run the endpoint check below before you rely on it.

## Settings

Every setting is a flag that defaults from an environment variable. A flag overrides the variable, and the variable overrides the default.

| Flag | Environment variable | Default | Meaning |
| --- | --- | --- | --- |
| `--issuer-url` | `ISSUER_URL` | required | The issuer URL returned in the response, used exactly as given. It must use `https`, and have no credentials, query or fragment. |
| `--issuer-admin-email` | `ISSUER_ADMIN_EMAIL` | required | The email address you enter at Tailscale sign-up. Its domain, which can be a subdomain, is the only domain Goldfinger answers. |
| `--port` | `PORT` | `8080` | The TCP port to listen on. |
| `--log-level` | `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error`. |
| `--log-format` | `LOG_FORMAT` | `json` | `json` or `text`. |

Other flags: `--healthcheck` probes `/healthz` on `127.0.0.1` at the configured port and exits `0` when healthy, `--usage` prints a summary, and `-h` or `--help` prints the full help.

Goldfinger refuses to start, with exit code `2` and a message that names the flag and its variable, when:

- either required setting is missing,
- the issuer URL does not use `https`, or has credentials, a query or a fragment,
- the issuer host is not the email domain or a subdomain of it.

Goldfinger serves plain HTTP on all interfaces. Put a TLS-terminating proxy or platform in front of it, as the examples below do. Tailscale compares the issuer exactly, so set `--issuer-url` to the same string your identity provider reports as its `issuer`, including any trailing slash.

What it answers. The three known paths accept `GET` and `HEAD` only, and return `405` for any other method. Every other path returns the `404` page.

| Path | Response |
| --- | --- |
| `/.well-known/webfinger` | A JRD document for the configured domain, `404` for another domain, `400` when `resource` is not an `acct:` address. An optional `rel` filter is honoured: the issuer link is included when you give no `rel` or when any `rel` you give is the issuer relation, and `links` is empty when you give only other `rel` values. |
| `/healthz` | `200` with the body `ok`. |
| `/robots.txt` | Disallows everything. Every response also carries `X-Robots-Tag: noindex, nofollow, noarchive`. |
| Any other path | A small `404` page. |

## Try it locally

Run the image with flags, then check it with `curl`. Any `https` issuer URL and matching email domain work for a local test.

```bash
docker run --rm -p 8080:8080 ghcr.io/arrrgi/goldfinger:latest \
  --issuer-url https://oidc.example.com \
  --issuer-admin-email admin@example.com
```

```bash
curl -i 'http://localhost:8080/.well-known/webfinger?resource=acct:admin@example.com'
```

```text
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/jrd+json
X-Robots-Tag: noindex, nofollow, noarchive

{"subject":"acct:admin@example.com","links":[{"rel":"http://openid.net/specs/connect/1.0/issuer","href":"https://oidc.example.com"}]}
```

From a checkout with Go installed, `go run ./cmd/goldfinger --issuer-url https://oidc.example.com --issuer-admin-email admin@example.com` does the same. The same settings work as environment variables, for example `-e ISSUER_URL=... -e ISSUER_ADMIN_EMAIL=...` with `docker run`.

A lookup for a different domain returns `404`, and one that is not an `acct:` address returns `400`.

## Run it with Docker Compose

[`examples/docker-compose`](examples/docker-compose) runs Traefik, Pocket ID and Goldfinger on one host. Traefik obtains certificates with the Let's Encrypt HTTP-01 challenge, redirects HTTP to HTTPS, and routes by host: the domain itself goes to Goldfinger, and `oidc.<domain>` goes to Pocket ID. It is an illustration, not a production deployment.

You need:

- a domain for Goldfinger that serves no website, either a separate identity apex domain such as `example.id` or a subdomain of your apex such as `id.example.com`, with DNS records for both the domain and `oidc.<domain>` pointing at the host (a subdomain `id.example.com` gives Pocket ID `oidc.id.example.com`),
- ports `80` and `443` open to the internet, because the HTTP-01 challenge needs them.

```bash
cd examples/docker-compose
cp .env.example .env
# edit .env: DOMAIN, ADMIN_EMAIL (an address at DOMAIN) and ACME_EMAIL

mkdir -p secrets
# Run this once. Pocket ID needs a key of at least 16 bytes and reads the file
# as is, so there must be no trailing newline. The key is built in a temporary
# file and moved into place only once it is complete, and a key that is already
# there is never replaced. A missing, empty or too short file is regenerated.
key=secrets/pocket_id_encryption_key
size=0; [ -f "$key" ] && size=$(wc -c < "$key")
if [ "$size" -lt 16 ]; then
  tmp=$(mktemp secrets/.key.XXXXXX) &&
    openssl rand -base64 32 | tr -d '\n' > "$tmp" &&
    [ "$(wc -c < "$tmp")" -ge 16 ] &&
    mv "$tmp" "$key" ||
    { rm -f "$tmp"; echo "key generation failed, run this block again" >&2; }
fi
```

Check that `secrets/pocket_id_encryption_key` exists and the command above printed no error, then start the stack:

```bash
docker compose up -d
```

Pocket ID encrypts its data with that key, so keep the key together with the `pocket-id-data` volume. Replacing the key without re-encrypting leaves the stored data unreadable. To change it, use Pocket ID's `encryption-key-rotate` command, as its documentation describes.

**Create the Pocket ID administrator straight away.** Pocket ID lets the first visitor to its setup page become the administrator, and the stack is reachable from the internet as soon as DNS and the certificate are ready. Open `https://oidc.<domain>/setup` and register your passkey immediately. To close the gap, uncomment the two allowlist labels on the `pocket-id` service in `docker-compose.yaml` and put your own address in them, then remove them once the administrator exists. The setup page stops working after the first account is created.

The `.env` file and the `secrets` directory are ignored by Git, and must never be committed. The example sets Pocket ID's `APP_URL`, a `TRUST_PROXY` range that matches the stack's fixed subnet, the encryption key through a Docker secret, and `ANALYTICS_DISABLED`. Goldfinger runs with a read-only filesystem, every capability dropped, `no-new-privileges` and a health check. The compose file passes `docker compose --env-file .env.example config`.

Set up Pocket ID itself with [its own documentation](https://pocket-id.org/docs/).

## Run it on Fly.io

[`examples/fly/fly.toml`](examples/fly/fly.toml) runs Goldfinger alone on Fly.io. It pulls the image from GHCR, sets the issuer and administrator email, forces HTTPS, and is tuned for a quick cold start. The machine stops when idle and starts on the next request, in the Sydney region, with the smallest size.

```bash
cd examples/fly
# edit fly.toml: app, ISSUER_URL and ISSUER_ADMIN_EMAIL
fly launch --no-deploy --copy-config
fly certs add example.com   # the domain of ISSUER_ADMIN_EMAIL
fly deploy
```

Point DNS for that domain at the app as `fly certs add` instructs. The domain can be a separate identity apex domain such as `example.id` or a subdomain such as `id.example.com`, and for a subdomain you run `fly certs add id.example.com`. The comments in the file show the alternatives: `suspend` resumes faster but is not guaranteed to resume, discards its snapshot on every deploy, and can lose a few log lines, and `min_machines_running = 1` keeps a machine warm.

## Run several instances on one host

One Goldfinger answers one email domain. To serve several domains from one host, run one instance for each, on its own port, and let your reverse proxy route each domain's host name to its instance. Each instance's issuer must be on its own email domain.

```bash
docker run -d --name goldfinger-example-com -p 8081:8080 ghcr.io/arrrgi/goldfinger:latest \
  --issuer-url https://oidc.example.com --issuer-admin-email admin@example.com

docker run -d --name goldfinger-example-org -p 8082:8080 ghcr.io/arrrgi/goldfinger:latest \
  --issuer-url https://oidc.example.org --issuer-admin-email admin@example.org
```

Port `8081` answers `example.com` and returns `404` for `example.org`, and port `8082` does the opposite.

## Check your endpoint before signing up

Before you enter the address at Tailscale, confirm the public endpoint answers:

- Open the [WebFinger Lookup tool](https://webfinger.net/lookup) that Tailscale's guide links to, enter the administrator email address, and check that the result lists the issuer relation with your issuer URL.
- Or open Tailscale's [Sign up with OIDC](https://login.tailscale.com/start/oidc) page, enter the address, and select **Get OIDC Issuer**. The issuer appears when the lookup works.

If the lookup fails, run `curl -i 'https://<domain>/.well-known/webfinger?resource=acct:<email>'` and compare it with the response above.

## Pin the image version

The examples use the `latest` tag so a first try needs no version lookup. Pinning a version is best practice for anything beyond trying it out, because `latest` moves with every stable release. Images are published as:

- `0.1.0`, an exact release, which never changes,
- `0.1`, which follows patch releases of that minor version,
- `latest`, the newest stable release.

Tags have no `v` prefix. For the strictest pin, use the image digest, which you can read with `docker buildx imagetools inspect ghcr.io/arrrgi/goldfinger:0.1.0`. Pin the Traefik and Pocket ID images in the compose example the same way.

The image is one multi-platform index for `linux/amd64` and `linux/arm64`, based on [Chainguard's static image](https://images.chainguard.dev/directory/image/static/overview), and runs as a non-root user.

## Verify the image

Each release image carries a signed build provenance attestation and an SPDX software bill of materials (SBOM), both created by this repository's release workflow. You can verify them with the [GitHub CLI](https://cli.github.com), signed in with `gh auth login`:

```bash
gh attestation verify oci://ghcr.io/arrrgi/goldfinger:latest --repo arrrgi/goldfinger

gh attestation verify oci://ghcr.io/arrrgi/goldfinger:latest --repo arrrgi/goldfinger \
  --predicate-type https://spdx.dev/Document/v2.3
```

The first command checks that the image has a signed provenance attestation from this repository's GitHub Actions. The second checks the SBOM attestation. Each exits `0` when the check passes and non-zero when it fails. If either fails, do not run the image.

`ko` writes the SBOM during the image build, so it names the exact image index digest that is published. The attested SBOM lists that index, the base image it is built on and the digest of each platform image. It does not list the Go modules or the base image's operating system packages. `.ko.yaml` pins the base image by digest, and Chainguard publishes a signed SPDX SBOM attestation for that digest, which you can fetch with `cosign` to see those packages. Separately, CI builds the image and scans each platform with [Trivy](https://trivy.dev) on every pull request, and a vulnerability rated high or critical fails that check, so it has to pass before the change that builds the release can merge.

The repository check accepts an attestation from any workflow in this repository. To require the publish workflow in particular, add `--signer-workflow arrrgi/goldfinger/.github/workflows/publish-image.yml` to the first command. The `0.1.0` image was signed by the workflow's earlier name, `publish.yml`, so use that path when you verify it.

These commands check the image the tag points to at that moment. A tag can move before you run the image, so verifying `latest` does not tell you which image you will run. To be sure, resolve the tag to one digest, verify both attestations for that digest, and run that same digest:

```bash
digest=$(docker buildx imagetools inspect ghcr.io/arrrgi/goldfinger:latest --format '{{.Manifest.Digest}}')

gh attestation verify "oci://ghcr.io/arrrgi/goldfinger@$digest" --repo arrrgi/goldfinger

gh attestation verify "oci://ghcr.io/arrrgi/goldfinger@$digest" --repo arrrgi/goldfinger \
  --predicate-type https://spdx.dev/Document/v2.3

docker run --rm -p 8080:8080 "ghcr.io/arrrgi/goldfinger@$digest" \
  --issuer-url https://oidc.example.com \
  --issuer-admin-email admin@example.com
```

Start from a release tag such as `0.1.0` in place of `latest` if you want a specific version, and use the same digest as the image reference when you deploy.

## Licence

Goldfinger is released under the MIT licence. See [LICENSE](LICENSE).
