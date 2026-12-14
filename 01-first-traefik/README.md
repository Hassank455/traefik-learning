# Stage 1: Your first Traefik

## What you will learn
- What a **reverse proxy** is, and why Traefik is different from Nginx.
- The difference between **static** and **dynamic** configuration (the most important idea in Traefik).
- **entryPoints**: the ports Traefik listens on.
- **providers**: where Traefik reads its routes from, starting with the Docker provider.
- **labels**: how you write routes on a Docker container.
- **routers** and **rules**: how a request is matched.
- **services**: where the request goes, and how Traefik load balances between copies.
- The **dashboard**, and why `api.insecure` is for learning only.

## New concepts

### 1. Reverse proxy
A reverse proxy is a server that sits **in front of** your apps. The client (browser, `curl`, mobile app) only talks to the proxy. The proxy decides which app should answer, forwards the request, and returns the answer.

```
                       ┌──> app A (shop)
client ──> Traefik ────┼──> app B (api)
                       └──> app C (admin)
```

Why use one?
- **One entry door** for many apps: one IP, ports 80 and 443 only, and the apps stay hidden.
- **HTTPS in one place** (stage 3): the apps can speak plain HTTP inside the network.
- **Load balancing** between many copies of the same app.
- **Shared features** like auth, rate limits and logs, written once instead of in every app.

**What makes Traefik different:** with Nginx you write a config file by hand and reload it. Traefik **discovers** your apps by itself (from Docker, Kubernetes and others) and updates its routes live, with no reload.

### 2. Static vs dynamic configuration
Traefik has two kinds of configuration. Mixing them up is the most common beginner mistake.

| | Static | Dynamic |
| --- | --- | --- |
| What | entryPoints, providers, logs, dashboard, certificate resolvers | routers, middlewares, services |
| Where | `traefik.yml`, or command-line flags, or env variables | Docker labels, YAML files, Kubernetes objects |
| When it is read | **once**, when Traefik starts | **all the time**, changes apply live |
| To apply a change | restart Traefik | nothing, just save |

Easy way to remember: **ports and providers = static. Routes = dynamic.**

Every static option has three spellings. They do the same thing, choose one:
- File: `entryPoints.web.address: ":80"` in `traefik.yml`
- Flag: `--entrypoints.web.address=:80`
- Environment variable: `TRAEFIK_ENTRYPOINTS_WEB_ADDRESS=:80`

### 3. entryPoints
An entryPoint is a **port that Traefik listens on**, with a name you choose.

```yaml
entryPoints:
  web:              # the name
    address: ":80"  # the port
```

Later, a router says which entryPoints it accepts requests from (`entrypoints=web`). In stage 3 we add a second one, `websecure` on `:443`, for HTTPS.

⚠️ The entryPoint is the port **inside** the container. You still need `ports: - "80:80"` in `compose.yml` to open it on your machine.

### 4. providers
A provider is **a source of dynamic configuration**. Traefik watches it and updates the routes when it changes.

| Provider | Reads routes from | Stage |
| --- | --- | --- |
| `docker` | labels on containers | 1 |
| `file` | YAML or TOML files in a folder | 2 |
| `kubernetesIngress`, `kubernetesCRD`, `kubernetesGateway` | Kubernetes objects | 6 |

You can use many providers at the same time. Each router, middleware and service gets a suffix that shows where it came from: `whoami@docker`, `auth@file`, `api@internal` (built into Traefik).

**The Docker provider** connects to the Docker socket `/var/run/docker.sock`. Through it, Traefik sees every container, reads its labels, and gets an event the moment a container starts or stops.

⚠️ Anyone who can use the Docker socket controls all of Docker on that machine. We mount it read-only (`:ro`) here, and in stage 7 we put a socket proxy in front of it.

**`exposedByDefault: false`**: Traefik ignores every container unless it has the label `traefik.enable=true`. Always use this. Without it, every container you start (a database, a cache) gets a public route automatically.

### 5. labels
A Docker label is a `key=value` text attached to a container. Docker itself does not care about them. Traefik reads them as dynamic config.

The shape of every Traefik label:

```
traefik.<protocol>.<kind>.<name>.<option>=<value>
         http       routers  whoami  rule      Host(`whoami.localhost`)
         tcp        services          entrypoints
         udp        middlewares
```

- `<protocol>`: `http` for websites and APIs, `tcp` and `udp` for other traffic (stage 7).
- `<kind>`: `routers`, `services` or `middlewares`.
- `<name>`: any name you choose. Labels with the same name belong to the same object.
- `<option>`: the setting, for example `rule` or `entrypoints`.

