---
name: install
description: |
  Guided installation of SWIRL - Docker Compose (recommended), Kubernetes
  with the Helm chart, or a local development install - with post-install
  verification. /swirl:install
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
git clone -b v5_1_0_0 https://github.com/swirlai/docker-compose.git swirl-compose
cd swirl-compose
cp env.example .env
```
`-b v5_1_0_0` pins the bundle to the 5.1.0.0 release; use the tag of the
release the user is licensed for. This path needs Docker Compose 2.20.2
or later (`docker compose version`).

In `.env`, set the four REQUIRED values: `SWIRL_LICENSE='<license-json>'`
(keep the single quotes),
`ADMIN_PASSWORD`, `SQL_USER`, and `SQL_PASSWORD` - never commit that file,
never echo the license. From SWIRL 5.1 a new installation started this way
also needs its own `SECRET_KEY` in `.env` first
(`echo "SECRET_KEY=\"$(openssl rand -hex 32)\"" >> .env`); without one
the `swirl-init` container stops and says so.

The SWIRL images are in private Docker Hub repositories, so sign Docker
in before the pull, as the same user that will run it:
`docker login -u <docker-hub-user>`, pasting at the prompt the access
token the user was given for SWIRL. Never ask for the token or put it on
a command line. The bundle's `scripts/docker-login.sh` does the same (on
Ubuntu and Debian it first removes the `golang-docker-credential-helpers`
package); run it with `sudo` only if `docker compose` is also run with
`sudo`. Without the sign-in the pull fails with `pull access denied`.

Then `docker compose pull && docker compose up -d`,
and watch first-run setup with `docker compose logs -f swirl-init`.
Login is `admin` with the `ADMIN_PASSWORD` value from `.env` - unlike
Community, Enterprise has no default password.

Before the Enterprise pull, set expectations and check three things in
`.env`:

- **Size and memory.** The first pull is large (the Ollama image alone is
  about 9 GB) and can take an hour or more on an ordinary connection. For
  the full stack give Docker 16 GB of memory or more: the SWIRL container
  uses about 8 GB by itself and the bundled local model about 5 GB more.
  With less, searches work but AI answers fail when the model cannot
  load. On a laptop, uncomment the lower worker counts in the
  "MACOS SPECIFIC" block of `.env`
  (`SWIRL_SEARCH_CONCURRENCY=5` and the three lines with it).
- **Search-only mode (5.1+).** No local language model, no Ollama
  container, no SWIRL Assistant; federated search, ranking,
  de-duplication and version clustering all work. `SWIRL_SEARCH_ONLY` in
  `.env`: `auto` (what a new bundle ships with) turns it on when the
  license carries neither the Assistant nor the Semantic Cache; `True` /
  `False` force it. When running `docker compose up` by hand in this
  mode, set `COMPOSE_PROFILES="search-only,db,setup"`, and when
  switching an installation that is already running, stop it first with
  `docker compose --profile all down` (no `-v`): a plain
  `docker compose up -d` leaves the `swirl_ollama` container running.
  To go back to the full stack: set it to `False`, put `svc` back in
  place of `search-only`, stop and start the same way, then
  `docker compose exec swirl python manage.py search_only_sync --restore`
  - without it the local-model rows stay inactive.
- **Port, when there is no reverse proxy.** SWIRL builds its own address
  (links such as "Forgot Password?", OAuth callbacks) from `PROTOCOL`,
  `SWIRL_FQDN` and `SWIRL_PORT`. On a quick-start install reached at
  `http://localhost:8000`, set `SWIRL_PORT="8000"` in `.env`, or those
  addresses come out without the port. Leave it commented out when
  `USE_NGINX=true` or another proxy is in front on a standard port.

Either way, wait for the stack. Community: `docker-compose up` runs in the
foreground (services `redis` and `app`); wait until its output settles.
Enterprise: `docker compose logs -f swirl-init` shows the migrations;
then `docker compose ps` until `swirl_app` is `healthy`; then
`docker compose logs -f swirl-job` until it prints `Setup complete` - 
that job creates the admin user and loads the sources and AI providers,
so sign-in fails before it has finished. The web server's own output goes
to `logs/django.log` in the bundle folder, not to `docker compose logs`.
UI at `http://localhost:8000/galaxy/`.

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
search-only installation sets `SWIRL_SEARCH_ONLY: "True"` under
`swirl.configMap.envConfig` and `ollama.enabled: false`; switching Ollama
off does not turn the mode on by itself. A tool that
renders the chart without access to the cluster (`helm template`, some
GitOps controllers) must be given `SECRET_KEY` and the object storage key
pair in `swirl.secret.envSecrets`, or it generates new ones at every
render. Two smaller points: with `celeryWorker.enabled: false` (all
workers in the SWIRL pod) the Semantic Cache needs chart 0.7.0, the first
that starts the corpus worker there; and a one-node trial with Ollama off
and small resource requests used about 14 GB of memory, so plan for more
than 16 GB. The chart repository is
`helm repo add swirlai https://swirlai.github.io/helm-charts`. Follow the
Kubernetes Deployment guide at
https://docs.swirlaiconnect.com/kubernetes-guide and the chart's README;
do not improvise chart values from memory.

