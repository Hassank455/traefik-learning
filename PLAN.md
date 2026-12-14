# Learn Traefik in stages

Live version: https://claude.ai/artifact/A7jbHR7f1vjt35M2epg4Gu

## What Traefik is

Traefik (say "traffic") is an open source **reverse proxy** and **load balancer**. It sits in front of your apps, takes every request from the internet, and sends each request to the right app. Its big idea: it finds your apps by itself (from Docker, Kubernetes and others) and updates its routes live, with no restart.

**Why people use it**

- One entry door for many apps: `app1.example.com` goes to one container, `example.com/api` to another.
- Free HTTPS: it gets and renews Let's Encrypt certificates for you.
- Automatic config: you add labels to a Docker container, and Traefik routes to it in seconds.
- Extra features on the path: redirects, auth, rate limits, retries, health checks, metrics.

**The five words you must know** (everything in Traefik is built from these):

| Concept | Simple meaning | Example |
| --- | --- | --- |
| EntryPoint | A port Traefik listens on | `web` = port 80, `websecure` = port 443 |
| Router | A rule that matches a request | ``Host(`whoami.localhost`)`` |
| Middleware | A step that changes the request on the way | add a header, ask for a password |
| Service | Where the request finally goes (your app, one or many copies) | `http://whoami:80` |
| Provider | Where Traefik reads its config from | Docker labels, a YAML file, Kubernetes |

The path of one request: **EntryPoint → Router → Middlewares → Service → your app**.

```mermaid
flowchart LR
  C[Client<br/>browser/curl] --> E[EntryPoint<br/>:80 / :443]
  E --> R[Router<br/>match rule]
  R --> M[Middlewares<br/>add steps]
  M --> S[Service<br/>load balance]
  S --> A[Your app<br/>1+ copies]
  P[(Provider<br/>Docker labels, File, Kubernetes)] -.-> R
  P -.-> M
  P -.-> S
```

The provider feeds the router, middlewares and service while Traefik runs; the entryPoint is fixed at start.

**Two kinds of config**

- **Install (static) config**: set once when Traefik starts. Ports (entryPoints), providers, logs, certificate resolvers. Lives in `traefik.yml` or command-line flags.
- **Routing (dynamic) config**: routers, middlewares, services. Comes from providers and can change at any time while Traefik runs.

Mixing these two is the most common beginner mistake, so remember: *ports and providers = static; routes = dynamic*.

**The Traefik family**: Traefik Proxy is the free open source product, and it is what this plan teaches. Traefik Labs also sells Traefik Hub (API gateway and API management) and Traefik Enterprise, which build on the same Proxy.

## Lab setup

