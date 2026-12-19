# Stage 2: Routing rules and middlewares

## What you will learn
- Routing by host, path and header, and how Traefik picks a winner.
- Middlewares: change a request on its way to the app.
- The File provider: dynamic config in YAML files.
- Mixing providers with `@docker` and `@file`.

## New concepts

### 1. More routing rules
| Matcher | Matches | Example |
| --- | --- | --- |
| `Host` | domain | ``Host(`app.localhost`)`` |
| `PathPrefix` | path starts with | ``PathPrefix(`/api`)`` |
| `Path` | exact path | ``Path(`/health`)`` |
| `Header` | header value | ``Header(`X-Version`, `beta`)`` |
| `Method` | HTTP method | ``Method(`POST`)`` |
| `Query` | query parameter | ``Query(`debug`, `true`)`` |

Join with `&&` (and), `||` (or), `!` (not), and group with `( )`.

**Who wins?** If many routers match, the **longest rule** wins. That is why `beta` (host + path + header) beats `api` (host + path). To force a winner, set `priority` (a bigger number wins):
```
traefik.http.routers.api.priority=100
```

### 2. Middlewares
A middleware is a step **between the router and the service**. It can change the request, change the response, or stop the request.

```
request -> router -> [middleware 1] -> [middleware 2] -> service -> app
```

You define a middleware once (with a name), then attach it to routers. They run **in the order you list them**.

| Middleware | What it does | In this stage |
| --- | --- | --- |
| `stripPrefix` | removes part of the path (`/api/users` -> `/users`) | `api-strip` |
| `basicAuth` | asks for a username and password | `admin-auth` |
| `headers` | adds or removes headers | `security-headers` |
| `rateLimit` | limits requests per second, extra ones get `429` | `slow-down` |
| `chain` | groups several middlewares under one name | `admin-protect` |
| `redirectScheme` | redirects http to https | Stage 3 |
| `ipAllowList` | allows only some IPs | exercise |
| `compress` | gzip / brotli responses | exercise |
| `retry` | tries again if the app fails | Stage 4 |

### 3. The File provider
Dynamic config written in YAML files instead of labels. With `watch: true`, saving a file applies it live.

Use it for:
- middlewares you share between many apps,
- routes to things that are **not containers** (another server, an app on your Mac),
- things labels cannot do well (weighted services in Stage 4).

With labels, Traefik builds the service for you. In a file, you write the server URL yourself (see `dynamic/routes.yml`).

### 4. Mixing providers: `@docker` and `@file`
Each object belongs to the provider that created it. To use one from **another** provider, add the suffix:
- a router in labels using a file middleware: `security-headers@file`
- inside the same provider, the suffix is optional.

The dashboard shows the suffix on everything, so you always know where a piece of config came from.

### 5. `$$` in labels
A password hash looks like `$apr1$N6Gy...`. Docker Compose treats `$` as a variable, so in labels every `$` becomes `$$`. In YAML files (File provider) you write it normally.

## The routes in this stage
```
app.localhost/api/...                          -> api    [api-strip, security-headers]
app.localhost/api/...  + X-Version: beta       -> beta   [api-strip]
app.localhost/admin                            -> admin  [admin-auth, admin-protect]
legacy.localhost                               -> legacy (route in dynamic/routes.yml)
```

## Files
| File | Contents |
| --- | --- |
| `traefik.yml` | Static config, now with the File provider |
| `compose.yml` | 4 apps, routes and some middlewares as labels |
| `dynamic/middlewares.yml` | `security-headers`, `slow-down`, `admin-protect` (chain) |
| `dynamic/routes.yml` | A full router + service for `legacy`, no labels needed |

## Run it
```bash
cd 02-routing-middlewares
docker compose up -d

# stripPrefix: the app sees /users, and X-Learning: stage-2 in the headers
curl http://app.localhost/api/users

# header routing: look at the Hostname, it is a different container
curl -H "X-Version: beta" http://app.localhost/api/users

# basicAuth: 401 without a password, 200 with it (test / test)
curl -i http://app.localhost/admin
curl -u test:test http://app.localhost/admin

# rateLimit: send 30 fast requests, some return 429
for i in $(seq 30); do curl -s -o /dev/null -w "%{http_code} " -u test:test http://app.localhost/admin; done; echo

# File provider route
curl http://legacy.localhost
```

Open the dashboard (`http://localhost:8080/dashboard/`) and find the `@docker` and `@file` items.

## Exercises
1. Change `average` in `slow-down` to `1` and save. Did you need a restart? Run the loop again.
2. Add `priority=1000` to the `api` router. Now send the beta request again. Who answers, and why?
3. Make your own password with `openssl passwd -apr1 yourpassword` and use it in `admin-auth`.
4. Add an `ipAllowList` middleware in the file that allows only `127.0.0.1/32` and attach it to `legacy`. What happens?
5. Route `Method(`POST`)` requests on `/api` to the `beta` container.

## Next
Stage 3: HTTPS. A second entryPoint on 443, certificates, and free Let's Encrypt certificates.
