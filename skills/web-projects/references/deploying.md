# Deploying

There is **one DigitalOcean droplet**, and it serves every project. A deploy is
therefore always a guest on a machine that is already running somebody else's
service, which is where most of the rules below come from.

`doctl` is installed and authenticated. Use it for anything about the machine
itself — size, snapshots, volumes, firewall, DNS — rather than clicking in the
dashboard:

```sh
doctl compute droplet list
doctl compute droplet-action resize <id> --size s-2vcpu-4gb   # reversible
doctl compute volume list
doctl compute domain records list <domain>
```

Disk growth is **permanent** on a droplet; CPU and RAM go up and down freely.
So size at the bottom and raise when something actually needs it.

## The shape of a deploy

Images are built on the laptop and shipped over ssh. The box runs containers,
Postgres and Caddy, and nothing else — no toolchain, no Node, no source, no git.
A deploy that depends on nothing but ssh still works on the day GitHub is down,
which is also why there is no registry and no CI in the path.

`scripts/deploy.sh` is the whole interface, every subcommand returning as soon
as the daemon has done as asked:

```
./scripts/deploy.sh ship          build here, load it there, swap
./scripts/deploy.sh rollback SHA  run an image the box already has
./scripts/deploy.sh up / down / restart / ps
./scripts/deploy.sh logs          the last few minutes, and return
./scripts/deploy.sh watch         follow them, in a window of its own
./scripts/deploy.sh health        ask every name, through the proxy
```

`logs` and `watch` are the two halves of one question on purpose: `logs`
returns, so a script or an agent can call it; `watch` is a window you leave
open.

What `ship` does:

1. Resolve `HEAD` once and export it with `git archive` into a temp directory.
   Everything below reads from that export — the compose files and scripts are
   as much a part of a commit as the code, and taking half a deploy from the
   working tree is a lie about what shipped. Print the files that are staying
   behind if the tree is dirty.
2. `docker build` each service tagged with the short sha, passing the sha in as
   a build arg so every log line names the commit it came from.
3. `scp` the compose files to `/srv/<project>` on the box.
4. `docker save ... | gzip | ssh ... "gunzip | docker load"`. One archive for
   every image, so the shared base layers cross the wire once.
5. Write the sha to `.sha` on the box, then `up -d`. `docker-compose.prod.yml`
   reads `${PROJECT_SHA:?}` to pick the tag, so the box never has a `latest` and
   the previous commit's image is still there under its own name — which is the
   whole of a rollback when there is no source on the box to rebuild from.
6. Prune all but the last few commits' images, after the swap. Every ship lands
   megabytes on a small disk and a trim nobody has to remember is the only kind
   that happens.

`/srv/<project>` holds configuration only — the two compose files and the box's
`.env`. It is not a checkout.

## Two files on the box are never overwritten

- **`.env`** — that box's secrets. Resetting it logs everybody out.
- **`Caddyfile`** — it names *every* project the machine serves, so replacing it
  with one project's share takes an unrelated site down. Keep your share at
  `deploy/box/Caddyfile` in the repo and merge it into the box's file by hand.

## Prod differs from dev by as little as possible

`docker-compose.prod.yml` is merged over `docker-compose.yml`, never used alone:

```sh
COMPOSE_PROFILES=server docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

Almost everything in it only *adds*: `restart: unless-stopped`, bounded
`logging` (Docker's default log file is unbounded and fills a disk in weeks),
and `image:` superseding the dev file's `build:`. Anything that has to *differ*
between a laptop and the box is better as a variable in the dev file.

Compose **appends** lists on merge, so a port needs `ports: !override` to be
replaced — or `!override []` to be taken away. Forgetting that is how a laptop's
`0.0.0.0` publish reaches the box. On the box Caddy reaches every service by
name over the compose network, so publish nothing unless a shell on the box
needs to ask it something directly, and then only on loopback with the `1`
environment digit.
