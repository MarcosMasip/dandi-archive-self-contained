# DANDI Archive – Self‑Contained Local Stack

![](https://about.dandiarchive.org/assets/dandi_logo.svg)

## What is DANDI?

[DANDI](https://dandiarchive.org/) is a platform for publishing, sharing, and processing neurophysiology data,
funded by the [BRAIN Initiative](https://braininitiative.nih.gov/). The archive accepts cellular neurophysiology data
including electrophysiology, optophysiology, behavioral time-series, and images from immunostaining experiments.
It is a living repository that enables collaboration across labs and serves as an entry point for research.

## Purpose of this self‑contained repo

This repository packages the entire DANDI Archive stack for local development and exploration in one place:

- Django REST API backend (in `dandiapi/`)
- Celery workers for background jobs
- PostgreSQL, RabbitMQ, and MinIO (S3‑compatible object storage)
- Vue 3 + Vite web frontend (in `web/`)

With Docker Compose and a few commands, you can run the whole system locally on macOS, Linux, or Windows (with WSL2),
seed a demo dataset, and immediately interact with the app at `http://localhost:8085` (frontend) and `http://localhost:8000` (backend).

If you want to dive deeper into development details, see [`DEVELOPMENT.md`](DEVELOPMENT.md) and the frontend guide in [`web/README.md`](web/README.md).

---

## Full‑stack quickstart (copy/paste friendly)

These steps bring up the entire stack locally, from a fresh clone to a working UI.

Prerequisites
- Docker Desktop (or Docker Engine + Compose)
- Node.js 20.x
- Yarn (via Corepack or standalone)

### 0) Set up Yarn (once)

```bash
# Recommended with Node 20+
corepack enable
corepack prepare yarn@stable --activate
yarn --version
```

Expected outcome:
- A Yarn version prints (e.g., 4.x or 1.x). Either is fine for this repo.

Alternative (Homebrew):
```bash
brew install yarn
yarn --version
```

### 1) Clone the repository

```bash
git clone https://github.com/dandi/dandi-archive
cd dandi-archive
```

Expected outcome:
- You see repo files like `docker-compose.yml`, `dandiapi/`, `web/`, `dev/`, etc.

### 2) Initialize the backend database and demo data (Docker)

Apply migrations:
```bash
docker compose run --rm django ./manage.py migrate
```
Expected outcome:
- Docker images are pulled/built on first run; migrations end with lines like “Applying … OK”.

Create a superuser (email defaults to your git email; you’ll be prompted for a password):
```bash
docker compose run --rm django ./manage.py createsuperuser --email "$(git config user.email)"
```
Expected outcome:
- Prompts for password; completes with “Superuser created successfully.”

Create a dummy dandiset to explore in the UI:
```bash
docker compose run --rm django ./manage.py create_dev_dandiset --owner "$(git config user.email)"
```
Expected outcome:
- A development dandiset is created with valid metadata and a sample asset.

### 3) Start the backend stack (Django API, Celery, Postgres, RabbitMQ, MinIO)

Run in the foreground (see logs):
```bash
docker compose up
```
Expected outcome:
- Services become healthy. You’ll see:
  - Django dev server at `http://localhost:8000/`
  - Celery worker connected to RabbitMQ
  - MinIO S3 at `http://localhost:9000` (console at `http://localhost:9001`)
  - RabbitMQ management UI at `http://localhost:15672`

Tip: To run detached, use `docker compose up -d` and later tail logs with `docker compose logs -f`.

### 4) Start the frontend (Vite dev server)

Open a new terminal:
```bash
cd web
yarn install
yarn dev
```
Expected outcome:
- Vite prints a local URL, typically `http://localhost:8085/`.
- The frontend is preconfigured via `web/.env.development` to use your local backend:
  - `VITE_APP_DANDI_API_ROOT=http://localhost:8000/api/`
  - `VITE_APP_OAUTH_API_ROOT=http://localhost:8000/oauth/`

### 5) Verify it’s working

- Frontend UI: open `http://localhost:8085/`
- Admin (Django): `http://localhost:8000/admin/` (log in with the superuser you created)
- API info: `http://localhost:8000/api/info/` returns JSON
- Swagger/OpenAPI: typically `http://localhost:8000/swagger`
- MinIO console: `http://localhost:9001` (user: `minioAccessKey`, pass: `minioSecretKey`)
- RabbitMQ UI: `http://localhost:15672` (user: `guest`, pass: `guest`)

Optional: create or fetch an API token
- In the admin‑authenticated Swagger UI, use GET/POST on `/auth/token`.
- Or via API: `POST /api/auth/token/` returns a token. Include it as `Authorization: Token <value>`.

---

## Service overview

- Backend API: Django (runserver_plus) at `http://localhost:8000/`
- Celery workers: background jobs for hashing, manifests, Zarr ingest, etc.
- Postgres: persistent DB (Docker volume)
- RabbitMQ: message broker (management UI on 15672)
- MinIO: S3‑compatible storage (console on 9001)
- Frontend: Vue 3 + Vite at `http://localhost:8085/`

Credentials (development only)
- MinIO: `minioAccessKey` / `minioSecretKey`
- RabbitMQ UI: `guest` / `guest`

---

## Lifecycle: stop, update, destroy

```bash
# Stop (foreground run)
Ctrl+C

# Stop when running detached
docker compose down

# Update images and reapply migrations
docker compose down
docker compose pull
docker compose build --pull
docker compose run --rm django ./manage.py migrate

# Destroy EVERYTHING (including volumes/data)
docker compose down -v
```

Expected outcomes:
- `down` stops services; `down -v` also removes volumes (DB and MinIO data are lost).
- `pull`/`build` refresh images; `migrate` updates schema.

---

## OS‑specific notes

macOS
- Recommended: Docker Desktop for Mac, Node 20 via `nvm` or Homebrew, and Corepack for Yarn.
- Ports used: 5432, 5672, 9000, 9001, 15672, 8000, 8085. Ensure they’re free.

Linux
- Use your distro’s Docker Engine + Compose plugin or Docker Desktop for Linux.
- If `yarn` maps to `cmdtest` on Debian/Ubuntu, install Yarn properly (Corepack or npm/yarnpkg).

Windows
- Use Docker Desktop with WSL2 backend.
- Run the commands in a bash‑compatible shell (e.g., WSL Ubuntu) for best results, especially for `$(...)` substitutions.

---

## Project structure

- Backend API (Django): [`dandiapi/`](dandiapi/)
- Frontend (Vue 3 + Vite): [`web/`](web/)
- Docker & dev helpers: [`docker-compose.yml`](docker-compose.yml), [`docker-compose.override.yml`](docker-compose.override.yml), [`dev/`](dev/)
- End‑to‑end tests: [`e2e/`](e2e/)

---

## More docs and help

- Backend development details: [`DEVELOPMENT.md`](DEVELOPMENT.md)
- Frontend development details: [`web/README.md`](web/README.md)
- DANDI user documentation: https://docs.dandiarchive.org
- Ask questions: https://github.com/dandi/helpdesk/discussions
- File issues/requests: https://github.com/dandi/helpdesk/issues/new/choose
- Contact: help@dandiarchive.org
