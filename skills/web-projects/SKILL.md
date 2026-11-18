---
name: web-projects
description: >
  How a web project is laid out and run: docker compose for every service, a four-digit host port
  scheme so projects on one machine never collide, a sketches/ directory of HTML and CSS screens, and
  scripts/dev.sh and scripts/deploy.sh as the only two commands. Use when starting a new web project,
  adding a service to one, wiring up Postgres, choosing a port, or setting up a deploy to the
  DigitalOcean droplet. Trigger on: new project, project layout, scaffold, docker compose, Dockerfile,
  postgres, port conflict, address already in use, 5432, 3000, nextjs, tailwind, sketches, mockup,
  dev script, deploy, droplet, doctl, Caddy, staging, environment variables.
---

# Web projects

One shape, used by every project on the machine, so that a second project is
not a second set of decisions. The claim: **every service runs in a container,
every host port is allocated, and there are exactly two commands — one to work,
one to ship.**

## The layout

```
docker-compose.yml        the dev stack: db, backend, frontend
docker-compose.prod.yml   what it becomes on the box; merged over the above
frontend/                 the frontend, and its own Dockerfile
backend/                  the backend, and its own Dockerfile
.env.example              every variable, with safe values; .env is gitignored
scripts/dev.sh            bring the stack up and follow its logs
scripts/deploy.sh         build here, ship to the box, swap
sketches/                 screens drawn in HTML and CSS before they are built
docs/PORTS.md             this project's block of the port scheme
```

**One directory per container**, named after the service, holding that
service's source, its dependency manifest and its `Dockerfile` — so a
service's `build:` is a `context:` of its own directory and nothing else, and
a `npm install` or a dependency bump cannot reach across into another
container's image. The directory name, the compose service name and the image
name are the same word.

Only what belongs to the whole project sits at the root: the compose files,
`scripts/`, `sketches/`, `docs/`. A project with no backend of its own drops
that directory and that service, and keeps everything else.

The database is Postgres unless the project has a reason not to be — pinned to a
major version, because Postgres does not upgrade its data directory
across majors and a tag change there is a container that will not start.

## Services

Default frontend is **Next.js with TypeScript and Tailwind**. Backend is
whatever the project is written in. Both are built on a laptop, never on the
box.

A service whose build genuinely needs the whole repository as its context — a
language with one lockfile and a workspace of crates or packages, say — keeps
its `Dockerfile` at `deploy/<service>/Dockerfile` with a `.dockerignore` beside
it, rather than pretending to a directory it does not own. That is the
exception, and it is worth saying in a comment where it happens.

Everything is a service in `docker-compose.yml`, including the ones only a
laptop runs — put those behind a `profiles:` entry so a bare `up` on the box
cannot start them. The database gets a `healthcheck`, and anything that talks to
it gets `depends_on: {db: {condition: service_healthy}}`; without that a cold
`up` races Postgres and fails in a way that reads as a code bug.

Secrets reach a container through `environment:` passthrough from `.env`, never
baked into the image, where `docker history` keeps them for anyone who pulls it.
A variable the service cannot run without is `${VAR:?}` so a missing one fails
at `up` naming itself.

## Ports

Every host port is four digits, `7PSE`:

| Digit | Means | Values |
| --- | --- | --- |
| `7` | one of ours | above 1024, far below the ephemeral range |
| `P` | the project | one digit per project on the machine |
| `S` | the service's role | `1` database, `2` backend, `3` frontend, `4` site, `5`–`9` spare |
| `E` | the environment | `0` a laptop, `1` the box |

So `7120` is project 1's backend on a laptop and `7221` is project 2's backend
on the box. The role digit means the same thing everywhere, which is the point:
a port is read rather than remembered.

**Only the host side follows this.** Inside the network a service keeps the
number its ecosystem expects — Postgres on 5432, a web app on 3000 — because
there is nothing to collide with there and a surprising number is its own cost.

Publish on `127.0.0.1` unless another device has to reach it. A database is
never published on anything else.

Each project records its own block in `docs/PORTS.md`, with a row per allocated
port. The machine-wide list of which project owns which `P` digit is kept
outside every repository: the projects are independent and none of them
publishes the others' layout. Read it before claiming a digit.

## Sketches

`sketches/` holds the screens drawn in plain HTML and CSS before they are built
in the real stack, so a screen is argued about once rather than three times.
Nothing in there runs; every file is a picture, and `sketches/index.html` links
them all.

What earns its place:

- One board per platform — a single scrollable page with every screen of the
  app on it, one under the other. A screen is drawn once, on its board, and
  nowhere else.
- A flow board for anything with branches (onboarding, checkout), with an arrow
  for every way the app gets from one screen to the next.
- `design-language.html` — every control the app draws, once, with a note on why
  it is the way it is. Read before designing anything new.
- `shared/theme.css` — the colour ramps and the **roles** (`--bg`, `--text`,
  `--accent`). A screen only ever names a role. The app's own stylesheet carries
  the same role names, and they stay in step.

## The two commands

`scripts/dev.sh` with no arguments brings the whole stack up **detached** and
then follows its logs. Leave it in a window of its own. Detached is the point: a
plain `docker compose up` ties the containers to the terminal it was typed in,
so a restart means interrupting the window somebody is reading. Here nothing
owns the containers but the daemon and that window is only a reader.

Every other use is a one-shot subcommand that returns as soon as the daemon has
done as asked, prints no logs, and can be called from another pane, a script, or
an agent:

```
./scripts/dev.sh restart <service>   restart, same image
./scripts/dev.sh build <service>     rebuild after a code change, and swap
./scripts/dev.sh up / down / ps
```

`scripts/deploy.sh` is the same shape pointed at the droplet. See
`references/deploying.md`.

## Writing it down

Two files carry what a reader cannot infer: `docs/PORTS.md` for the block, and
comments in `docker-compose.yml` for anything that would otherwise look
arbitrary — why a port is that number, why a service is behind a profile, why a
volume is a bind mount on the box and a named volume on a laptop. The compose
file is read far more often than it is written.
