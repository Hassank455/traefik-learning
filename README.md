# Traefik Learning

My hands-on journey learning [Traefik Proxy](https://traefik.io/traefik) (v3.8), stage by stage.

Each stage lives in its own folder, with code that has comments explaining every line.

- **The full plan:** [PLAN.md](PLAN.md)
- **Requirements:** Docker Desktop + `curl`

## Progress

| Stage | Topic | Folder | Status |
| --- | --- | --- | --- |
| 1 | First Traefik with Docker | [stage-1-first-traefik](stage-1-first-traefik/) | In progress |
| 2 | Routing rules and middlewares | stage-2-routing-middlewares | Not started |
| 3 | HTTPS and Let's Encrypt | stage-3-https | Not started |
| 4 | Load balancing and canary | stage-4-load-balancing | Not started |
| 5 | Logs, metrics, tracing | stage-5-observability | Not started |
| 6 | Traefik on Kubernetes | stage-6-kubernetes | Not started |
| 7 | Advanced topics and production | stage-7-advanced | Not started |

## How to run any stage

```bash
cd stage-1-first-traefik
docker compose up -d
docker compose logs -f traefik   # watch Traefik logs
docker compose down              # stop everything
```

> Only one stage at a time: they all use port 80, so stop the old stage before you start the next.