⚠️ Inside labels, a `$` must be written as `$$`, because Docker Compose uses `$` for variables. This matters for passwords in stage 2.

### 6. routers and rules
A router **decides if a request is for it**. It has:
- a **rule** that matches the request,
- the **entryPoints** it listens on,
- the **service** to send matching requests to,
- (later) **middlewares** to run before the service.

The most used rule matchers:

| Matcher | Matches | Example |
| --- | --- | --- |
| ``Host(`...`)`` | the domain name | ``Host(`whoami.localhost`)`` |
| ``PathPrefix(`...`)`` | paths that start with it | ``PathPrefix(`/api`)`` |
| ``Path(`...`)`` | the exact path | ``Path(`/health`)`` |
| ``Method(`...`)`` | the HTTP method | ``Method(`POST`)`` |
| ``Header(`name`, `value`)`` | a header value | ``Header(`X-Version`, `beta`)`` |

Combine them with `&&` (and), `||` (or) and `!` (not). The values go between backticks `` ` ``.

When two routers match the same request, the one with the **longest rule** wins by default. You can change this with `priority` (stage 2).

### 7. services and load balancing
A service is **where the request finally goes**: a list of servers (URLs) plus a load balancer.

With the Docker provider you often do not write a service at all. Traefik creates one per container, named after it, using the port the image `EXPOSE`s. If an image exposes several ports, or none, set it yourself:

```
traefik.http.services.whoami.loadbalancer.server.port=80
```

When you run several copies (`--scale whoami=3`), Traefik adds every copy to the same service and sends requests to them in turn. This is called **round robin**. You will see the `Hostname` in the `whoami` answer change from request to request.

### 8. The dashboard and the API
Traefik has a built-in read-only web UI that shows every entryPoint, router, service and middleware, and where each came from. It is the best tool to debug "why does my route not work?".

`api.insecure: true` opens it on port 8080 with **no password**. That is fine on your laptop, never on a server. In stage 5 we protect it with a router and basic auth instead.

### 9. `.localhost` domains
Names that end with `.localhost` (`whoami.localhost`, `nginx.localhost`) point to your own machine (127.0.0.1) in curl and in most browsers. So you can test host-based routing without buying a domain or editing `/etc/hosts`.

### 10. The request path in this stage

```
curl http://whoami.localhost
   │
   ▼
EntryPoint "web" (:80)          <- traefik.yml (static)
   │
   ▼
Router "whoami"                 <- label: rule=Host(`whoami.localhost`) (dynamic)
   │
   ▼
Service "whoami"                <- created automatically from the container
   │
   ▼
container whoami:80 (1 or more copies)
```

## Files

| File | Contents |
| --- | --- |
| `traefik.yml` | Static config: the `web` entryPoint, the Docker provider, the dashboard, logs. Every line has a comment |
| `compose.yml` | The `traefik` and `whoami` containers. The route is written as labels on `whoami`. Every line has a comment |

## Run it
```bash
cd 01-first-traefik
docker compose up -d
docker compose logs -f traefik
```

Then:
```bash
# 1) Send a request through Traefik
curl http://whoami.localhost

# 2) Run 3 copies of the app
docker compose up -d --scale whoami=3

# 3) Send 6 requests and watch the Hostname line change = load balancing
for i in 1 2 3 4 5 6; do curl -s http://whoami.localhost | grep Hostname; done

# 4) Open the dashboard
open http://localhost:8080/dashboard/
```

In the dashboard, open **HTTP > Routers** and find `whoami@docker`. Then open **HTTP > Services** and see the 3 servers.

## Tested
The YAML files were checked for syntax, and the config follows the Traefik v3.8 Docker guide. They were **not** run with Docker yet, so if you hit an error, send it over.

## Exercises
1. **A second app:** add an `nginx` service at `nginx.localhost` using only labels. Do you need to restart Traefik?
2. **Live updates:** run `docker compose stop whoami` and refresh the dashboard. Then start it again. What changed, and did Traefik restart?
3. **No `traefik.enable`:** remove the `traefik.enable=true` label and run `docker compose up -d`. What does `curl` return now? Why?
4. **Three spellings:** delete the `volumes` line for `traefik.yml` and write the same static config as `command:` flags (for example `--entrypoints.web.address=:80`).
5. **Debug logs:** set `log.level: DEBUG`, restart Traefik, start a new container, and read what Traefik logs.

## Next
In stage 2 we write more powerful routing rules (path, header, method) and meet **middlewares**: auth, redirects, headers, rate limits. We also add a second provider, the **File provider**.
