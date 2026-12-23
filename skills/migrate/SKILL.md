---
name: migrate
description: |
  Migrate or upgrade a SWIRL deployment: Community to Enterprise, version
  upgrades (4.x to 5.0, 5.0 to 5.1), moving the database to external
  PostgreSQL, and air-gapped hosts - with backup doctrine, preflight
  gates, and verification. Guides the user, or executes with granted
  access. /swirl:migrate [from -> to]
user_invocable: true
---

# Migrate SWIRL

Establish the shape first:

1. **Community → Enterprise** - new stack, carry the configuration over.
2. **Version upgrade** - same edition, newer release (4.x → 5.0 and 5.0 → 5.1 detailed below).
3. **Database move** - local Postgres container → external/managed PostgreSQL.

A structural advantage to lean on: SWIRL is federated - there is no search
index to rebuild and no document corpus to move. The sources keep their
data; a migration is configuration plus the Django database.

## Two modes, one contract

You may be **guiding** a user through these steps, or **executing** them
yourself with access the user granted. Either way, these rules are hard:

1. **Never print or echo** license values, passwords, tokens, or `.env`
   contents. Placeholders (`<license-json>`, `<database-password>`) in all
   output; `chmod 600` on every credential-bearing file you write.
2. **Backups are gate zero.** Refuse to proceed past assessment until the
   backups in the doctrine below exist and the dump passed its integrity
   check. Say so explicitly rather than silently skipping.
