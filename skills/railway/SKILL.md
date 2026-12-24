---
name: railway
description: |
  Deploy, configure, manage, and troubleshoot SWIRL Enterprise on Railway -
  the one-click hosted template: deploy flow, variables, AI providers,
  Microsoft 365 connection, the Railway API, version updates, and
  operations recipes. /swirl:railway [what they want to do]
user_invocable: true
---

# SWIRL on Railway

Railway is the hosted alternative to running SWIRL's Docker Compose stack
yourself: a one-click template deploys the full SWIRL 5 Enterprise stack
into the customer's own Railway workspace, on their bill.

- Template: https://railway.com/deploy/swirl-enterprise
- Services deployed: `swirl` (app + celery workers), `postgres`, `redis`,
  `qdrant`, `seaweedfs` (cache body storage, S3 API), `tika` (text
  extraction), `ollama` (local model, CPU only).
- The SWIRL app image is private; the template carries hidden registry
  credentials that attach automatically. Deployers need the Railway **Pro
  plan** for private-image templates.
- Resources are usage-billed per second; services scale vertically. There
  are no instance types to pick.
- License: the customer requests one at https://swirlaiconnect.com/deploy/
  (delivered by email). Docs: https://docs.swirlaiconnect.com/railway-guide

Conduct rules for this skill, on top of the usual ones: never echo license
values, API keys, passwords, or Railway variable values - the Railway
variables API returns DECRYPTED values, so extract the single value you
need programmatically and never print query results raw. Destructive
operations (cache reset) require explicit user consent with the
consequence named.

## Deploy walkthrough

1. Railway account on the Pro plan, logged in.
2. Open the template URL, click Deploy.
3. Fill the prompted variables (below). Only `SWIRL_LICENSE` requires real
   thought; everything else has working defaults or generators.
4. Wait for all services to go green. The `swirl` service is last:
   migrations run before each deploy starts, then data load and
   collectstatic run at start-up.
5. Open the swirl service's public domain (Railway generates
   `<name>.up.railway.app`). Log in as `admin`; the password is the
   generated `ADMIN_PASSWORD`, readable in the swirl service's Variables
   tab. Have the user read it there - do not fetch and display it. The
   variable is used once, when the account is created: changing it later
   does not change the password, and after a password change in SWIRL
   the variable is out of date.
6. First search works out of the box with the shipped public sources
   (on SWIRL 5.1 a default search covers Google News and arXiv; the
   Internet Archive and Europe PMC are active and can be picked in the
   source list; the set differs by release). RAG answers need an AI provider
   (next section).

## Template variables

The deploy form asks for these (names only - never echo values):

- `SWIRL_LICENSE` - multiline license JSON. Mandatory for Enterprise
  features; Semantic Cache additionally requires the cache entitlement in
  the license.
- `ADMIN_EMAIL` - required; the email address of the admin account.
- `ANTHROPIC_API_KEY` - optional, strongly recommended. When set,
  start-up activates a Claude provider (claude-haiku-4-5) as the default
  rag + chat provider; RAG answers take roughly 15 seconds. Without it,
  RAG falls back to CPU Ollama: expect 30 to 90+ seconds per answer. In
  the admin the row keeps its shipped name, "Anthropic Claude (Sonnet
  4.6)", while its model field reads `claude-haiku-4-5`.

Generated for the user: `ADMIN_PASSWORD` (used once, see the walkthrough).

Not set by the template; add it on the swirl service when needed:

- `SWIRL_RAG_PAGEFETCH_TEXT_EXTRACT_TIMEOUT` - seconds for Tika extraction
  during cache promotion. The default of 90 is too low for multi-MB PDFs
  on Railway; 300 is the tested value.

Wired automatically by the template - do not touch: `SQL_*`, `CELERY_*`,
Redis URLs, `SWIRL_QDRANT_URL`, `SWIRL_QDRANT_MODE`, `SWIRL_STORAGE_*`,
`TIKA_SERVER_ENDPOINT`, `TIKA_CLIENT_ONLY`, `SWIRL_OLLAMA_URL`,
`ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `IN_PRODUCTION`, `PROTOCOL`,
`SWIRL_FQDN`, `SWIRL_PORT`, `PORT`, `POSTGRES_SUPER_PASSWORD`. Registry
credentials on the swirl service are template-provided and immutable -
do not attempt to change them.

## AI providers

- With `ANTHROPIC_API_KEY` set at deploy: Claude is active and default for
  rag + chat. Nothing else to do.
- The key can be added AFTER deploy: set the variable on the swirl
  service. Railway starts a new deployment for a variable change by
  itself, and the start-up step picks the key up; it runs at every start.
- Ollama runs CPU-only and stays enabled for supporting tasks (pin
  labels, date extraction, the improvement pipeline). Never position
  local-model chat as
  the primary path; it is a fallback, and it is slow on shared CPU.

## Microsoft 365 connection

Two parts: an Azure app registration in the customer's tenant, and the
Microsoft entry under Authenticators in the SWIRL admin. The template has
no variable for this; it is set up after the deploy.

Azure app requirements:
- Delegated Graph scopes: `User.Read Mail.Read Files.Read.All
  Calendars.Read Sites.Read.All Chat.Read offline_access`.
- Redirect URI (type Web):
  `https://<their-swirl-domain>/swirl/callback/microsoft-callback` - this
  must be added for the Railway-generated domain exactly, or OAuth fails.

