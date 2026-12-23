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

The Enterprise images are in private Docker Hub repositories: before the
pull, the user signs Docker in with the Docker Hub user name and access
token they were given for SWIRL (`docker login`, or the bundle's
`sudo ./scripts/docker-login.sh`, which asks for both and does not show
the token). Never ask for the token or put it on a command line. Without
the sign-in the pull fails with `pull access denied`.

Before the Enterprise pull, set expectations and check three things in
`.env`:

- **Size and memory.** The first pull is large (the Ollama image alone is
  about 9 GB) and can take an hour or more on an ordinary connection. For
  the full stack give Docker 16 GB of memory or more: the SWIRL container
  uses about 8 GB by itself and the bundled local model about 5 GB more.
  With less, searches work but AI answers fail when the model cannot
  load. On a laptop, uncomment the lower worker counts in the
  "MACOS SPECIFIC" block of `env.example`
  (`SWIRL_SEARCH_CONCURRENCY=5` and the three lines with it).
- **Search-only mode (5.1+).** No local language model, no Ollama
  container, no SWIRL Assistant; federated search, ranking,
  de-duplication and version clustering all work. `SWIRL_SEARCH_ONLY` in
  `.env`: `auto` (what a new bundle ships with) turns it on when the
  license carries neither the Assistant nor the Semantic Cache; `True` /
  `False` force it. When running `docker compose up` by hand in this
  mode, set `COMPOSE_PROFILES="search-only,db,setup"` (Docker Compose
  2.20.2 or later). To go back to the full stack: set it to `False`,
  restart, then
  `docker compose exec swirl python manage.py search_only_sync --restore`.
- **Port, when there is no reverse proxy.** SWIRL builds its own address
  (links such as "Forgot Password?", OAuth callbacks) from `PROTOCOL`,
  `SWIRL_FQDN` and `SWIRL_PORT`. On a quick-start install reached at
  `http://localhost:8000`, set `SWIRL_PORT="8000"` in `.env`, or those
  addresses come out without the port. Leave it commented out when
  `USE_NGINX=true` or another proxy is in front on a standard port.

Either way, wait for the stack: the `swirl` container logs show the init
sequence (migrations, seed data) before Django starts - 
`docker compose logs -f swirl` until the server accepts connections. UI at
`http://localhost:8000/galaxy/`.

## Kubernetes (Enterprise)

Use Helm chart 0.7.0 for SWIRL 5.1: its SWIRL, Redis and Tika image tags
default to `v5_1_0_0` (earlier charts default to `latest`), and it gives
`ADMIN_USER_EMAIL` a default, which the set-up job needs. To run another
release, set `swirl.image.tag`, `redisCache.image.tag`,
`redisBroker.image.tag` and `tika.image.tag`. Chart 0.6.0 is the minimum:
it is the first chart that deploys everything SWIRL 5 uses (Qdrant,
object storage and Ollama, each on by default, plus the extra Celery
workers). With an earlier chart a 5.1 image does not complete a search.
Check cluster capacity first - 
with default values the new pods request 2.75 CPU and 9.5Gi of memory
between them, with two new persistent volumes (10Gi and 20Gi). A
search-only installation can set `ollama.enabled: false`. A tool that
renders the chart without access to the cluster (`helm template`, some
GitOps controllers) must be given `SECRET_KEY` and the object storage key
pair in `swirl.secret.envSecrets`, or it generates new ones at every
render. Two smaller points: with `celeryWorker.enabled: false` (all
workers in the SWIRL pod) the Semantic Cache needs chart 0.7.0, the first
that starts the corpus worker there; and a one-node trial with Ollama off
and small resource requests used about 14 GB of memory, so plan for more
than 16 GB. Follow the Kubernetes Deployment guide at
https://docs.swirlaiconnect.com and the chart's README; do not improvise
chart values from memory.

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
4. AI answers are a separate step: a new Enterprise installation has no
   active AI provider for answers, so "Generate AI Response" and the
   Assistant do nothing useful until one is set up - go to `/swirl:rag`.

## Common install failures

| Symptom | Cause / fix |
|---|---|
| Port 8000 in use | Another stack running; stop it or change the published port. |
| Init container loops | Database not ready or stale volume; `docker compose down -v` for a truly clean start (destroys data - confirm first). |
| UI loads, all searches fail | Migrations unapplied or license invalid (Enterprise → HTTP 402). Run `python manage.py migrate`; check the license. |
| Search works, AI answers fail | No active AI provider yet, or the local model could not load for lack of memory (Ollama log: `llama-server process has terminated: signal: killed`). See `/swirl:rag`. |
| "Forgot Password?" on the sign-in page goes nowhere | Quick-start install without `SWIRL_PORT` set; see the port note above. |
| Enterprise pull fails with `pull access denied` | Docker is not signed in to the private repositories; see the sign-in step above. |
| Sign-in refused although the password is right | The account is locked after 4 failed attempts in a row. Clear it with `docker exec swirl_app python manage.py axes_reset` (Compose) or `python manage.py axes_reset` (local), then sign in again. |
| Blank provider list | Seed step skipped; run `python swirl.py load_data` (local) or check init logs (Docker). |

Never run destructive resets (`down -v`, DB drops) without telling the user
data will be lost and getting an explicit yes.
