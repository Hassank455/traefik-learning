# Stage 3: HTTPS and Let's Encrypt

## What you will learn
- What TLS termination is, and why your apps need no certificate.
- A second entryPoint (`websecure`, :443) and redirecting http to https.
- Using your own certificates (mkcert) with the File provider.
- Getting free certificates automatically from Let's Encrypt.
- TLS options and HSTS.

## Diagrams

![HTTPS request path](diagrams/https-request-flow.drawio.svg)

![Let's Encrypt HTTP-01 challenge](diagrams/letsencrypt-http01.drawio.svg)

> The `.drawio.svg` files open directly in [draw.io](https://app.diagrams.net) (or the VS Code "Draw.io Integration" extension) and stay editable.

## New concepts

### 1. TLS termination
HTTPS = HTTP inside an encrypted TLS connection. Traefik **ends** (terminates) the TLS connection: it decrypts the request, then forwards plain HTTP to the app inside the Docker network.

So the certificate lives **only in Traefik**. Your Node.js apps stay plain HTTP, with no certificate code.

### 2. Redirect http to https
`web` (:80) now only redirects. It is set once on the entryPoint in `traefik.yml`:
```yaml
web:
  http:
    redirections:
      entryPoint: { to: websecure, scheme: https }
```
The router listens only on `websecure`. (Stage 2's `redirectScheme` middleware does the same per router.)

### 3. Certificates and SNI
A certificate proves "this server really is `whoami.localhost`". One Traefik can hold many certificates. **SNI** (Server Name Indication) is the host name the client sends at the start of TLS, so Traefik picks the matching certificate before it can even read the request.

If no certificate matches, Traefik uses its own self-signed `TRAEFIK DEFAULT CERT`, and browsers show a warning. With `sniStrict: true` it refuses the connection instead.

### 4. Two ways to get a certificate
| | Your own files | Certificate resolver (ACME) |
| --- | --- | --- |
| Where | `tls.certificates` in a dynamic file | `certificatesResolvers` in static config |
| Router label | `tls=true` | `tls.certresolver=le` |
| Use for | local dev (mkcert), company certificates | real domains on a public server |
| Renewal | you do it | automatic |

### 5. Let's Encrypt and ACME
Let's Encrypt is a free certificate authority. ACME is the protocol Traefik uses to talk to it. Certificates last **90 days**, and Traefik renews them automatically about 30 days before expiry.

**Challenges** = how you prove you own the domain:

| Challenge | How | Needs | Wildcard (`*.example.com`) |
| --- | --- | --- | --- |
| HTTP-01 | serves a token on port 80 | port 80 open to the internet | no |
| TLS-ALPN-01 | answers on port 443 | port 443 open | no |
| DNS-01 | creates a DNS TXT record through your DNS provider's API | an API token | **yes** |

⚠️ Always start with the **staging** server (`caServer` in `production/traefik.yml`). Real Let's Encrypt blocks you after a few failed tries.

⚠️ `acme.json` holds private keys: never commit it, keep it in a volume, and back it up.

### 6. TLS options and HSTS
- **TLS options** (`dynamic/tls.yml`): rules for the connection, for example `minVersion: VersionTLS12` refuses old, weak TLS.
- **HSTS** (a `headers` middleware): tells the browser "use only https for this site for 1 year". After the first visit, the browser never tries http again.

## Files
| File | Contents |
| --- | --- |
| `traefik.yml` | Static config: `web` redirects, `websecure` on :443 |
| `dynamic/tls.yml` | The mkcert certificate, TLS options, the `hsts` middleware |
| `compose.yml` | Traefik + `whoami` over HTTPS |
| `certs/` | Your mkcert files go here (not in git) |
| `production/` | The same app with Let's Encrypt, for a real server and domain |
| `diagrams/` | draw.io diagrams |

## Run it (on your laptop)
```bash
# 1) Install mkcert once and trust its local CA
brew install mkcert
mkcert -install

# 2) Create the certificate for this stage
cd 03-https
mkcert -cert-file certs/local.pem -key-file certs/local-key.pem whoami.localhost app.localhost localhost

# 3) Start
docker compose up -d

# 4) http is redirected (look for 308 and the Location header)
curl -i http://whoami.localhost

# 5) https works, with a trusted certificate
curl https://whoami.localhost
curl -vI https://whoami.localhost 2>&1 | grep -E "subject|issuer|TLS"
```
Open `https://whoami.localhost` in the browser and click the lock icon to see the certificate.

## Run it (on a real server, optional)
```bash
cd 03-https/production
# edit traefik.yml (email) and compose.yml (your domain) first
docker compose up -d
docker compose logs -f traefik    # watch the ACME challenge
```

## Exercises
1. Remove the cert files from `dynamic/tls.yml` and save. What certificate does `curl -vk https://whoami.localhost` show now? What if you also remove `sniStrict`?
2. Try `curl --tls-max 1.1 https://whoami.localhost`. Why does it fail?
3. Add `app.localhost` as a second router with `tls=true`. Do you need a new certificate? Why not?
4. Open `https://whoami.localhost` and find the `Strict-Transport-Security` header in the browser's network tab.
5. (Server) Get a staging certificate first, then a real one. Then read about DNS-01 and get a wildcard certificate.

## Next
Stage 4: load balancing, health checks, sticky sessions, and canary releases.
