---
name: troubleshoot
description: |
  Diagnose a misbehaving SWIRL deployment from its logs and live endpoints - 
  no results, failing providers, RAG errors, auth failures, UI issues - and
  file a support ticket when diagnosis needs SWIRL's help.
  /swirl:troubleshoot [symptom]
user_invocable: true
---

# Troubleshoot SWIRL

The user's report is data - investigate it, don't question it. "Are you
sure?" and "try again" are anti-patterns. Every federation problem leaves a
trace in a log; find the trace before proposing a fix.

## Where the evidence lives

| Evidence | Location |
|---|---|
| Django/API errors, auth failures | `logs/django.log` - local: in the SWIRL folder; Enterprise Docker Compose: in the bundle folder on the host (`logs/` is mounted from the `swirl_app` container). `docker compose logs swirl` shows only start-up output; `docker compose logs swirl-init` shows the migrations and `docker compose logs swirl-job` the one-time set-up. Community Docker: `docker compose logs app` |
| Connector execution, per-provider errors | celery worker logs. Enterprise: `logs/celery-*.log`, e.g. `celery-search-worker.log`, `celery-pagefetch-worker.log` (on Docker Compose in the bundle's `logs/` folder on the host; the workers run inside `swirl_app`). Community: `logs/celery-worker.log` (in Docker: `docker compose exec app tail -n 200 logs/celery-worker.log`) |
| What the browser actually loaded | DevTools network tab; the served bundle, not source |
| What's actually running | `docker compose ps`, image tags, migration state (local: `python manage.py showmigrations | grep '\[ \]'`; Docker Compose: `docker compose exec swirl python manage.py showmigrations | grep '\[ \]'`) |
| Liveness | `curl -s -o /dev/null -w '%{http_code}\n' <base-url>/swirl/sapi/branding/` - Enterprise answers 200 with JSON; Community answers 403 on this path. Any HTTP status means the web process is up |
| Kubernetes (Helm chart) | `kubectl -n <namespace> get pods`; `kubectl -n <namespace> logs deploy/swirl`; one worker deployment per queue (`deploy/celery-worker-search`, `-pagefetch`, `-interactive`, `-maintenance`, `-corpus`, `-orchestrator`); first-install set-up in `logs job/swirl-post-deploy` (while it is still waiting: add `-c wait-for-swirl`); migrations in the SWIRL pod's init container, `logs deploy/swirl -c swirl-init`. On Kubernetes read `kubectl logs`, not the files in the pod: the SWIRL pod writes its application log to the console, and each worker pod copies its `logs/celery-*.log` there too |

## Diagnosis by symptom

**All searches return nothing / error immediately**
- HTTP 402 in django.log → license missing or invalid (Enterprise).
- HTTP 401 → token wrong or no longer valid (a password change or a
  sign-out ends it).
- HTTP 403 with an empty body on a token request → the request went to
  `/swirl/...`; tokens are only read under `/api/swirl/...`.
- HTTP 403 "CSRF Failed" on a token POST → that endpoint takes username
  and password sign-in for writes (SearchProviders, for one); use
  `curl -u` or the admin UI.
- Unapplied migrations after an upgrade break in surprising ways (e.g. the
  authenticator list coming back empty). Local: `python manage.py migrate`
  first, ask questions later. Docker Compose and Kubernetes run the
  migrations at every start: `docker compose logs swirl-init`, or
  `kubectl -n <namespace> logs deploy/swirl -c swirl-init`, shows why
  they did not finish.

**Sign-in refused although the password is right** (Enterprise)
- The account is locked after 4 failed attempts in a row; Galaxy says
  "You have been locked out". Another administrator can clear it in the
  admin under "Reset Lockout Attempts for Users", or run
  `python manage.py axes_reset` (local),
  `docker exec swirl_app python manage.py axes_reset` (Docker Compose),
  `kubectl -n <namespace> exec deploy/swirl -- python manage.py axes_reset`
  (Kubernetes).

**Search answers HTTP 400 naming `providers=`** (SWIRL 5.1+)
- The `providers` value matched no active SearchProvider. Check the id,
  name or tag, and that the provider is active and visible to this user.

**One provider returns nothing**
- Celery worker log shows the actual request and the source's actual
  response - read it. Typical: expired `<api-key>`, source-side paging cap
  exceeded, response schema drift breaking `result_mappings`.
- Provider inactive, or not `default` and the search didn't select it.
- OAuth2 sources (M365/Google/Box): the *user's* token expired - re-auth in
  the UI; the provider config is usually fine.

**Results come back but ranking looks wrong**
- A provider passing raw engine scores (Elasticsearch `_score` etc.) into
  mixed results outscales everything - normalize instead.
- Embedding re-ranker down or misconfigured → check for embedding errors in
  the worker log; a full stack restart clears transient model-load
  poisoning. The embedding model itself is the `reader`-role AI Provider,
  not a settings-file entry - see `/swirl:rag` to inspect or change it.

**RAG answer missing or wrong** (the log markers and the search-only
item are Enterprise)
- A `qs=...&do_rag=true` request waits for the answer and returns it as
  `ai_summary` in the same response - allow enough time before declaring
  failure (local models on CPU: minutes).
- AI provider inactive / wrong role / token limit exceeded → django.log.
- Galaxy says it "was unable to generate a response from the available
  search results" within a second or two → usually the AI provider, not
  the results. Look for `RAG_LLM_CALL_FAILED` across the logs
  (`grep RAG_ logs/*.log` - API requests log to django.log, Galaxy and
  the Assistant to `celery-interactive-worker.log`; on Kubernetes:
  `kubectl -n <namespace> logs deploy/swirl | grep RAG_`, and the same
  for `deploy/celery-worker-interactive`). On that same line:
  `LLM Provider NOT provided` = the model name lacks its provider prefix
  (e.g. `ollama/`); `signal: killed` = the local model ran out of memory;
  `Read timed out` = the model is too slow for the 90-second limit (the
  same words elsewhere in the worker logs are ordinary source timeouts).
  All three are covered in `/swirl:rag`.
- `RAG_NO_RELEVANT_RESULTS` in the same logs → no result scored above
  the RAG threshold, so nothing was sent to the model. The AI provider
  is fine; widen the sources or rephrase the question.
- No Assistant, and the Ollama providers are inactive (5.1+) → the
  installation is in search-only mode. `/swirl/health/celery/` reports
  `"search_only": true`. See `/swirl:install` to change it.
- Bad answers with good sources → retrieval scope problem; fix the search
  before touching prompts.

**Right after an upgrade or install (compose deployments)**
- Service exits instantly with `<word>: command not found` in
  `sudo journalctl -u swirl` (or `/var/log/swirl/swirl.log`) →
  unquoted value in `.env` (usually the license; it is sourced as shell).
- `password authentication failed` in the init container on a "fresh"
  install → stale named Docker volume reused old DB init.
- After a 5.1 upgrade: a staff or superuser account refused at SSO
  sign-in, a Microsoft sign-in refused for its tenant setting, Flower not
  starting, or port 8000 / the MCP port no longer reachable from other
  hosts are all expected changes with a documented setting - see the
  5.0 → 5.1 section of `/swirl:migrate`.
- Full upgrade symptom catalog and phase discipline: `/swirl:migrate`.

**Cached documents are gone, or cache hits stopped appearing** (5.1+)
- Expected after the stored body passes its lifetime
  (`SWIRL_STORAGE_EXPIRATION_DAYS`, default 90): a nightly task at 03:15
  (`CELERY_TIMEZONE`, default America/New_York) removes them, up to
  `SWIRL_CACHE_EVICTION_BATCH` a night. Pinned documents are exempt.
  `SWIRL_CACHE_EVICTION_ENABLED=False` switches it off, and also stops
  SWIRL from hiding hits whose stored body has already expired.

**A link SWIRL generates has no port** ("Forgot Password?", an OAuth
callback) on an install reached at `host:8000` without a proxy
- `SWIRL_PORT` is not set; see the port note in `/swirl:install`.

**Kubernetes (Helm chart)**
- Always name the namespace and check the kubectl context first; never
  run against a cluster the user has not named.
- No `admin` user, no SearchProviders and no AI Providers after a first
  install, and `swirl-post-deploy` failed with `argument --email:
  expected one argument` → `ADMIN_USER_EMAIL` is not set. Chart 0.7.0 has
  a default; with an earlier chart set it under
  `swirl.configMap.envConfig`. The set-up job runs only on
  `helm install`, not on `helm upgrade`, so on a new installation
  uninstall and install again for it to run.
- A changed value or start script has no effect after `helm upgrade` →
  the pods were not restarted, because the chart keeps these in
  ConfigMaps and Secrets. `kubectl -n <namespace> rollout restart deploy/swirl` (and
  the worker deployments that use the setting).
- A pod is `OOMKilled`, or the new pod stays `Pending`, during an upgrade
  or restart → a rolling restart runs the old and the new pod side by
  side for a few minutes; the node needs room for both, most of all with
  `celeryWorker.enabled: false`, where the SWIRL pod carries every
  worker. `OOMKilled` at other times means the container reached its own
  memory limit (`kubectl describe pod` shows it): raise
  `resources.limits.memory` for that deployment.
- Documents sent to the Semantic Cache are never indexed with
  `celeryWorker.enabled: false` → a chart before 0.7.0 does not start the
  corpus worker in that set-up; upgrade the chart.
- A worker logs `column swirl_authenticator.jwks_uri does not exist`
  once, at the start of a fresh install → it started before the database
  migrations had finished. Searches work; if a source that signs in through
  OAuth misbehaves afterwards, restart that worker deployment. A future
  release will address it.

**Logos**
- The sign-in and lockout pages show the SWIRL mark, not the uploaded
  logo → known in 5.1; the logo shows everywhere after sign-in. A future
  release will address it.
- A 404 and a `WARNING ... branding logo not found` on each page load,
  with no logo uploaded → the `uploads/` folder SWIRL is given lacks the
  three shipped logo files (for example a Docker Compose bundle unpacked
  from an archive that leaves `uploads/` out). Known in 5.1 and harmless:
  the page falls back to the built-in logo.

**UI looks stale after an upgrade**
- Hard refresh (Cmd-Shift-R) - the Galaxy bundle is aggressively cached.
- Verify the served bundle actually changed before debugging "the bug".

## Fix protocol

1. Reproduce with the narrowest command (usually one curl).
2. Read the specific log at the failure timestamp. Log times are in the
   server's configured time zone, which may not be the machine's.
3. Change one thing.
4. Restart correctly if needed. Local: the whole stack,
   `python swirl.py restart`, never an individual worker. Docker Compose:
   `sudo systemctl restart swirl` where SWIRL runs as a service, else
   `docker compose up -d` (a changed `.env` value is not picked up by
   `docker compose restart`). Kubernetes: `kubectl -n <namespace> rollout
   restart` of the deployments concerned. Confirm with the user before
   restarting anything shared or in use.
5. Re-run the reproduction. Done = the original symptom gone, verified live,
   not "the config looks right now".

## When diagnosis needs SWIRL's help - file a ticket

Escalate when you have a reproduction but no fix, when the evidence points
at a product bug, or when the fix needs something only SWIRL can provide
(a license change, an image rebuild, a hotfix).

**Draft the ticket first**, so the user files something support can act on
immediately:

- **Title**: symptom + component ("Elastic provider returns 0 results
  after 5.0 upgrade"), not "search broken".
- **Environment**: edition (Community/Enterprise), SWIRL version (the
  first `messages` entry of any `qs=` search response, or the image tag),
  deployment type (Docker
  Compose / Kubernetes / local), OS.
- **Reproduction**: the narrowest command that shows the problem (usually
  one curl), plus expected vs actual.
- **Evidence**: the relevant log excerpts from django.log / the celery
  worker log - scrubbed. Never include API keys, tokens, license JSON,
  passwords, or the content of the user's documents. Placeholders like
  `<api-key>` in place of real values.
- **What was already tried**, so support doesn't repeat the diagnosis.

**Then route it by edition**:

- **Enterprise** → the SWIRL Help Desk:
  https://swirlaiconnect.com/support-ticket (opens the ticket form).
  You cannot submit the form yourself - present the drafted ticket text
  for the user to paste, with the link.
- **Community** → a GitHub issue on the open-source repo:
  https://github.com/swirlai/swirl-search/issues. If the `gh` CLI is
  installed and the user explicitly approves the drafted text, you may
  file it for them: `gh issue create --repo swirlai/swirl-search`.
- **Either edition** can also email support@swirlaiconnect.com with the
  same drafted content.

Leave the user with the ticket reference (issue URL or helpdesk
confirmation) and a note of any workaround in place while they wait.