## Path B - local (non-Docker) install

**Community**: follow the Quick Start at https://docs.swirlaiconnect.com - 
the Docker path above is the supported fast route; don't improvise local
commands from memory.

**Enterprise** source install - for those with access to the Enterprise
source repository; customers install with Docker Compose or Kubernetes.
Needs Python 3.11+ (5.1 is built and tested on 3.14), PostgreSQL, Redis,
`jq`, and Docker running (`install-ui.sh` takes the UI from an image):

```bash
git clone -b main <swirl-repo-url> swirl
cd swirl
python3 -m venv .venv && source .venv/bin/activate
./install.sh                      # also creates .env from .env.dist
# add SWIRL_LICENSE=<license-json> and the database settings to .env now
python swirl.py config_db        # schema, migrations, initial admin user
python swirl.py load_data        # branding, SearchProviders, AI Providers
python manage.py collectstatic
./install-ui.sh                   # the Galaxy UI; without it /galaxy/ has nothing to serve
python swirl.py start
```

`config_db` creates `admin` with the public default password unless it is
given `-username`, `-password` and `-email`; have the user change it at
once. Without `SWIRL_LICENSE` in `.env` Enterprise does not operate.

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
| Port 8000 in use | Another stack running; stop it, or change the port: `SWIRL_PORT` in `.env` (Enterprise), the `ports:` line of the compose file (Community). |
| Enterprise: `swirl_app` never starts and `swirl_app_init` has exited | `docker compose logs swirl-init` says why. New install without `SECRET_KEY`: add one (see above) and `docker compose up -d` again. Database not reachable: check the `SQL_*` values. |
| Enterprise: after a later `docker compose up -d` (for example after an `.env` change), `swirl_app_job` shows `Exited (1)` and its log says "That username is already taken" | Harmless. Started by hand, Compose runs the one-time set-up job again; it stops at its first step because the admin account exists, and changes nothing. To stop it running, take `setup` out of `COMPOSE_PROFILES` in `.env` once the first set-up has finished. (The bundle's service scripts do this by themselves.) |
| A truly clean start is needed (Enterprise) | `docker compose --profile all down -v`. On an installation started by the bundle's service scripts, also delete the set-up flag in `.swirl-flags/` so that the set-up job runs again (a stack started by hand runs the job whenever `setup` is in `COMPOSE_PROFILES`). Destroys data - confirm first. |
| Community: `docker-compose up` fails with `127.0.0.1:6379 ... address already in use` | The quick-start file publishes its Redis on the host's port 6379 and something there already uses it, usually a local Redis. Stop that one, or delete the two `ports:` lines under `redis` in the downloaded `docker-compose.yaml`; SWIRL reaches its Redis inside the Compose network and does not need the port published. |
| UI loads, all searches fail | Migrations unapplied or license invalid (Enterprise → HTTP 402). Local: `python manage.py migrate`. Docker Compose: `docker compose logs swirl-init` shows why the migrations did not finish. Check the license. |
| Search works, AI answers fail | No active AI provider yet, or the local model could not load for lack of memory (Ollama log: `llama-server process has terminated: signal: killed`). See `/swirl:rag`. |
| "Forgot Password?" on the sign-in page goes nowhere | Quick-start install without `SWIRL_PORT` set; see the port note above. |
| Enterprise pull fails with `pull access denied` | Docker is not signed in to the private repositories; see the sign-in step above. |
| Enterprise: sign-in refused although the password is right | The account is locked after 4 failed attempts in a row. Clear it with `docker exec swirl_app python manage.py axes_reset` (Compose) or `python manage.py axes_reset` (local), then sign in again. |
| Blank provider list | Seed step skipped; run `python swirl.py load_data` (local) or read `docker compose logs swirl-job` (Enterprise Docker Compose). |

Never run destructive resets (`down -v`, DB drops) without telling the user
data will be lost and getting an explicit yes.