All examples run on your laptop with Docker. The current version is **Traefik Proxy v3.8**, so every example uses the image `traefik:v3.8` ([official Docker guide](https://doc.traefik.io/traefik/getting-started/docker/)).

- [ ] Install Docker Desktop (Windows/Mac) or Docker Engine + Compose plugin (Linux). Check with `docker compose version`.
- [ ] Install `curl` to test from the terminal.
- [ ] Make a folder per stage, for example `traefik-lab/stage1`, `traefik-lab/stage2`.
- [ ] Later (Stage 6) install `kubectl`, `helm` and `k3d` (or `kind`) for a small local Kubernetes cluster.
- [ ] For Stage 3 real HTTPS: a domain name you own and a small cloud server with ports 80 and 443 open (optional; you can learn with self-signed certs first).

**Tip:** any name that ends in `.localhost` (like `whoami.localhost`) points to your own machine in most browsers and in curl, so you do not need to edit your hosts file.

## Stage 1: Your first Traefik (week 1)

**Goal:** run Traefik in Docker, route one app by host name, and read the dashboard.

**Learn:** entryPoints, routers, services, the Docker provider, static vs dynamic config, the dashboard.

**Example: `stage1/traefik.yml`** (static config)

```yaml
entryPoints:
  web:
    address: ":80"

providers:
  docker:
    exposedByDefault: false   # only containers with traefik.enable=true

api:
  dashboard: true
  insecure: true              # dashboard on :8080, lab only, never in production

log:
  level: INFO
```

**Example: `stage1/compose.yml`**

```yaml
services:
  traefik:
    image: traefik:v3.8
    ports:
      - "80:80"
      - "8080:8080"   # dashboard
    volumes:
      - ./traefik.yml:/etc/traefik/traefik.yml:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro

  whoami:
    image: traefik/whoami
    labels:
      - traefik.enable=true
      - traefik.http.routers.whoami.rule=Host(`whoami.localhost`)
      - traefik.http.routers.whoami.entrypoints=web
```

**Run and test**

```bash
docker compose up -d
curl http://whoami.localhost          # shows the request as whoami saw it
docker compose up -d --scale whoami=3
curl http://whoami.localhost          # run it a few times: Hostname changes = load balancing
```

Open `http://localhost:8080/dashboard/` and find your router, its service, and the 3 servers.

**Exercises**

- [ ] Add a second app (`nginx`) at `nginx.localhost` using only labels.
- [ ] Stop a container and watch the dashboard update with no Traefik restart.
- [ ] Move the static config into `command:` flags (`--entrypoints.web.address=:80`) to see both styles.
- [ ] Set `log.level: DEBUG` and read what Traefik logs when a container starts.

**Done when:** you can explain, without notes, how a request to `whoami.localhost` reaches the container.

## Stage 2: Routing rules and middlewares (week 2)

**Goal:** route by host, path, header and method, and change requests with middlewares.

**Learn:** rule matchers (`Host`, `PathPrefix`, `Path`, `Header`, `Method`, `Query`, `HostRegexp`), `&&` / `||`, router `priority`, the File provider, and the most used middlewares: `stripPrefix`, `basicAuth`, `redirectScheme`, `headers`, `rateLimit`, `ipAllowList`, `compress`, `retry`.

**Example: two apps on one host, split by path, with auth on one**

```yaml
services:
  traefik:
    image: traefik:v3.8
    command:
      - --entrypoints.web.address=:80
      - --providers.docker.exposedByDefault=false
      - --providers.file.directory=/dynamic   # second provider: plain YAML files
      - --providers.file.watch=true
      - --api.insecure=true
    ports: ["80:80", "8080:8080"]
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./dynamic:/dynamic:ro

  api:
    image: traefik/whoami
    labels:
      - traefik.enable=true
      - traefik.http.routers.api.rule=Host(`app.localhost`) && PathPrefix(`/api`)
      - traefik.http.routers.api.middlewares=api-strip@docker,security-headers@file
      - traefik.http.middlewares.api-strip.stripprefix.prefixes=/api

  admin:
    image: traefik/whoami
    labels:
      - traefik.enable=true
      - traefik.http.routers.admin.rule=Host(`app.localhost`) && PathPrefix(`/admin`)
      - traefik.http.routers.admin.middlewares=admin-auth@docker,slow-down@file
      # user test / password test; in labels every $ must be written as $$
      - traefik.http.middlewares.admin-auth.basicauth.users=test:$$apr1$$H6uskkkW$$IgXLP6ewTrSuBkTrqE8wj/
```

**Example: `dynamic/middlewares.yml`** (File provider, reloads on save)

```yaml
http:
  middlewares:
    security-headers:
      headers:
        frameDeny: true
        contentTypeNosniff: true
        customResponseHeaders:
          X-Learning: "traefik-stage-2"
    slow-down:
      rateLimit:
        average: 5     # requests per second
        burst: 10
```

Make your own password hash with `htpasswd -nb youruser yourpassword` (from the `apache2-utils` package), then double each `$` for labels. The `@docker` and `@file` suffix says which provider a middleware lives in.

**Test**

```bash
curl -i http://app.localhost/api/hello      # whoami sees path /hello and the X-Learning header comes back
curl -i http://app.localhost/admin          # 401 Unauthorized
curl -u test:test http://app.localhost/admin
for i in $(seq 30); do curl -s -o /dev/null -w "%{http_code} " -u test:test http://app.localhost/admin; done   # some 429s
```

**Exercises**

- [ ] Route ``Header(`X-Version`, `beta`)`` to a third container.
- [ ] Make two routers match the same request and control the winner with `priority`.
- [ ] Define a whole router + service in the File provider that points to a URL outside Docker (for example `http://host.docker.internal:3000`).
- [ ] Chain middlewares with the `chain` middleware.

**Done when:** you can read any rule and say which requests it matches, and you know which provider each piece of config came from.

## Stage 3: HTTPS and Let's Encrypt (week 3)

**Goal:** serve every app over HTTPS, redirect HTTP to HTTPS, and get free certificates automatically.

**Learn:** TLS termination, the `websecure` entryPoint on 443, `tls=true` on a router, certificate resolvers (ACME), HTTP-01 vs TLS-ALPN-01 vs DNS-01 challenges, wildcard certificates, `acme.json` storage, TLS options (minimum version, ciphers).

**Part A, local:** first try HTTPS on your laptop with a self-signed certificate (make one with `mkcert whoami.localhost`) and the File provider:

```yaml
# dynamic/tls.yml
tls:
  certificates:
    - certFile: /certs/whoami.localhost.pem
      keyFile: /certs/whoami.localhost-key.pem
```

Mount the cert folder at `/certs`, add a `websecure` entryPoint on `:443`, publish port 443, and add the label `traefik.http.routers.whoami.tls=true`. Then open `https://whoami.localhost`.

**Part B, real server with a domain:** point `whoami.example.com` (your domain) to the server's IP, then:

```yaml
# traefik.yml (static)
entryPoints:
  web:
    address: ":80"
    http:
      redirections:            # every http request -> https
        entryPoint:
          to: websecure
          scheme: https
  websecure:
    address: ":443"

providers:
  docker:
    exposedByDefault: false

certificatesResolvers:
  le:
    acme:
      email: you@example.com
      storage: /letsencrypt/acme.json
      # use staging while you test, to avoid Let's Encrypt rate limits:
      caServer: https://acme-staging-v02.api.letsencrypt.org/directory
      httpChallenge:
        entryPoint: web
```

```yaml
# compose.yml
services:
  traefik:
    image: traefik:v3.8
    ports: ["80:80", "443:443"]
    volumes:
      - ./traefik.yml:/etc/traefik/traefik.yml:ro
      - ./letsencrypt:/letsencrypt
      - /var/run/docker.sock:/var/run/docker.sock:ro

  whoami:
    image: traefik/whoami
    labels:
      - traefik.enable=true
      - traefik.http.routers.whoami.rule=Host(`whoami.example.com`)
      - traefik.http.routers.whoami.entrypoints=websecure
      - traefik.http.routers.whoami.tls.certresolver=le
```

When it works with staging, delete the `caServer` line and `acme.json` and restart to get a real certificate.

**Exercises**

- [ ] Read `acme.json` and find your certificate (never share this file: it holds private keys).
- [ ] Add TLS options with `minVersion: VersionTLS12` and test with `curl -v`.
- [ ] Use a DNS-01 challenge (for example the Cloudflare provider) to get a wildcard `*.example.com` certificate.
- [ ] Add an HSTS header with the `headers` middleware (`stsSeconds`).

**Done when:** a new container with 4 labels gets a valid HTTPS certificate in under a minute, and you can explain each challenge type.

## Stage 4: Load balancing and safe releases (week 4)

**Goal:** spread traffic over many copies of an app, remove broken copies, and release a new version to a small part of users first.

**Learn:** round robin, health checks, sticky sessions, weighted round robin (canary and blue-green), traffic mirroring, the `retry` and `circuitBreaker` middlewares.

**Example: health checks and sticky sessions with labels**

```yaml
  app:
    image: traefik/whoami
    deploy:
      replicas: 3
    labels:
      - traefik.enable=true
      - traefik.http.routers.app.rule=Host(`app.localhost`)
      - traefik.http.services.app.loadbalancer.server.port=80
      - traefik.http.services.app.loadbalancer.healthcheck.path=/health
      - traefik.http.services.app.loadbalancer.healthcheck.interval=5s
      - traefik.http.services.app.loadbalancer.sticky.cookie.name=app_session
```

**Example: canary release, 90% to v1 and 10% to v2** (weighted services live in the File provider)

```yaml
# dynamic/canary.yml
http:
  routers:
    shop:
      rule: Host(`shop.localhost`)
      entryPoints: [web]
      service: shop-canary
  services:
    shop-canary:
      weighted:
        services:
          - name: shop-v1@docker
            weight: 9
          - name: shop-v2@docker
            weight: 1
```

Run two containers whose labels define the services `shop-v1` and `shop-v2` (each with `traefik.http.services.shop-v1.loadbalancer.server.port=80`, and so on).

**Test**

```bash
for i in $(seq 100); do curl -s http://shop.localhost | grep Hostname; done | sort | uniq -c   # about 90 / 10
```

**Exercises**

- [ ] Make one copy fail its health check (stop it, or point `healthcheck.path` to a 404) and watch it leave the pool in the dashboard.
- [ ] Move to 50/50, then 0/100: a full blue-green switch with no downtime.
- [ ] Add a `mirroring` service that copies 20% of traffic to v2 while users only see v1.
- [ ] Add `retry` (`attempts: 3`) and a `circuitBreaker` with `expression: NetworkErrorRatio() > 0.5`.

**Done when:** you can ship a new version to 10% of users, check it, and move to 100% by editing one file.

## Stage 5: Observability: logs, metrics, tracing (week 5)

**Goal:** see what Traefik is doing: who calls what, how fast, and what fails.

**Learn:** access logs (JSON format, filters), Prometheus metrics, Grafana dashboards, OpenTelemetry tracing, the `/ping` health endpoint, and a safe (non-insecure) dashboard.

**Example: static config additions**

```yaml
log:
  level: INFO

accessLog:
  format: json
  filters:
    statusCodes: ["400-599"]   # keep only errors, remove to log everything

ping: {}                       # GET :8080/ping returns OK

metrics:
  prometheus:
    addEntryPointsLabels: true
    addRoutersLabels: true
    addServicesLabels: true    # scrape http://traefik:8080/metrics

tracing:
  otlp:
    http:
      endpoint: http://jaeger:4318/v1/traces
```

**Example: extra services in compose.yml**

```yaml
  prometheus:
    image: prom/prometheus
    volumes: ["./prometheus.yml:/etc/prometheus/prometheus.yml:ro"]
    ports: ["9090:9090"]

  grafana:
    image: grafana/grafana
    ports: ["3000:3000"]

  jaeger:
    image: jaegertracing/all-in-one
    ports: ["16686:16686"]      # Jaeger UI
```

```yaml
# prometheus.yml
scrape_configs:
  - job_name: traefik
    static_configs:
      - targets: ["traefik:8080"]
```

**Example: protect the dashboard** (turn off `api.insecure` and route to the internal API service instead)

```yaml
    labels:
      - traefik.enable=true
      - traefik.http.routers.dash.rule=Host(`traefik.localhost`)
      - traefik.http.routers.dash.service=api@internal
      - traefik.http.routers.dash.middlewares=admin-auth@docker
```

**Exercises**

- [ ] Pipe the JSON access log into `jq` and find the slowest request (`Duration`).
- [ ] In Grafana, add Prometheus as a data source and import the official Traefik dashboard from grafana.com.
- [ ] Make a request, then find its trace in Jaeger and see the time spent in each middleware.
- [ ] Build a Prometheus query for the rate of 5xx errors per service.

**Done when:** you can answer "which service is slow or failing right now?" from a graph, not from guessing.

## Stage 6: Traefik on Kubernetes (weeks 6 and 7)

**Goal:** use Traefik as the ingress controller of a Kubernetes cluster, with all three ways of writing routes.

**Learn:** installing with Helm, the three Kubernetes providers (standard `Ingress`, Traefik CRDs like `IngressRoute` and `Middleware`, and the **Gateway API** with `Gateway` and `HTTPRoute`), cert-manager or Traefik ACME on Kubernetes, Helm values.

**Setup**

```bash
# k3s ships its own Traefik; turn it off so you install it yourself
k3d cluster create lab -p "80:80@loadbalancer" -p "443:443@loadbalancer" \
  --k3s-arg "--disable=traefik@server:0"

helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik -n traefik --create-namespace

kubectl create deployment whoami --image=traefik/whoami
kubectl expose deployment whoami --port=80
```

**Example 1: standard Ingress** (portable, works with any controller)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: whoami
spec:
  ingressClassName: traefik
  rules:
    - host: whoami.localhost
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: whoami
                port:
                  number: 80
```

**Example 2: Traefik CRDs** (`IngressRoute` + `Middleware`, full Traefik power)

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: strip-api
spec:
  stripPrefix:
    prefixes: ["/api"]
---
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: whoami-api
spec:
  entryPoints: [web]
  routes:
    - match: Host(`whoami.localhost`) && PathPrefix(`/api`)
      kind: Rule
      middlewares:
        - name: strip-api
      services:
        - name: whoami
          port: 80
```

**Example 3: Gateway API** (the new Kubernetes standard). Turn it on with `helm upgrade traefik traefik/traefik -n traefik --reuse-values --set providers.kubernetesGateway.enabled=true`, then:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: whoami
spec:
  parentRefs:
    - name: traefik-gateway      # the Gateway the Helm chart creates
      namespace: traefik
  hostnames: ["gw.localhost"]
  rules:
    - backendRefs:
        - name: whoami
          port: 80
```

If `kubectl get crd | grep gateway` shows nothing, install the Gateway API CRDs first from the [Gateway API releases page](https://github.com/kubernetes-sigs/gateway-api/releases).

**Exercises**

- [ ] Scale `whoami` to 5 pods and watch Traefik pick them up.
- [ ] Write the Stage 4 canary as a `TraefikService` CRD with weights.
- [ ] Add HTTPS with cert-manager, or with Traefik's own ACME and a persistent volume.
- [ ] Read the chart's `values.yaml` and set resources, replicas and logs through a values file.

**Done when:** you can expose a new app on Kubernetes in all three styles and say when to pick each (Ingress for portability, IngressRoute for Traefik features, Gateway API for the future standard).

## Stage 7: Advanced topics and production (week 8 and after)

**Goal:** handle non-HTTP traffic, extend Traefik, and run it safely in production.

**Learn:** TCP and UDP routers, `HostSNI` and TLS passthrough, plugins (Go with Yaegi, and WebAssembly), HTTP/3, gRPC and WebSockets, Docker socket security, high availability, upgrades from v2 to v3.

**Example: TCP router for PostgreSQL**

```yaml
# static
entryPoints:
  postgres:
    address: ":5432"
```

```yaml
  db:
    image: postgres:17
    environment: [POSTGRES_PASSWORD=lab]
    labels:
      - traefik.enable=true
      - traefik.tcp.routers.db.rule=HostSNI(`*`)     # no TLS, so match everything
      - traefik.tcp.routers.db.entrypoints=postgres
      - traefik.tcp.services.db.loadbalancer.server.port=5432
```

Test with `psql -h localhost -U postgres`. Then try TLS passthrough: the rule ``HostSNI(`db.example.com`)`` with `tls.passthrough=true`.

**Example: load a plugin** (browse them at [plugins.traefik.io](https://plugins.traefik.io); take the latest version from the plugin page)

```yaml
# static
experimental:
  plugins:
    demo:
      moduleName: github.com/traefik/plugindemo
      version: vX.Y.Z      # copy from the plugin page
```

```yaml
# dynamic: use it like any middleware
http:
  middlewares:
    my-plugin:
      plugin:
        demo:
          headers:
            X-Demo: hello
```

**Production checklist**

- [ ] Never use `api.insecure=true`; protect the dashboard (Stage 5).
- [ ] Do not give Traefik the raw Docker socket: put a socket proxy (for example `tecnativa/docker-socket-proxy`) in between, read-only.
- [ ] Pin the image to a version (`traefik:v3.8`), not `latest`, and read the changelog before upgrades.
- [ ] Use `exposedByDefault=false` so only labelled containers are public.
- [ ] Set timeouts on entryPoints (`transport.respondingTimeouts`) and limits with `rateLimit` and `inFlightReq`.
- [ ] Back up `acme.json` and keep it at file mode 600.
- [ ] For high availability on Kubernetes, run 2 or more replicas and use cert-manager (Traefik's own ACME does not share certificates between replicas).
- [ ] Set up alerts on 5xx rate and certificate expiry from the Stage 5 metrics.

**Exercises**

- [ ] Expose a UDP service (for example a DNS server) with a `udp` router.
- [ ] Write a tiny plugin of your own using the `plugindemo` repository as a template, in local mode (`experimental.localPlugins`).
- [ ] Read the [v2 to v3 migration guide](https://doc.traefik.io/traefik/migrate/v2-to-v3/) and list 5 things that changed (for example `ipWhiteList` became `ipAllowList`).
- [ ] Build a final project: one server with 3 apps, HTTPS, auth, rate limits, canary, metrics and tracing, all from one `compose.yml`.

**Done when:** your final project runs, and you can defend each security choice in it.

## Schedule and resources

At about 5 to 6 hours a week, the plan takes about 8 weeks. Go slower if you need to: finishing each "Done when" matters more than the dates.

1. Week 1: Stage 1, first Traefik with Docker
2. Week 2: Stage 2, rules and middlewares
3. Week 3: Stage 3, HTTPS and Let's Encrypt
4. Week 4: Stage 4, load balancing and canary
5. Week 5: Stage 5, logs, metrics, tracing
6. Weeks 6 and 7: Stage 6, Kubernetes
7. Week 8 and after: Stage 7, advanced topics and the final project

**How to study each stage:** read the matching docs section, type the examples yourself (do not copy and paste), break something on purpose, then fix it using the dashboard and the logs.

**Sources and resources**

- [Traefik Proxy product page](https://traefik.io/traefik): features and the current version (v3.8)
- [Official documentation](https://doc.traefik.io/traefik/): sections What is Traefik, Getting Started, Setup, Expose, Secure, Observe, Extend, Migrate, Reference
- [Getting started with Docker](https://doc.traefik.io/traefik/getting-started/docker/): the base for Stage 1
- [Migrate v2 to v3](https://doc.traefik.io/traefik/migrate/v2-to-v3/): many blog posts online still use v2 syntax, so check here when an example fails
- [Plugin catalog](https://plugins.traefik.io)
- [Traefik Helm chart](https://github.com/traefik/traefik-helm-chart)
- [Traefik source on GitHub](https://github.com/traefik/traefik) and the [community forum](https://community.traefik.io) for questions
