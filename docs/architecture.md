# Architecture

Our Reading List app runs as two containers, started together with Docker Compose.

## Tiers

The stack has two tiers:

| Tier | Service | Image | Job |
|---|---|---|---|
| Application | `app` | `norman705/team-13:stage-2`, built from our `Dockerfile` | the FastAPI app: pages, forms, logic |
| Data | `db` | `postgres:17-alpine` | stores the entries |

There is no proxy in front of the app. The browser talks to `app` directly.

## Sketch

```mermaid
flowchart LR
    B[Browser] -- "localhost:8080" --> A
    subgraph N[Compose network]
        A["app<br/>port 8000"] -- "db:5432" --> D["db<br/>Postgres, port 5432"]
        D --- V[("volume db-data")]
    end
```

## Who talks to whom

- **Browser → app.** The browser opens `http://localhost:8080`. The port mapping `8080:8000` forwards laptop port 8080 to port 8000 inside the `app` container, where uvicorn listens on `0.0.0.0`.
- **app → db.** The app connects to the database at `db:5432`.
- **db → nobody.** The database only answers; it starts no connections.

## The Compose network

Compose puts both services on one network, `team-13_default`. On this network,
every service is reachable under its service name. The app uses `db` as the host
name, and the network's DNS translates it into the database container's IP
address. We never write an IP address anywhere.

The app must not use `localhost` to reach the database: inside the app container,
`localhost` means the app container itself, not the database.

## Ports: 8080:8000 versus 5432

Only `app` publishes a port (`8080:8000`), so it is the only way into the stack
from the laptop. The database listens on port 5432, but only inside the Compose
network: `db` has no `ports:` entry, so nothing outside the stack can reach it.
This keeps the database hidden from the outside, which is safer.

## Configuration through environment variables

The database password is not in the repository. Compose reads it from the file
`.env`, which is listed in `.gitignore`, and fills in `${POSTGRES_PASSWORD}` in
`compose.yaml`:

- `db` receives it as `POSTGRES_PASSWORD` and uses it to create the user `things`.
- `app` receives it inside `DATABASE_URL`, which tells the app where the database
  is and how to log in.

If `.env` is missing, Compose stops with "set it in .env, see .env.example"
instead of starting with an empty password. `.env.example` is committed and shows
which values exist. After a fresh clone: `cp .env.example .env`, then set a real
password.

## Data: the named volume `db-data`

Postgres stores its data in `/var/lib/postgresql/data` inside the `db` container.
This folder is mounted from the named volume `db-data`, which Docker manages
outside the container. Because of this:

- `docker compose down` removes the containers, but the volume stays. After
  `docker compose up -d`, the new `db` container mounts the same volume, and all
  entries are still there.
- `docker compose down -v` also deletes the volume, and with it all entries.

## Start order

`app` has `depends_on: [db]`, so Compose starts the database first. Postgres
needs a few seconds before it accepts connections, so the app can still connect
too early and exit. `restart: on-failure` starts the app again, and by then the
database is ready.

## Use of AI

Judecrux used Claude (Anthropic) to explain the concepts and to draft this file,
then checked every statement against our `compose.yaml`.
