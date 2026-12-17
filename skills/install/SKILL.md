---
name: install
description: |
  Guided installation of SWIRL - Docker Compose (recommended) or local
  development install - with post-install verification. /swirl:install
user_invocable: true
---

# Install SWIRL

Walk the user through getting SWIRL running, then verify it actually works
with a live search.

Hosted alternative: if the user would rather not run Docker at all, the
one-click Railway template deploys the full Enterprise stack into their
own Railway workspace - see `/swirl:railway`.

Ask which edition they have before anything else:

- **SWIRL Community** - open source, https://github.com/swirlai/swirl-search
- **SWIRL Enterprise** - licensed; the Docker Compose bundle is public at
  https://github.com/swirlai/docker-compose, the license file comes from SWIRL.

## Path A - Docker Compose (recommended)

Confirm Docker Desktop (or engine) is installed and running: `docker info`
must succeed.

**Community** (documented quick start):
```bash
curl https://raw.githubusercontent.com/swirlai/swirl-search/main/docker-compose.yaml -o docker-compose.yaml
docker-compose pull && docker-compose up
```
Default login is `admin` / `password`, and that password is public. From
SWIRL 5.1, replace it at start instead: have the user set
`SWIRL_ADMIN_PASSWORD` in their shell (a value of their own - never echo
it) before `docker-compose up`. On an older version, or if it was not set,
have the user change the password immediately after first sign-in.

**Enterprise** (documented quick start):
```bash
git clone https://github.com/swirlai/docker-compose.git swirl-compose
cd swirl-compose
cp env.example .env
```
In `.env`, set the four REQUIRED values: `SWIRL_LICENSE=<license-json>`,
`ADMIN_PASSWORD`, `SQL_USER`, and `SQL_PASSWORD` - never commit that file,
never echo the license. From SWIRL 5.1 a new installation started this way
also needs its own `SECRET_KEY` in `.env` first
(`echo "SECRET_KEY=\"$(openssl rand -hex 32)\"" >> .env`); without one
the `swirl-init` container stops and says so. Then
`docker compose pull && docker compose up -d`,
and watch first-run setup with `docker compose logs -f swirl-init`.
Login is `admin` with the `ADMIN_PASSWORD` value from `.env` - unlike
Community, Enterprise has no default password.

Either way, wait for the stack: the `swirl` container logs show the init
sequence (migrations, seed data) before Django starts - 
`docker compose logs -f swirl` until the server accepts connections. UI at
`http://localhost:8000/galaxy/`.

## Path B - local (non-Docker) install

**Community**: follow the Quick Start at https://docs.swirlaiconnect.com - 
the Docker path above is the supported fast route; don't improvise local
commands from memory.

**Enterprise** (requires Python 3.11+; PostgreSQL for production-like use):

```bash
git clone -b main <swirl-repo-url> swirl
cd swirl
./install.sh
python swirl.py config_db        # schema, migrations, initial admin user
python swirl.py load_data        # branding, SearchProviders, AI Providers
python manage.py collectstatic
./install-ui.sh                   # the Galaxy UI; without it /galaxy/ has nothing to serve
python swirl.py start
```

`swirl.py start` launches the full stack (Django/Daphne + Celery workers).
To restart, always restart the whole stack - `python swirl.py restart` - 
never individual workers; Celery and Daphne must restart together.

## Verify (always do this)

1. `curl -s http://localhost:8000/swirl/sapi/branding/` → JSON = server up.
2. Log into `/galaxy/`, run a search against a pre-loaded web provider
   (e.g. an arXiv or web search provider) and confirm ranked results render.
3. Check `logs/django.log` and the celery worker logs for stack traces even
   if the UI looks fine - connector errors are logged, not always surfaced.

## Common install failures

| Symptom | Cause / fix |
|---|---|
| Port 8000 in use | Another stack running; stop it or change the published port. |
| Init container loops | Database not ready or stale volume; `docker compose down -v` for a truly clean start (destroys data - confirm first). |
| UI loads, all searches fail | Migrations unapplied or license invalid (Enterprise → HTTP 402). Run `python manage.py migrate`; check the license. |
| Blank provider list | Seed step skipped; run `python swirl.py load_data` (local) or check init logs (Docker). |

Never run destructive resets (`down -v`, DB drops) without telling the user
data will be lost and getting an explicit yes.