In SWIRL, signed in as `admin`:

1. Open `https://<their-swirl-domain>/admin/`, then Authenticators, then
   the entry named Microsoft.
2. Set the client id and the client secret of the Azure app; set App URI
   to `https://<their-swirl-domain>`; put the tenant id in place of
   `<tenant-id>` in both the Auth URI and the Token URI
   (`https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/...`);
   leave the callback path and the scopes as shipped; tick Active; save.
3. Under SearchProviders, activate the M365 sources wanted (Teams chat,
   Outlook messages, Outlook calendar, OneDrive, SharePoint).

The user types the client secret into the admin form themselves - never
have them paste it into chat. After that, each user connects Microsoft
from the SWIRL UI (profile / authenticator button) via a consent +
redirect round trip.

Known behavior: when a user's Microsoft connection has lapsed (the token
could not be refreshed, or consent was revoked), all the M365 sources
show `status: ERROR, retrieved: -1` with no visible error banner. The fix
is reconnecting Microsoft in the UI - check this FIRST whenever "M365
sources return nothing".

## Managing a deployment via the Railway API

Endpoint `https://backboard.railway.com/graphql/v2`, header
`Authorization: Bearer <railway-token>` - the CUSTOMER's account or
workspace token, created in their Railway account settings. (A project
token uses the header `Project-Access-Token` instead and reaches one
environment only.)

Gotchas:
- Railway's edge returns 403 to the default python-urllib user agent. Use
  curl, or set a curl/browser-like User-Agent.
- The `variables` query returns decrypted values: extract what you need
  programmatically; never print the response.
- Setting a variable starts a new deployment by itself unless
  `skipDeploys: true` is passed in the input, so do not also call
  `serviceInstanceRedeploy` after it. A start-command change does need
  the explicit redeploy.
- Never pass `replace: true` to `variableCollectionUpsert`: it deletes
  every variable that is not in the call.

Proven operations (GraphQL):

```text
# Latest deployment status
query { deployments(first: 1, input: { projectId: "...", environmentId: "...",
  serviceId: "..." }) { edges { node { id status } } } }

# Boot/runtime logs
query { deploymentLogs(deploymentId: "...", limit: 200) { message severity timestamp } }

# Read variables (extract single values; never print raw)
query { variables(projectId: "...", environmentId: "...", serviceId: "...") }

# Set variables (starts a deployment unless skipDeploys: true is added)
mutation { variableCollectionUpsert(input: { projectId: "...", environmentId: "...",
  serviceId: "...", variables: { NAME: "value" } }) }

# Delete a variable
mutation { variableDelete(input: { projectId: "...", environmentId: "...",
  serviceId: "...", name: "NAME" }) }

# Change start command / healthcheck
mutation { serviceInstanceUpdate(serviceId: "...", environmentId: "...",
  input: { startCommand: "..." }) }

# Redeploy a service (needed after a start-command change)
mutation { serviceInstanceRedeploy(serviceId: "...", environmentId: "...") }

# Find service ids
query { project(id: "...") { services { edges { node { id name } } } } }

# Public domain
query { domains(projectId: "...", environmentId: "...", serviceId: "...") {
  serviceDomains { domain } } }
```

## Updating SWIRL versions

- The template pins a specific image tag, which can trail the newest
  SWIRL release. A change to the template reaches NEW deployments only:
  Railway has no update mechanism for templates built from Docker
  images, so existing deployments do not follow it.
- Redeploying an existing swirl service pulls the same tag again; it
  never moves the deployment to another version. The deployer cannot
  change the image either: the hidden registry credentials make
  user-side source edits fail, so do not document or attempt it.
- To move an existing deployment to a newer SWIRL release, direct the
  customer to SWIRL support. Do not promise an in-place upgrade.
