# Stage 1: Your first Traefik

## What you will learn
- What a reverse proxy is.
- Static vs dynamic configuration.
- entryPoints, providers, labels, routers, services.
- The dashboard.

## New concepts

### 1. Reverse proxy
A server that sits **in front of** your apps. Clients talk only to the proxy, and it forwards each request to the right app.

```
                       ┌──> app A
client ──> Traefik ────┼──> app B
                       └──> app C
```

Unlike Nginx, Traefik **discovers** your apps by itself (from Docker, Kubernetes...) and updates routes live, with no reload.

### 2. Static vs dynamic configuration
| | Static | Dynamic |
| --- | --- | --- |
| What | entryPoints, providers, logs, dashboard | routers, middlewares, services |
| Where | `traefik.yml` or CLI flags | Docker labels, YAML files, Kubernetes |
| Applied | once, at start (restart needed) | live, no restart |

Remember: **ports and providers = static. Routes = dynamic.**

### 3. entryPoints
A named port Traefik listens on: `web` = `:80`. You still need `ports: - "80:80"` in `compose.yml` to open it on your machine.

### 4. providers
Where Traefik reads routes from. Here: `docker` (container labels). Later: `file` (stage 2) and Kubernetes (stage 6).

The suffix shows the source: `whoami@docker`, `auth@file`, `api@internal`.

`exposedByDefault: false` means only containers with `traefik.enable=true` get a route. Always use it.

⚠️ The Docker socket gives full control of Docker. We mount it read-only (`:ro`) and secure it more in stage 7.

### 5. labels
Routes written on a container:

```
traefik.<http|tcp|udp>.<routers|services|middlewares>.<name>.<option>=<value>
```

Labels with the same `<name>` belong to the same object. In labels, write `$` as `$$`.

### 6. routers and rules
A router matches requests with a **rule** and sends them to a service.

| Matcher | Example |
| --- | --- |
| `Host` | ``Host(`whoami.localhost`)`` |
| `PathPrefix` | ``PathPrefix(`/api`)`` |
| `Method` | ``Method(`POST`)`` |
| `Header` | ``Header(`X-Version`, `beta`)`` |

Combine with `&&`, `||`, `!`. If two routers match, the longer rule wins.

### 7. services and load balancing
Where the request finally goes. With Docker, Traefik creates the service for you from the container's exposed port. Run several copies and Traefik sends requests to each in turn (**round robin**).

### 8. Dashboard
A web UI showing all routers, services and middlewares. `api.insecure: true` opens it on `:8080` with no password: learning only.

> Tip: `*.localhost` names point to your own machine, so no domain or `/etc/hosts` edit is needed.

## Files

| File | Contents |
| --- | --- |
| `traefik.yml` | Static config, every line commented |
| `compose.yml` | Traefik + `whoami`, route written as labels, every line commented |

## Run it
```bash
cd 01-first-traefik
docker compose up -d
curl http://whoami.localhost

docker compose up -d --scale whoami=3
for i in 1 2 3 4 5 6; do curl -s http://whoami.localhost | grep Hostname; done

open http://localhost:8080/dashboard/
```

## Exercises
1. Add `nginx` at `nginx.localhost` using only labels. Did Traefik need a restart?
2. Stop `whoami` and watch the dashboard. Then start it again.
3. Remove `traefik.enable=true`. What does `curl` return now, and why?
4. Rewrite `traefik.yml` as `command:` flags (`--entrypoints.web.address=:80`).

## Next
Stage 2: more routing rules, **middlewares** (auth, headers, rate limits), and the **File provider**.
