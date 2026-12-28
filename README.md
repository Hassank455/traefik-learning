# traefik-learning

Learning [Traefik Proxy](https://traefik.io/traefik) (v3.8) step by step: from routing with Docker labels to HTTPS, load balancing, observability, Kubernetes and production.

Each stage is its own folder with a README that explains the new concepts, commented code, and exercises.

The full plan: [PLAN.md](PLAN.md)

## Stages

### Level 1: Fundamentals
- [x] [01-first-traefik](01-first-traefik): reverse proxy, static vs dynamic config, entryPoints, providers, labels, routers, services, dashboard
- [x] [02-routing-middlewares](02-routing-middlewares): routing rules, middlewares, the File provider, `@docker` vs `@file`
- [x] [03-https](03-https): TLS termination, websecure + redirect, mkcert certificates, Let's Encrypt (ACME), TLS options, HSTS

### Level 2: Traffic and visibility
- [ ] [04-load-balancing](04-load-balancing): round robin, health checks, sticky sessions, canary (weighted), mirroring, retry, circuit breaker
- [ ] 05: Observability: access logs, Prometheus metrics, tracing, a protected dashboard

### Level 3: Kubernetes
- [ ] 06: Traefik on Kubernetes: Ingress, IngressRoute CRDs, Gateway API

### Level 4: Advanced and production
- [ ] 07: TCP and UDP, plugins, security hardening, production checklist

## Requirements
- Docker and Docker Compose
- `curl`
- `kubectl`, `helm` and `k3d` (from stage 6)

## How to run a stage
```bash
cd 01-first-traefik
docker compose up -d
docker compose logs -f traefik   # watch Traefik logs
docker compose down              # stop everything
```

⚠️ Run one stage at a time: they all use port 80.

⚠️ Every password and secret in this repo is for learning only. Never use them in production.
