# Operating the Reading List stack

## First-time setup

The stack uses a local `.env` file for the PostgreSQL password. `.env` is listed in both `.gitignore` and `.dockerignore`, so it is never committed to Git or copied into the image.

Before starting the stack for the first time, copy the example file and set your own password:

```bash
cp .env.example .env
```

Open `.env` and replace `change-me` with your own value for `POSTGRES_PASSWORD`. Use only letters, digits, and `-`, because the password is placed inside the PostgreSQL connection URL.

You can check that Compose reads your configuration without errors before starting anything:

```bash
docker compose config --quiet
```

## Starting and stopping the stack

Start both the web app (`app`) and PostgreSQL (`db`) in the background:

```bash
docker compose up -d
```

Open http://localhost:8080 in your browser to use the Reading List app.

If you pulled new changes to the Python code or `requirements.txt`, rebuild the app image when starting:

```bash
docker compose up -d --build
```

Stop and remove the running containers when you are finished:

```bash
docker compose down
```

## Checking status and logs

Check whether both containers are running and which ports are published:

```bash
docker compose ps
```

View logs from both services (press `Ctrl+C` to stop following):

```bash
docker compose logs -f
```

To inspect only one service, pass its name:

```bash
docker compose logs app
docker compose logs db
```

## Persistent data and resetting the database

Books are stored in PostgreSQL inside a Docker named volume (`db-data`) mounted at `/var/lib/postgresql/data`.

Running `docker compose down` stops and removes the containers, but keeps the `db-data` volume. The next time you run `docker compose up -d`, all saved books are still there.

If you want a completely fresh, empty database, remove the volume as well:

```bash
docker compose down -v
```

Only run `down -v` when you intend to delete all stored books—the data in `db-data` cannot be recovered afterward.

## Common problems

- **Missing password error (`POSTGRES_PASSWORD is missing a value`):** Make sure `.env` exists in the repository root (`cp .env.example .env`) and defines `POSTGRES_PASSWORD`.
- **Port 8080 already in use:** Stop any old container using port 8080 (`docker ps` to find it, then `docker stop <name>`) and run `docker compose up -d` again.
- **App fails right after first boot:** On a brand-new volume, PostgreSQL may take a few seconds to finish initializing. Check `docker compose ps` and `docker compose logs app`; if `app` exited during startup, start it again with `docker compose up -d`.
