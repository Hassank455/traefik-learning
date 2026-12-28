# Stage 4: Load balancing and safe releases

## What you will learn
- How Traefik spreads requests over many copies (round robin).
- Health checks: removing a broken copy automatically.
- Sticky sessions: keeping one user on one copy.
- Canary and blue-green releases with weighted services.
- Traffic mirroring (shadow traffic).
- Retry and circuit breaker middlewares.

## Diagrams

![Load balancing and health checks](diagrams/load-balancing-health.drawio.svg)

![Canary and mirroring](diagrams/canary-mirroring.drawio.svg)

![Sticky sessions](diagrams/sticky-sessions.drawio.svg)

> The `.drawio.svg` files open in [draw.io](https://app.diagrams.net) and stay editable.

## New concepts

### 1. Load balancer and round robin
Every service has a load balancer with a list of **servers** (copies). By default Traefik uses **round robin**: copy 1, copy 2, copy 3, copy 1 ... With the Docker provider, every container with the same service labels becomes one server.

### 2. Health checks
Traefik calls a URL on **every copy** on a timer. If a copy fails (error status, or no answer before the timeout), it leaves the pool. When it passes again, it comes back.

| Label option | Meaning |
| --- | --- |
| `healthcheck.path=/health` | the URL to call |
| `healthcheck.interval=5s` | how often |
| `healthcheck.timeout=2s` | how long to wait for an answer |

Without health checks, Traefik keeps sending users to a broken copy. For your Node apps, add a small `/health` route that checks the database too.

### 3. Sticky sessions
Some apps keep user data **in memory** (an old session store, a WebSocket). Then each user must stay on the same copy. Traefik sets a cookie on the first answer that names the copy, and later requests that send the cookie go to the same one.

⚠️ Sticky sessions are a workaround. Better: keep sessions in Redis, so any copy can serve any user.

### 4. Weighted round robin: canary and blue-green
A **weighted** service is a service made of other services, each with a weight. It is written in the File provider (`dynamic/canary.yml`).

| Weights v1 / v2 | Name | Meaning |
| --- | --- | --- |
| 9 / 1 | canary | 10% of users try v2, watch the errors |
| 5 / 5 | | half and half |
| 0 / 1 | blue-green switch | everyone on v2, v1 stays ready for a rollback |

Change the numbers and save: the split changes live, with no downtime.

### 5. Mirroring
The **main** service answers the client. A **copy** of some requests also goes to the mirror, and its answer is thrown away. You test v2 with real traffic, and no user can ever see a v2 bug.

⚠️ Be careful with requests that **change data** (POST to a real database): the mirror would do the change twice.

### 6. Retry and circuit breaker
| Middleware | What it does | When it helps |
| --- | --- | --- |
| `retry` | tries again (maybe on another copy) when a copy cannot be reached | a copy just restarted |
| `circuitBreaker` | when errors pass a limit, answers `503` at once for a while | the app is overloaded, give it time to recover |

The breaker has 3 states: **closed** (normal), **open** (all requests get 503 for `fallbackDuration`), **recovering** (traffic slowly comes back for `recoveryDuration`).

### 7. One container, two services
The `app` container defines two services (`app` and `app-sticky`). When that happens, every router must name its service with `routers.<name>.service=...`, or Traefik cannot know which one to use.

## Files
| File | Contents |
| --- | --- |
| `traefik.yml` | Static config: `web` entryPoint, Docker + File providers |
| `compose.yml` | `app` x3 (health checks, sticky), `shop-v1`, `shop-v2` |
| `dynamic/canary.yml` | Weighted service: 90% v1, 10% v2 |
| `dynamic/mirroring.yml` | Mirroring service: copy 20% to v2 |
| `dynamic/resilience.yml` | `retry`, `circuitBreaker`, and a chain of both |
| `diagrams/` | draw.io diagrams |

## Run it
```bash
cd 04-load-balancing
docker compose up -d

# 1) Round robin: the Hostname changes every time
for i in $(seq 6); do curl -s http://app.localhost | grep Hostname; done

# 2) Health check: make ONE copy unhealthy (whoami lets you change its /health status)
curl -X POST -d '500' http://app.localhost/health
sleep 6
for i in $(seq 6); do curl -s http://app.localhost | grep Hostname; done   # only 2 names now
# look at HTTP > Services > app in the dashboard: one server is red

# 3) Sticky: keep the cookie in a file and send it back
curl -s -c /tmp/jar -b /tmp/jar http://sticky.localhost | grep Hostname   # repeat: same name every time
curl -s http://sticky.localhost | grep Hostname                            # no cookie: changes

# 4) Canary: count the versions over 100 requests (about 90 / 10)
for i in $(seq 100); do curl -s http://shop.localhost | grep Name; done | sort | uniq -c

# 5) Mirroring: you always get shop-v1, but shop-v2 logs some requests
for i in $(seq 20); do curl -s http://mirror.localhost | grep Name; done | sort | uniq -c
docker compose logs shop-v2 | tail
```

To make the unhealthy copy healthy again, restart the stage: `docker compose up -d --force-recreate app`.

## Exercises
1. Change the canary weights to `5 / 5`, then `0 / 1`, and run the count again. Did you restart anything?
2. Stop one `app` copy with `docker stop`. How many requests fail before Traefik notices? (With and without the health check.)
3. In the sticky test, delete the cookie file. What happens?
4. Change the mirroring `percent` to 100 and compare the request counts in the `shop-v1` and `shop-v2` logs.
5. Set the circuit breaker to `ResponseCodeRatio(500, 600, 0, 600) > 0.01`, make one copy return 500, and watch the 503s appear.

## Next
Stage 5: observability. Access logs, Prometheus metrics, Grafana, tracing, and a protected dashboard.
