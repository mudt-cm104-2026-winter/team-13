# Team project

Reading List

## What this is

Reading List is a web application that allows our team to keep a
shared list of books we plan to read together.

Users can:
- Add a book with its title and author.
- View books in alphabetical order.
- Remove individual books.
- Clear the entire reading list.

The application is built with Python and FastAPI and uses PostgreSQL
to store books. Docker Compose runs the application and database
together.

## How to run it


### With Docker Compose (recommended)

Make sure Docker Desktop is installed and running.

From the repository's root directory, create a local environment file:

```bash
cp .env.example .env
```

Open `.env` and replace `change-me` with your own database password.
Use only letters, numbers and hyphens because the password is included
in the database connection URL.

Do not commit `.env` to GitHub.

Start the application and database:

```bash
docker compose up -d
```

Open http://localhost:8080 in your browser.

Docker Compose starts two services:

- `app`: the FastAPI application.
- `db`: the PostgreSQL database.

The Stage 2 Docker Hub image name is `norman705/team-13:stage-2`.

To check whether both services are running:

```bash
docker compose ps
```

To view the logs:

```bash
docker compose logs
```

To stop the application and database:

```bash
docker compose down
```

Books are stored in PostgreSQL using a named Docker volume called
`db-data`. This allows books to survive when the containers are
removed and recreated using `docker compose down` and
`docker compose up -d`.

Running `docker compose down -v` also removes the volume and
permanently deletes the stored books.

### Using the Stage 2 Docker Hub image

Once the Stage 2 image has been published, you can download and run
it using Docker Compose.

Make sure your `.env` file has been configured first.

```bash
docker compose down
docker compose pull app
docker compose up -d --no-build
```

Open http://localhost:8080 in your browser.

### Without Docker

You need Python 3.10 or newer and a running PostgreSQL database.

Create a PostgreSQL user and database called `things` and give the
user permission to create tables in that database.

Create and activate a Python virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell, use:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Set the database connection URL, replacing `YOUR_PASSWORD` with
your PostgreSQL password.

On Linux, macOS or Git Bash:

```bash
export DATABASE_URL="postgresql://things:YOUR_PASSWORD@localhost:5432/things"
```

On Windows PowerShell:

```powershell
$env:DATABASE_URL="postgresql://things:YOUR_PASSWORD@localhost:5432/things"
```

Start the application:

```bash
uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000 in your browser.

Press `Ctrl+C` to stop the application.

## Team

<!-- One row per person: GitHub username and what you mainly take care of.
No real names: this repository is public. -->

| GitHub | Role |
|---|---|
|danielzeeba|Docker image preparation, PostgreSQL integration, persistent storage and code review|
|SanketRohilla|proetct-main/rules|
|Judecrux|documentation and developer|

## How we work

We organize all work as issues grouped under three epics (`Project Setup`, `Core App Features`, and `Documentation`) on our GitHub project board (`team-13 board`) with `Todo`, `In Progress`, and `Done` columns. Every change is developed on a dedicated branch and submitted as a pull request that explains what changed, why, and how to check it, and closes its linked issue (`Closes #n`). Before merging into the protected `main` branch, a teammate reviews the pull request with inline line comments and approves it.

## Sources

- `2026-11-04`: Course repository template (`mudt-cm104-2026-winter/team-13`), used as the base Flask web application and project structure.
- `2026-11-10`: Official Python and Flask documentation (`flask.palletsprojects.com`), used to verify template rendering and alphabetical list sorting.

## Use of AI

- `2026-11-12` | `SanketRohilla` | Google Gemini | Used for Git command syntax help and drafting issue/PR descriptions | Checked all commands locally in the terminal and verified diffs and GitHub links before committing.
- `2026-11-16` | `SanketRohilla` | Google Gemini | Used to check Assessment 1 checklist items and GitHub board setup | Verified every issue, epic, and board column manually on github.com.
- `2026-12-02` | `SanketRohilla` | Google Gemini | Used to draft the remaining `README.md` sections for Assessment 1 feedback (#24) | Reviewed the `git diff` locally and verified all headings and entries against the assignment checklist.
- `2026-12-09` | `danielzeeba` | ChatGPT | Used for guidance on issue #28, Docker commands and creating `.dockerignore` | Checked the four exclusions against the homework, built the image and added a book at http://localhost:8080.

- `2026-12-12` | `danielzeeba` | ChatGPT | Used for guidance on integrating the provided PostgreSQL storage.py while preserving the existing Reading List features | Checked the changes against the original application code and verified that the functions for adding, sorting, deleting and clearing books were preserved.

- `2026-12-16` | `danielzeeba` | ChatGPT | Used to review the repository against the Assessment 2 requirements and identify outstanding tasks | Compared the feedback with the lecturer's assessment checklist, GitHub issues and merged pull requests.

- `2026-12-16` | `danielzeeba` | ChatGPT | Used to help update the README instructions for Docker Compose, PostgreSQL and persistent storage | Reviewed the suggested instructions against compose.yaml, app/storage.py and the Assessment 2 requirements.
- `2026-12-15` | `SanketRohilla` | Google Gemini | Used for guidance on Dockerfile setup, `.env.example`, required `POSTGRES_PASSWORD` configuration, and PR workflow | Tested `docker compose config --quiet` and the running Compose stack locally and verified `.env` is ignored by Git.
