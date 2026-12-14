# Stage 1: Your first Traefik

**Goal:** run Traefik in Docker, route one app by host name, and understand the dashboard.

**You will learn:** entryPoints, routers, services, the Docker provider, static vs dynamic config, the dashboard.

## Files

| File | What it holds |
| --- | --- |
| [`traefik.yml`](traefik.yml) | Static config: ports, providers, dashboard, logs |
| [`compose.yml`](compose.yml) | Traefik + the `whoami` app, with routes written as labels (dynamic config) |

## The path of one request

```
curl http://whoami.localhost
   |
   v
EntryPoint "web" (:80)          <- from traefik.yml
   |
   v
Router "whoami"                 <- label: rule=Host(`whoami.localhost`)
   |
   v
Service "whoami"                <- Traefik created it automatically from the container
   |
   v
container whoami:80
```

## Run it

```bash
cd stage-1-first-traefik
docker compose up -d

# 1) Send a request
curl http://whoami.localhost

# 2) Run 3 copies of the app
docker compose up -d --scale whoami=3

# 3) Repeat the request a few times and watch the Hostname line change = load balancing
for i in 1 2 3 4 5 6; do curl -s http://whoami.localhost | grep Hostname; done

# 4) Open the dashboard
open http://localhost:8080/dashboard/
```

In the dashboard, go to **HTTP > Routers** and find `whoami@docker`, then open **Services** and see the 3 servers.

> Note: `@docker` at the end of the name means this router comes from the Docker provider.

## Exercises

- [ ] Add a second app (`nginx`) at `nginx.localhost` using only labels.
- [ ] Stop a container (`docker stop ...`) and watch the dashboard update by itself, with no Traefik restart.
- [ ] Move the static config from `traefik.yml` into `command:` flags (for example `--entrypoints.web.address=:80`) to learn both styles.
- [ ] Change `log.level` to `DEBUG` and read `docker compose logs -f traefik` while a new container starts.

## Done when

You can explain, without notes, how a request to `whoami.localhost` reaches the container.

## My notes

<!-- Write here what you learned, the problems you hit, and how you fixed them -->
