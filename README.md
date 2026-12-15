# Team project

Reading List

## What this is
Reading List is an app for our teamm to keep shared list of books we plan on reading together.
You can add a book with an author, remove one or clear the whole lists and all books are displayed on the app

## How to run it

### With Docker Compose

```bash
cp .env.example .env
docker compose up -d
```

Then open http://localhost:8080.

### With Docker

With Docker running, start the published Reading List image:

```bash
docker run -d --name things -p 8080:8000 norman705/team-13:v1
```

Open http://localhost:8080 in your browser. You can add a book by entering its title and author.

When you are finished, stop and remove the container:

```bash
docker stop things
docker rm things
```

To build the image yourself, run this from the repository folder:

```bash
docker build -t things:dev .
```

### Without Docker
You need Python 3.10 or newer.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Then open http://127.0.0.1:8000 in your browser. Stop it with `Ctrl+C`.

The entries are kept in memory: after a restart the list is empty again.

## Team

<!-- One row per person: GitHub username and what you mainly take care of.
No real names: this repository is public. -->

| GitHub | Role |
|---|---|
|danielzeeba|reviewer|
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
- 2020-12-09   |  danielzeeba    | ChatGPT       | used for guidance on issue #28 and the Docker commands. Checked the four exclusions against the homework, built the image, and added a book at http://localhost:8080.
- `2026-12-12` | `danielzeeba`   | ChatGPT       | used for guidance on how to keep our app features after importing the updated storage.py file
- `2026-12-09` |  `danielzeeba`  | ChatGPT       | used for guidance on issue #28 and the Docker commands. Checked the four exclusions against the homework, built the image, and added a book at http://localhost:8080.
- `2026-12-15` | `SanketRohilla` | Google Gemini | Used for guidance on Dockerfile setup, `.env.example`, required `POSTGRES_PASSWORD` configuration, and PR workflow | Tested `docker compose config --quiet` and the running Compose stack locally and verified `.env` is ignored by Git.