3. **Explicit informed consent** before: stopping the service (name the
   consequence: "this stops SWIRL for all users until the upgrade
   completes"), any schema migration, any file replacement, any rollback,
   and anything destructive (`down -v`, volume removal, image prune).
4. **One failed step = stop and report.** Show the exact error, the current
   state, and the safe options (fix the specific cause, or roll back).
   Never loop retries of state-changing steps; never run an upgrade twice
   without a fresh state assessment. Rollback is defined before execution
   and executed at most once, deliberately - alternating upgrade/rollback
   attempts corrupts your rollback baseline.
5. **Verify, don't assume**: after every phase, run the verification
   checks and show the evidence (counts, version string, log-gate result)
   before continuing.
6. **Record a timeline**: timestamps for backup completion, service stop,
   and migration start - these are the restore targets.
7. **Scope discipline**: upgrade what you were asked to upgrade. Enabling
   OIDC, cache features, MCP, or TLS changes are separate proposals,
   offered after a green verification, never bundled silently.
8. **Environment honesty**: if the target is not the shape described here
   (no systemd, Kubernetes, marketplace VM images, hand-modified scripts
   beyond recognition), say so and stop rather than adapting on the fly.

## The deployment model (Enterprise Docker Compose)

- The deployment is a directory (canonically `/app`) from the public
  bundle `github.com/swirlai/docker-compose`, usually run by a systemd
  unit `swirl`. `systemctl stop swirl` stops every container including
  the database. When scripting compose directly, pass explicit profiles:
  `COMPOSE_PROFILES=all docker compose stop` - bare `docker compose stop`
  can miss services.
- **`.env` is sourced as shell.** Values with spaces or JSON - notably
  `SWIRL_LICENSE` - must stay single-quoted or the service dies at
  startup with a cryptic `command not found`. After any `.env` edit,
  verify with `bash -c 'source /app/.env'`.
- Compose profiles are computed at start from `.env` flags
  (`USE_LOCAL_POSTGRES` → db, `USE_NGINX` → nginx, `MCP_ENABLED` → mcp);
  the `COMPOSE_PROFILES` line in `.env` only matters for bare
  `docker compose up`.
- One-time seeding runs only while
  `/app/.swirl-application-setup-job-complete.flag` is absent. **An
  upgraded deployment keeps the flag, so new-version seed objects never
  load by themselves** - seeding after upgrade is always an explicit step.
- Run app commands via `docker exec swirl_app ...` - both `swirl.py`
  (orchestration, `load_data`, `reload_ai_prompts`) and `manage.py`
  (Django) live in the app container.
- Enterprise compose creates `admin` from `ADMIN_PASSWORD` with **no
  default** (empty = broken setup job). Never assume or document a
  default password for Enterprise; admin/password is Community-only.

## The invariant phase sequence

Every migration runs these phases in order. Never reorder, never skip:
**Assess → Backup (and verify the backup) → Preflight gates → Execute
(one change domain at a time) → Seed → Verify → (Rollback only if defined
beforehand and needed).**

If both a database move and an app upgrade are planned, do the database
move first, as its own maintenance action - then the app upgrade touches
only images and config.

### Assess

Current version (UI `?` menu or `SWIRL_VERSION` in `.env`), deployment
dir, DB location (local container vs external), TLS shape, network egress
constraints, and custom modifications - diff the deployed scripts and
templates against the pristine bundle of their version; field installs
get hand-edited.

### Backup doctrine

Three backups before any change, in this order:

1. **VM snapshot / restore point** (cloud console) - the primary rollback.
2. **Database safety dump**, taken while running (pg_dump is
   transactionally consistent):
   ```bash
   docker exec swirl_postgres pg_dump -U <sql-user> -d swirl -Fc -f /tmp/pre.dump
   docker cp swirl_postgres:/tmp/pre.dump /app/backups/swirl-preflight-<date>.dump
   docker exec swirl_postgres pg_restore --list /tmp/pre.dump | head   # integrity gate
   ```
   This safety copy is never consumed by the migration (take a separate
   dump at stop time); retain it a week past the migration.
3. **Config backup**: `cp /app/.env /app/.env.pre-upgrade.bak && chmod 600
   /app/.env.pre-upgrade.bak`, plus `docker compose ps` and
   `docker images` state capture.

**A backup you have not restored is a hope, not a backup.** Validate the
restore path on a replica before the maintenance window: dump → fresh
`postgres:16` container → `pg_restore --no-owner --no-privileges` →
row-count comparison (`auth_user`, `swirl_searchprovider`).

App-dir file backup at stop time, before file replacement:
```bash
tar czf /app/backups/app-pre-<ver>-<date>.tar.gz --exclude=/app/backups --exclude=/app/logs /app
```

### Preflight gates

- **Registry reachability** (if pulling):
  `curl -sI --max-time 10 https://registry-1.docker.io/v2/` must return
  **401** - that is the healthy response. A timeout means the firewall is
  closed: stop. Allowlist endpoints: `registry-1.docker.io`,
  `auth.docker.io`, `production.cloudflare.docker.com`, all :443.
- **Disk**: at least 50 GB free for a 5.x image set.
- **License**: the target-version license value in hand (see below).
- **Air-gapped**: choose the image path up front (see air-gap notes).
- Plant a **marker object** (a distinctively named inactive
  SearchProvider) - a cheap tracer that proves data survived
  dump/restore/migrations.

## 4.4.x → 5.0.0.0 specifics

- **Release artifact**:
  `https://github.com/swirlai/docker-compose/archive/refs/tags/v5_0_0_0.tar.gz`.
  GitHub strips the leading `v`: it extracts to `docker-compose-5_0_0_0/`.
  Get this right or every `cd` in your instructions fails.
- **New services** in 5.0: qdrant, seaweedfs, ollama, and a built-in MCP
  server (same app image; off by default). Some 4.x-era service
  containers are retired and linger as stopped orphans after upgrade -
  remove them only after verification passes.
- **Rebuild `.env` from the new `env.example`** - do not patch the old
  file; 5.0 adds many new keys with correct defaults. When carrying any
  value between env files, normalize its quoting: strip existing quotes
  and re-wrap values containing spaces or JSON in single quotes. A value
  that worked under a dotenv-style loader can kill shell sourcing. Run
  `bash -c 'source .env'` after every carry, not only after license
  edits. Carry over: license
  (the NEW value, single-quoted), `ADMIN_PASSWORD`/`ADMIN_USER_EMAIL`,
  all `SQL_*`, `SWIRL_FQDN`/`ALLOWED_HOSTS`/`CSRF_TRUSTED_ORIGINS`/
  `PROTOCOL`, `USE_*` flags, Microsoft auth values, and any custom
  timeout/concurrency overrides. Recommend a fresh `SECRET_KEY`.
  `chmod 600 .env`.
- **File replacement** (preserve `.env`, certs, `uploads/`, `logs/`):
  copy from the new bundle `docker-compose.yml`, `env.example`,
  `Makefile`, `scripts/*`, the nginx entrypoint/reloader/templates, the
  certbot entrypoint, and `doc/`.
- **TLS with a customer-owned cert**: the 5.0 layout is
  `nginx/certificates/ssl/<SWIRL_FQDN>/ssl_certificate.crt` +
  `ssl_certificate_key.key` with `USE_NGINX=true, USE_TLS=true,
  USE_CERT=true`. Older field installs often have hand-modified nginx
  templates and a different cert directory: move the cert files into the
  new layout and use the stock templates; do not carry patched ones.
- **Licensing**: an existing 4.x license **works unchanged on 5.0**
  through its expiration - the signature covers only the fields present,
  so older payloads validate as-is. **No license re-issue is required to
  upgrade.** The separately licensed Semantic Cache is enabled only when
  the license carries the cache entitlement; a customer cannot self-enable
  it (editing the payload invalidates the signature). Without it, behavior
  is clean and inert: the banner shows the cache as unlicensed, the cache
  provider returns no results without errors, cache-dependent features do
  not appear in the UI, and search runs normally. A new license is needed
  only to add the cache entitlement (a commercial decision) or at renewal
  - set that expectation instead of telling every customer to request one.
- **Migrations are NOT purely additive** in the 4.4 → 5.0 chain - some
  steps drop schema. Two consequences: the old version must never run
  against a migrated database, and app rollback requires a database
  restore too (skippable only if the init logs prove migrations never
  ran). Migrations apply automatically at first start via the init
  container.
- **Seed explicitly after the first healthy start** (the setup flag
  suppresses the seed job), then restart the stack so workers pick up
  prompts:
  ```bash
  docker exec swirl_app python swirl.py load_data          # add-only, skips existing
  docker exec swirl_app python swirl.py reload_ai_prompts
  docker exec swirl_app python swirl.py load_branding
  docker exec swirl_app python manage.py reconcile_ollama_url
  ```
  Then restart with a full profile stop and a fresh service start
  (`COMPOSE_PROFILES=all docker compose stop`, then the service script or
  systemd unit) - do not guess compose service names for a targeted
  restart.

## 5.0.x → 5.1.0.0 specifics

Most deployments need no change, and the phase sequence above applies
unchanged. The full list is under "Upgrading to 5.1" in the Enterprise
release notes at https://docs.swirlaiconnect.com - read it before the
preflight gate. What most often matters:

- **Release artifact**: the compose bundle tag follows the 5.0 pattern
  (`v5_1_0_0`, extracting to `docker-compose-5_1_0_0/`). Confirm the tag
  exists on https://github.com/swirlai/docker-compose/tags before writing
  it into instructions.
- **Migrations**: 5.1 adds Django migrations, applied by the init
  container at first start. The rule from 5.0 holds: the old version must
  never run against a migrated database, and an app rollback needs the
  database backup restored too.
- **`.env`**: 5.1 adds keys with working defaults; rebuild from the new
  `env.example` as for 5.0 and carry values over with the same quoting
  check. At first start the bundle removes group and other access from
  `.env`. An existing installation keeps its `SECRET_KEY`; SWIRL logs a
  warning while it is the shipped one, and setting a new one signs every
  user out once.
- **Network exposure (compose)**: port 8000 behind Nginx and the MCP port
  are published on 127.0.0.1 by default. To keep either reachable from
  other hosts, set `SWIRL_PUBLISH_ADDRESS` or `SWIRL_MCP_PUBLISH_ADDRESS`
  to `0.0.0.0`. The `swirl_nginx_reloader` container is removed; Nginx
  reloads itself on certificate renewal. A container of the customer's
  own that calls Nginx or the MCP server by container name must also join
  `swirl_edge_network`.
- **Behind a reverse proxy or ingress**: set `SWIRL_TRUSTED_PROXY_COUNT`
  (usually 1), or every sign-in appears to come from the proxy.
- **Sign-in**: an existing staff or superuser account is refused at its
  first SSO sign-in until a superuser allows the link from the Users
  admin; ordinary accounts bind automatically. **Before upgrading, make
  sure at least one superuser can sign in with a password** - if every
  superuser signs in by SSO, nobody is left to allow the links. A Microsoft Authenticator
  whose URLs use `common`, `organizations` or `consumers` needs the tenant
  ID in them, or `MICROSOFT_ALLOW_ANY_TENANT=true`. With `PROTOCOL=https`
  the cookies are marked Secure; a deployment also reached over http
  needs `SESSION_COOKIE_SECURE=false` and `CSRF_COOKIE_SECURE=false`.
- **Providers - check owners before upgrading**: providers that use
  database, index, vector or file connectors, or internal addresses, run
  only when owned by a staff or superuser account. Objects saved by users
  who are not administrators are private by default; what was already
  shared stays shared. Providers loaded by `load_data` are not affected.
- **Box**: the dedicated `Box` connector is retired; the preloaded
  "Files - Box.com" provider uses `RequestsGet`. Inventory any provider
  still on the old connector during Assess and plan its replacement.
- **Google Programmable Search**: the upgrade removes nothing, but
  providers that call `googleapis.com/customsearch` stop working when
  Google ends that API on January 1, 2027. 5.1 ships Brave Search,
  You.com, Parallel.ai, Vertex AI Search and Wikipedia providers
  (inactive) as replacements.
- **API clients and scripts**: an invalid token is answered with 401 (was
  403); one query asks one source for at most
  `SWIRL_MAX_RESULTS_PER_QUERY` results (default 100); an account that
  posts to the index or cache-ingest APIs must be staff; after changing
  the MCP account's password run `manage.py ensure_token` again.
- **Flower** starts only with both `FLOWER_USER` and `FLOWER_PASSWORD`.
- **Kubernetes**: upgrade the Helm chart to 0.7.0, the chart for 5.1.
  Its image tags default to `v5_1_0_0`, so the chart upgrade is also the
  image upgrade unless the values set the tags (`swirl.image.tag`,
  `redisCache.image.tag`, `redisBroker.image.tag`, `tika.image.tag`);
  back up the database first. With a chart before 0.6.0 a 5.1 image does
  not complete a search. Coming from such a chart, the upgrade
  adds Qdrant, object storage and Ollama (each on by default), two
  persistent volumes and two more Celery worker deployments - check
  capacity first (the new pods request 2.75 CPU and 9.5Gi between them).
  A renderer without cluster access (`helm template`, some GitOps
  controllers) must be given `SECRET_KEY` and the object storage key pair.
- **Own Celery commands**: 5.1 adds a `search_orchestrator` queue with
  its own worker. `swirl.py start` and the SWIRL container start it; a
  deployment that starts workers with its own commands must add one, or
  set `SWIRL_ORCHESTRATOR_CONCURRENCY=0`.
- **Compose: take the 5.1 bundle, not only the new image version.** The
  start script in bundles before 5.1 (`scripts/swirl-load.sh`) never
  started the worker for the `corpus` queue, which indexes documents for
  the Semantic Cache, so documents saved to the cache waited in the queue
  and were not indexed. An upgrade that only changes `SWIRL_VERSION` in
  `.env` keeps the old script and the gap. Replace the bundle files as
  for 5.0, or, where the customer keeps their own copy of the script,
  add `celery-corpus-worker` to its `swirl.py start` line and restart.
  Helm deployments are not affected: the chart starts this worker.
- **Semantic Cache eviction**: new nightly task at 03:15 that removes
  cached documents whose stored body is past
  `SWIRL_STORAGE_EXPIRATION_DAYS` (default 90); pinned documents are
  exempt. `SWIRL_CACHE_EVICTION_ENABLED=False` switches it off, and also
  stops SWIRL from hiding expired hits. Tell the customer before the
  first night if they expect old cache content to stay.
- **Scheduled task times** (02:30 and 03:15) are in `CELERY_TIMEZONE`,
  default America/New_York - set it if the nightly window matters.
- **Search-only mode**: an upgraded installation keeps its full stack
  until `SWIRL_SEARCH_ONLY` is added to `.env`; only a new compose
  installation ships with `auto`. See `/swirl:install`.
- **SWIRL shown in a frame**: 5.1 refuses to be framed, including by
  pages on its own address. A deployment embedded in another site needs
  `CSP_FRAME_ANCESTORS` in `.env` (`self` and/or the origins that may,
  separated by spaces).
- **Nightly improvement task**: new at 02:30; it writes recommendations
  and changes nothing by itself. `SWIRL_IMPROVEMENT_PIPELINE_ENABLED=false`
  switches it off.
- **Backups (compose)**: take a new backup with `scripts/backup.sh` after
  upgrading - a backup attempted with the 5.0 bundle's script did not
  complete. Take the pre-upgrade backup with the doctrine above, not with
  the 5.0 script alone.
- **Default administrator password**: superusers see a warning in the
  admin while any superuser still uses the shipped password. Change it
  with `python swirl.py adminpw <username> <new password>` (have the user
  type the value), or set `SWIRL_ADMIN_PASSWORD` for a container
  deployment.
- **Seed and restart** as for 5.0 (`load_data`, `reload_ai_prompts`,
  `load_branding`), then a full-stack restart.

## Database move: local container → external PostgreSQL

Do this before the app upgrade. Match the major version (the bundles pin
`postgres:16`), so it is dump/restore, not a version upgrade. Run all
client commands via the `postgres:16` image already on the host.

1. Create the target server. Azure Flexible Server specifics: delegated
   subnet (`/27` or larger, delegated to
   `Microsoft.DBforPostgreSQL/flexibleServers`, empty, dedicated) in the
   same or peered VNet; private access; PostgreSQL 16; automated backups
   on.
2. Create role and database. Azure gotcha - the Flex admin is not
   superuser, so grant first:
   ```sql
   CREATE ROLE <sql-user> LOGIN PASSWORD '<database-password>';
   GRANT <sql-user> TO <admin-user>;    -- required on Azure
   CREATE DATABASE swirl OWNER <sql-user>;
   ```
   Re-use the deployment's existing `SQL_USER`/`SQL_PASSWORD` to minimize
   `.env` churn.
3. Stop the stack; start only the DB
   (`docker compose --profile db up -d postgres`); take the migration
   dump (`pg_dump -Fc`).
4. Restore with `pg_restore --no-owner --no-privileges -h <server-fqdn>
   -U <sql-user> -d swirl <dump>`. Ownership warnings are normal; data
   errors are not. Verify row counts against pre-stop numbers.
5. `.env`: `USE_LOCAL_POSTGRES=false`, `SQL_HOST=<server-fqdn>`,
   `SQL_PORT=5432`, `SQL_SSLMODE="require"` (managed Postgres enforces
   TLS; a lab stand-in container without TLS needs `prefer` instead).
   Restart - the db profile drops out automatically. The local volume
   remains untouched as instant rollback: flip the keys back.
6. Record the timestamp before any later schema-changing step - it is the
   point-in-time-restore target.

## Air-gapped hosts

- Side-load images: on a connected machine,
  `docker pull --platform linux/amd64 <image>` (the platform flag is
  mandatory when pulling on Apple silicon - the target VM is almost
  always amd64), then `docker save | gzip`, transfer, `docker load`.
  A 5.x set is roughly 12 GB compressed; plan transfer time. Grouping
  that works: app image alone, ollama alone, small sidecars together.
- After load: `docker images | grep <version-tag>` is the gate before
  proceeding.
- If a temporary egress window is used instead: run the 401 registry test
  before starting, close the window after, and run the bundle's image
  pull script only after the new `.env` is in place (it reads versions
  and profiles from it).

## Verification (minimum bar)

- All expected containers up and healthy; retired ones absent or
  stopped-orphan only.
- Version string: UI `?` menu, or in-container
  `python -c "from swirl.banner import SWIRL_VERSION; print(SWIRL_VERSION)"`.
- Pre-existing data intact: user count, provider count, and the marker
  object if planted.
- Live federated search through the API with a real token; expect ranked
  results from multiple sources.
- Log gate: zero `ERROR`/`Traceback` in `logs/django.log`; scan
  `docker logs swirl_app` and the init container.
- Compose, 5.1 and later: the corpus worker is running
  (`docker exec swirl_app ps -eo args | grep "[Q] corpus"` prints a
  line). If it prints nothing, the start script is from an older bundle;
  see the 5.0.x → 5.1.0.0 section.
- License banner matches expectation (licensee, entitlement lines).

## Symptom catalog

- Service exits instantly, log shows `<word>: command not found` → an
  unquoted value in `.env` (usually the license). Single-quote it.
- `password authentication failed` in the init container on a "fresh"
  install → a stale named Docker volume reused old DB init. Remove the
  stale volumes or expect the old data. (Labs and re-installs only - in
  a customer upgrade, the volume IS the data.)
- Startup fails with `Conflict. The container name ... is already in
  use` → a stale stopped container from a previous deployment on the same
  host (the compose file pins container names). Remove the stale stopped
  container, then start.
- Setup flag present but provider count near zero on a "fresh"
  deployment → an aborted first start wrote the one-time flag before
  seeds loaded. `load_data` is add-only and reconciles safely.
- Compose orphan warnings after upgrade → retired services; remove the
  stopped containers after verification, not before.
- Loaded images won't run on the customer VM → arm64 images side-loaded
  from Apple silicon without `--platform linux/amd64`.

## Community → Enterprise

1. **Inventory the current deployment.** List SearchProviders:
   ```bash
   curl -s http://localhost:8000/api/swirl/searchproviders/ \
     -H "Authorization: Token <api-key>"
   ```
   Note which are customized (non-seed) - those are what you migrate.
   Also note users and any RAG setup (Community: the `OPENAI_API_KEY`
   env var).
2. **Stand up Enterprise** alongside, on a different port - do not
   overwrite the Community stack; you want rollback for free. Use
   `/swirl:install` with the public compose bundle
   (https://github.com/swirlai/docker-compose) and `<license-json>`.
3. **Carry providers over.** For each customized provider: GET it from
   Community, strip `id`, `owner`, and date fields, POST it to the
   Enterprise endpoint (a provider POST needs username and password
   sign-in, `curl -u`; an API token is refused for it). Credentials are write-only - the export will not
   contain usable secrets; the user must re-enter each `<api-key>` /
   connection string. Never ask them to paste secrets into chat - have
   them edit the JSON file or the admin UI directly.
4. **Recreate users** (admin UI or API), then re-do AI setup as
   Enterprise AI Providers (`/swirl:rag`) - the env-var key does not
   carry over.
5. **Verify** with the same query on both stacks side by side: same
   sources responding, results ranked, RAG answering with citations.
   Only then retire the Community stack.