- Database migrations run before each deploy of the swirl service
  starts.

## Operations recipes

- **Health**: `https://<domain>/swirl/health/celery/` (also Railway's
  probe path).
- **Logs without a Railway token**: sign in to SWIRL as `admin` (from
  5.1 the log viewer needs a staff account), then
  `https://<domain>/swirl/logs.html?file=<name>.log` - useful names:
  `django.log`, `celery-search-worker.log`,
  `celery-interactive-worker.log`, `celery-corpus-worker.log` (cache
  promotion), `celery-pagefetch-worker.log`. These files live inside the
  container and start empty at each deploy; older history is in
  Railway's deploy logs.
- **Semantic Cache clean-slate reset** (destructive - explicit consent
  first; intended for test/eval resets):
  1. Read the swirl service's current start command. It is one long
     `sh -c '...'` string. If it does not already carry the `WIPE_CACHE`
     gate, send the WHOLE command back through `serviceInstanceUpdate`,
     unchanged except for this text inserted inside the quotes,
     immediately before `python manage.py init_qdrant`:
     `if [ "$WIPE_CACHE" = "1" ]; then python manage.py
     reset_semantic_cache --apply --yes; fi && `
     A shortened or altered copy breaks the service, so build it in a
     script, not by hand. Then redeploy the service.
  2. Set `WIPE_CACHE=1` on the swirl service (that starts a deployment).
  3. Confirm in deploy logs: "Semantic cache reset summary" with the row
     counts, and "swirl_corpus re-created via init_qdrant". The reset
     removes the cache's index and its records; document bodies already
     stored in SeaweedFS are not deleted.
  4. DELETE the `WIPE_CACHE` variable so later deploys do not wipe
     again. This step is not optional.
- **Scripted SWIRL management**: an API token can read
  (`Authorization: Token <api-key>`), but a token write is refused with
  403 "CSRF Failed". To create, change or delete through the API, sign
  in with username and password on the `/swirl/...` prefix
  (`curl -u <username>:<password>`), or make the change in the admin UI.

## Symptom catalog

- Search runs but the UI never shows results; browser console shows
  mixed-content errors -> `IN_PRODUCTION` is not true -> set it, redeploy.
- Healthcheck failing on deploy -> `healthcheck.railway.app` missing from
  `ALLOWED_HOSTS` -> restore the template default.
- All M365 sources ERROR / retrieved -1 -> the user's Microsoft
  connection has lapsed -> reconnect Microsoft in the UI. If it never worked, check the Azure app
  redirect URI matches the deploy domain exactly.
- Caching a document spins for minutes per doc -> seaweedfs lacks volume
  capacity (S3 writes retry about 2 minutes then give up; documents index
  without stored bodies) -> the seaweed start command must include
  `-master.volumeSizeLimitMB=1024` (present in the current template; older
  deploys may lack it). Healthy promotion is 1 to 2 seconds per document;
  `storage_write_failed` lines in `celery-corpus-worker.log` mean the flag
  is missing.
- Large scanned PDFs fail to cache with "Apache Tika unreachable" -> that
  message usually means the extraction TIMED OUT, not that Tika is down ->
  raise `SWIRL_RAG_PAGEFETCH_TEXT_EXTRACT_TIMEOUT` (300 recommended). Very
  large scanned documents may exceed what shared-CPU OCR can do; set that
  expectation honestly.
- RAG returns an LLM provider error mentioning a bare model name -> the
  local model path requires the `ollama/` model prefix. The template's
  start-up step adds it at every start, so redeploy the swirl service;
  if the name is still bare, set the model to `ollama/<model>` on that
  AI Provider in the admin.
- Chat/RAG very slow with no Anthropic key -> expected on CPU Ollama; add
  `ANTHROPIC_API_KEY`.
- Branding/logo 500s after deploy -> redeploy the swirl service (the
  default branding is loaded again at each start); if it persists,
  contact SWIRL support.
- A custom logo or branding is gone after a redeploy -> expected on the
  template: the default branding is loaded at each start and uploaded
  files are not on a volume.

## What you may claim (verified on a live deploy)

Federated search across web + M365 sources, neural re-ranking, RAG with
Claude at roughly 15-second answers, Semantic Cache promotion at 1 to 2
seconds per document, authenticated M365 content via Graph, version
clustering of near-duplicate documents, canonical version election with
scored reasoning, persistence across restarts, per-user M365 OAuth.

Do not claim: GPUs, deploy-time guarantees, auto-upgrades, or local-model
chat performance.
