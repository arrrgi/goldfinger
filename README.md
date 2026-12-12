<!-- rumdl-disable-next-line MD041 -->
<img src="assets/goldfinger-logo.svg" alt="Goldfinger" width="100%">

# Goldfinger

A small Go service that answers the OIDC WebFinger lookup Tailscale makes at sign-up. Self-host it or run it on a PaaS.

## The problem

Tailscale can sign users in through your own OIDC identity provider, such as [Pocket ID](https://pocket-id.org). At sign-up you enter an administrator email address, and Tailscale asks [WebFinger](https://datatracker.ietf.org/doc/html/rfc7033) for the provider's issuer URL at `https://<domain>/.well-known/webfinger`, where `<domain>` is the email address's domain. The issuer in the answer must exactly match the one in the provider's `/.well-known/openid-configuration` ([Tailscale's custom OIDC guide](https://tailscale.com/docs/integrations/identity/custom-oidc)).

Most identity providers do not answer WebFinger, and adding the endpoint to a domain that already serves a website is awkward.

## What Goldfinger does

Goldfinger is a single static binary, shipped as a container image, that answers one lookup:

```text
GET /.well-known/webfinger?resource=acct:admin@example.com
```

It returns the issuer URL you configured for the one domain in your administrator email, and a plain `404` for any other domain. It never looks at the request's `Host` header, so it works on whichever host the domain's traffic reaches. It has no database, no state and no outbound calls.

## Where to run it

Goldfinger listens on the whole origin and is not a reverse proxy, so the host it answers on cannot also serve a website. It works on a dedicated identity domain or on a subdomain, with the same flags:

| | Dedicated identity domain | Subdomain of your existing domain |
| --- | --- | --- |
| Example domain | `example.id` | `id.example.com` |
| Goldfinger answers at | `https://example.id` | `https://id.example.com` |
| Identity provider, which is the issuer URL | `https://oidc.example.id` | `https://oidc.id.example.com` |
| `--issuer-admin-email` | `admin@example.id` | `admin@id.example.com` |
| Your website | Is not on this domain | Stays on `example.com` |

Use a subdomain when a website already owns the apex, and a dedicated domain when you want one only for identity. A dedicated domain can also be the identity provider for services on other domains that use custom OIDC.

On the subdomain, a lookup for `acct:admin@id.example.com` returns `200` with the issuer. Lookups for `acct:admin@example.com` and `acct:admin@sub.id.example.com` return `404`, because Goldfinger answers only the exact domain of the administrator email. Tailscale looks up WebFinger at the domain of the sign-up address, so sign up with an address on that subdomain. Tailscale's guide does not say whether it accepts a subdomain as a tailnet domain, so run the endpoint check below before you rely on it.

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

Goldfinger serves plain HTTP on all interfaces, so put a TLS-terminating proxy or platform in front of it, as the examples below do. Tailscale compares the issuer exactly, so set `--issuer-url` to the string your identity provider reports as its `issuer`, including any trailing slash.

## Endpoints

The three known paths accept `GET` and `HEAD` and return `405` for any other method. Every other path returns the `404` page.

| Path | Response |
| --- | --- |
| `/.well-known/webfinger` | A JRD document for the configured domain, `404` for another domain, `400` when `resource` is not an `acct:` address. An optional `rel` filter is honoured: the issuer link is included when you give no `rel` or when any `rel` you give is the issuer relation, and `links` is empty when you give only other `rel` values. |
| `/healthz` | `200` with the body `ok`. |
| `/robots.txt` | Disallows everything. Every response also carries `X-Robots-Tag: noindex, nofollow, noarchive`. |
| Any other path | A small `404` page. |

## Verify the image

Each release image carries a signed build provenance attestation and an SPDX software bill of materials (SBOM), both created by this repository's release workflow. Verify them with the [GitHub CLI](https://cli.github.com), signed in with `gh auth login`:

```bash
gh attestation verify oci://ghcr.io/arrrgi/goldfinger:latest --repo arrrgi/goldfinger

gh attestation verify oci://ghcr.io/arrrgi/goldfinger:latest --repo arrrgi/goldfinger \
  --predicate-type https://spdx.dev/Document/v2.3
```

The first command checks for a signed provenance attestation from this repository's GitHub Actions, and the second checks the SBOM attestation. Each exits `0` when the check passes and non-zero when it fails. If either fails, do not run the image.

[Ko](https://ko.build) writes the SBOM during the build, so it names the exact index digest that is published. It lists that index, the base image and the digest of each platform image. It does not list the Go modules or the base image's operating system packages. `.ko.yaml` pins the base image by digest, and Chainguard publishes a signed SPDX SBOM attestation for that digest, which you can fetch with `cosign`. CI also builds the image and scans each platform with [Trivy](https://trivy.dev) on every pull request. A high or critical vulnerability fails that check, and the check must pass before the change that builds the release can merge.

The repository check accepts an attestation from any workflow in this repository. To require the publish workflow, add `--signer-workflow arrrgi/goldfinger/.github/workflows/publish-image.yml` to the first command.

These commands check the image the tag points to at that moment, so verifying `latest` does not tell you which image you will run. Resolve the tag to one digest, verify both attestations for that digest, and run that digest:

```bash
digest=$(docker buildx imagetools inspect ghcr.io/arrrgi/goldfinger:latest --format '{{.Manifest.Digest}}')

gh attestation verify "oci://ghcr.io/arrrgi/goldfinger@$digest" --repo arrrgi/goldfinger

gh attestation verify "oci://ghcr.io/arrrgi/goldfinger@$digest" --repo arrrgi/goldfinger \
  --predicate-type https://spdx.dev/Document/v2.3

docker run --rm -p 8080:8080 "ghcr.io/arrrgi/goldfinger@$digest" \
  --issuer-url https://oidc.example.com \
  --issuer-admin-email admin@example.com
```

Use a release tag such as `0.2.1` in place of `latest` for a specific version, and deploy with the same digest.

## Try it locally

Run the image with flags, then check it with `curl`. Any `https` issuer URL and matching email domain can work for a local test.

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

From a checkout with Go installed, `go run ./cmd/goldfinger --issuer-url https://oidc.example.com --issuer-admin-email admin@example.com` does the same. The settings also work as environment variables, for example `-e ISSUER_URL=... -e ISSUER_ADMIN_EMAIL=...` with `docker run`.

A lookup for a different domain returns `404`, and one that is not an `acct:` address returns `400`.

## Run it with Docker Compose

[`examples/docker-compose`](examples/docker-compose) runs Traefik, Pocket ID and Goldfinger on one host. Traefik gets certificates through the Let's Encrypt HTTP-01 challenge, redirects HTTP to HTTPS and routes by host: the domain goes to Goldfinger and `oidc.<domain>` goes to Pocket ID. It is an illustration, not a production deployment.

You will need:

- An apex domain or a subdomain that doesn't serve an existing website.
- DNS records for the domain and `oidc.<domain>` pointing at the host (for `id.example.com`, Pocket ID sits at `oidc.id.example.com`).
- Ports `80` and `443` open from the internet to the host for the HTTP-01 challenge.

```bash
cd examples/docker-compose
cp .env.example .env
# edit .env: DOMAIN, ADMIN_EMAIL (an address at DOMAIN) and ACME_EMAIL

mkdir -p secrets
# Run this once. Pocket ID needs a key of at least 16 bytes with no trailing
# newline. An existing key is kept, and a missing, empty or too short one is
# regenerated.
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

Check that `secrets/pocket_id_encryption_key` exists and the command printed no error, then start the stack:

```bash
docker compose up -d
```

Pocket ID encrypts its data with that key, so keep the key with the `pocket-id-data` volume. Replacing the key without re-encrypting leaves the stored data unreadable. To change it, use Pocket ID's `encryption-key-rotate` command, as its documentation describes.

**Create the Pocket ID administrator straight away.** The first visitor to Pocket ID's setup page becomes the administrator, and the stack is reachable from the internet as soon as DNS and the certificate are ready. Open `https://oidc.<domain>/setup` and register your passkey immediately. To close the gap before you start, uncomment the two allowlist labels on the `pocket-id` service in `docker-compose.yaml` and put your own public IP address in them, then remove them once the administrator exists. The setup page stops working after the first account is created.

The `.env` file and the `secrets` directory are ignored by Git and must never be committed. The example sets Pocket ID's `APP_URL`, a `TRUST_PROXY` range that matches the stack's fixed subnet, the encryption key through a Docker secret, and `ANALYTICS_DISABLED`. Goldfinger runs with a read-only filesystem, every capability dropped, `no-new-privileges` and a health check. The compose file passes `docker compose --env-file .env.example config`.

Set up Pocket ID itself with [its own documentation](https://pocket-id.org/docs/).

## Run it on Fly.io

[`examples/fly/fly.toml`](examples/fly/fly.toml) runs Goldfinger alone on Fly.io. It pulls the image from GHCR, sets the issuer and administrator email, forces HTTPS and is tuned for a quick cold start: the machine stops when idle and starts on the next request, in the Sydney region, at the smallest size.

```bash
cd examples/fly
# edit fly.toml: app, ISSUER_URL and ISSUER_ADMIN_EMAIL
fly launch --no-deploy --copy-config
fly certs add example.com   # the domain of ISSUER_ADMIN_EMAIL
fly deploy
```

Point DNS for that domain at the app as `fly certs add` instructs. For a subdomain, run `fly certs add id.example.com`.

The health check only controls routing. It never restarts or stops the machine, and it should not keep an idle machine awake, so the machine still stops when idle. Fly routes only to a machine that passes its check, and the first check runs after `grace_period`, so a cold start may take about that long. Goldfinger answers within about 30 ms of launch (measured locally), so a shorter `grace_period` shortens cold starts. The Fly behaviour comes from its documentation and is not measured on a live app.

The comments in the file cover the alternatives: `suspend` resumes faster but is not guaranteed to resume, discards its snapshot on every deploy and can lose a few log lines, and `min_machines_running = 1` keeps a machine warm.

## Check your endpoint before signing up

Confirm the public endpoint answers before you enter the address at Tailscale:

- Open the [WebFinger Lookup tool](https://webfinger.net/lookup) that Tailscale's guide links to, enter the administrator email address, and check that the result lists the issuer relation with your issuer URL.
- Or open Tailscale's [Sign up with OIDC](https://login.tailscale.com/start/oidc) page, enter the address, and select **Get OIDC Issuer**. The issuer appears when the lookup works.

If the lookup fails, run `curl -i 'https://<domain>/.well-known/webfinger?resource=acct:<email>'` and compare it with the response above.

## Pin the image version

The examples use `latest` so a first try needs no version lookup. Pin a version for anything beyond that, because `latest` moves with every stable release. Tags have no `v` prefix:

- `0.2.1`, an exact release, which never changes,
- `0.2`, which follows patch releases of that minor version,
- `latest`, the newest stable release.

For the strictest pin, use the image digest from `docker buildx imagetools inspect ghcr.io/arrrgi/goldfinger:0.2.1`. Pin the Traefik and Pocket ID images in the compose example the same way.

The image is one multi-platform index for `linux/amd64` and `linux/arm64`, based on [Chainguard's static image](https://images.chainguard.dev/directory/image/static/overview), and runs as a non-root user.

## Optional use case: Run several instances on one host

One Goldfinger answers one email domain. To serve several domains from one host, run one instance per domain on its own port, and let your reverse proxy route each host name to its instance. Each instance's issuer must be on its own email domain.

```bash
docker run -d --name goldfinger-example-com -p 8081:8080 ghcr.io/arrrgi/goldfinger:latest \
  --issuer-url https://oidc.example.com --issuer-admin-email admin@example.com

docker run -d --name goldfinger-example-org -p 8082:8080 ghcr.io/arrrgi/goldfinger:latest \
  --issuer-url https://oidc.example.org --issuer-admin-email admin@example.org
```

Port `8081` answers `example.com` and returns `404` for `example.org`, and port `8082` does the opposite.

## Licence

Goldfinger is released under the MIT licence. See [LICENSE](LICENSE).
