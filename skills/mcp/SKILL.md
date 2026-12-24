---
name: mcp
description: |
  Connect Claude (Desktop, Code, or any MCP host) to SWIRL via the SWIRL MCP
  server, so agents can run federated searches, read documents, and get
  grounded RAG answers over the organization's sources. /swirl:mcp
user_invocable: true
---

# SWIRL MCP Hookup

**This skill covers the MCP server built into SWIRL Enterprise
(`swirl_mcp`).** SWIRL Community does not include it; Community has its
own, separate open-source MCP server with different tools and set-up. If
the user is on Community, say so up front and point them at the MCP
Server (Community) guide at https://docs.swirlaiconnect.com/mcp-guide -
don't walk them through the steps below, which can't work there.
Everything below assumes Enterprise.

SWIRL Enterprise ships an MCP server (`swirl_mcp`) that exposes federated
search to any MCP host. It's a standalone process that calls a running SWIRL
deployment over HTTP - all permissions, licensing, and workspace scoping are
enforced by SWIRL exactly as for any API client.

## Tools the agent gets

`search`, `get_search_results`, `list_providers`, `search_rag` (grounded
answer + citations; `rag_answer` is its deprecated older name; use `search_rag`), `chat` (SWIRL Assistant, needs the `chat_api` license
feature; from SWIRL 5.1 it takes `answer_mode`: `quick`, the default, or
`thoughtful`, which runs follow-up searches before answering),
`read_document` (windowed full text of docs from *your own*
results - arbitrary URLs are refused), `score_document`. Read-only resources
(`swirl://providers`, `swirl://health`, `swirl://license`, ...) are
secret-scrubbed by field whitelists - credentials can never appear.

## Setup - Mode A (static token; one user, laptops and PoCs)

In static-token mode every MCP call acts as one SWIRL user, and the MCP
endpoint itself does not check who is calling. Choose the set-up by how
SWIRL is installed.

### Docker Compose (the usual case)

The bundle runs the MCP server as its own container, `swirl_mcp`, on
streamable HTTP.

1. In `.env` set `MCP_ENABLED=true` and `SWIRL_MCP_TOKEN` to a random
   value of at most 40 characters (`openssl rand -hex 20`; the user sets
   it, it is not shown in chat). Optionally set `SWIRL_MCP_USER` to the
   account every MCP call acts as (default `admin`; a dedicated account
   that is not an administrator is better). Leave `SWIRL_MCP_PORT` at
   8675.
2. Start the stack. The bundle's service scripts add the MCP container
   when `MCP_ENABLED=true`. When the stack is run by hand with
   `docker compose up -d`, that setting does nothing by itself: also add
   `mcp` to `COMPOSE_PROFILES` in `.env` (for example
   `"svc,db,setup,mcp"`), then `docker compose up -d` again. On a first
   set-up the account gets the token automatically. On an installation
   that was already set up, run once:
   `docker exec swirl_app python manage.py ensure_token <username>`.
   This replaces the account's API token: anything else that used the
   old token of that account gets 401 from then on, which is one more
   reason for a dedicated account. Until it has run, every tool answers
   "unauthorized (HTTP 401)".
3. On the SWIRL host:
   `claude mcp add --transport http swirl http://localhost:8675/mcp`.
   For Claude Desktop and other hosts it is an `mcpServers` entry with
   `"type": "http"` and that `url`. `claude mcp list` should then show
   the server as connected. No token goes in the client; the
   container holds it.
4. The port is published on 127.0.0.1 only. To reach it from another
   machine set `SWIRL_MCP_PUBLISH_ADDRESS="0.0.0.0"`, and only on a
   trusted network: anyone who can reach the endpoint acts as the
   token's user.
5. Verify as in step 3 of the next section.

### Kubernetes (Helm chart)

Set `mcp.enabled: true` and `SWIRL_MCP_TOKEN` under
`swirl.secret.envSecrets`; a chart job gives the token to the account in
`mcp.auth.tokenUser` (default `admin`). The endpoint is
`http://mcp.<namespace>.svc.cluster.local:8675/mcp`, reachable inside the
cluster only in this mode.

### stdio from a SWIRL Enterprise source checkout

`python -m swirl_mcp` only works where the SWIRL package and its
dependencies are installed: run it from the checkout with its virtual
environment active. It is not available on a machine that only talks to
a Docker or Kubernetes installation; use the HTTP set-up above there.

1. On the SWIRL host, mint a DRF token for the user the agent should act as
   (the agent inherits exactly that user's permissions and source access;
   the command prints the token, and an account has one token, so this
   returns the existing one if there is one):
   ```bash
   python manage.py drf_create_token <username>
   ```
2. Register with Claude Code (stdio, token via environment - never
   hardcoded, never in args):
   ```bash
   claude mcp add swirl \
     -e SWIRL_MCP_TOKEN=<api-key> \
     -e SWIRL_MCP_BASE_URL=http://localhost:8000 \
     -- python -m swirl_mcp
   ```
   For Claude Desktop, the equivalent `mcpServers` entry goes in its config
   with the same `env` block, the full path to the virtual environment's
   `python` as the command, and `"cwd"` set to the checkout.
3. Verify: in a fresh session, ask the agent to `list_providers`, then run a
   search whose results you can confirm in the Galaxy UI.

Key environment variables (flag > env > default): `SWIRL_MCP_TOKEN`
(required in static mode), `SWIRL_MCP_BASE_URL` (default
`http://localhost:8000`), `SWIRL_MCP_TRANSPORT` (`stdio` default, or
`http`), `SWIRL_MCP_HOST` (HTTP bind address, default `127.0.0.1`),
`SWIRL_MCP_PORT` (default 8675), `SWIRL_MCP_RAG_POLL_TIMEOUT`
(default 90s - raise for slow local models).

## Setup - Mode B (OAuth 2.1 resource server; multi-user production)

For shared deployments, run the server with `SWIRL_MCP_AUTH=oidc` over HTTP.
The MCP host runs PKCE against the customer IdP; the server validates each
bearer JWT (issuer, audience, JWKS signature) and forwards it to SWIRL,
which maps it to the real calling user - per-user permission trimming
applies to each caller. Server-side requirements: an active Authenticator
with `issuer` and `jwks_uri` set, accepted audiences configured
(`SWIRL_OIDC_API_AUDIENCE`), and an IdP audience mapper.

The MCP server will not start in this mode without all three of
`SWIRL_MCP_OIDC_ISSUER`, `SWIRL_MCP_OIDC_JWKS_URI` and
`SWIRL_MCP_OIDC_AUDIENCE` (optional: `SWIRL_MCP_OIDC_SCOPES`,
`SWIRL_MCP_RESOURCE_URL`). With the Helm chart these are
`mcp.auth.mode: oidc` and `mcp.auth.oidc.*`. `SWIRL_MCP_OIDC_AUDIENCE`
must be one of the values in SWIRL's `SWIRL_OIDC_API_AUDIENCE`; if they
differ, every tool call fails with an authentication error. Register the
MCP host as a client in the IdP: the server does not offer dynamic
client registration. Clients connect to `https://<mcp-host>/mcp` with the
HTTP transport.

Never deploy static-token mode multi-user: everyone would act as one
SWIRL user.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Every tool fails with a license message | SWIRL license missing/invalid (SAPI answers 402). Check `swirl://license`. |
| `chat` refuses ("Chat is not available ...") | The license lacks the `chat_api` feature (check `swirl://license`), or the token's user lacks the chat permission, or the token is no longer valid (then the other tools fail with 401 too). On SWIRL 5.0 `chat` is also refused in static-token mode even with the feature licensed (fixed in 5.1); use `search_rag` there. |
| `chat` answers with an error when `providers` is given | Pass provider ids (from `list_providers`) to `chat`, written as strings (`["64"]`, not `[64]`), even though the tool's own description mentions names and tags; names and tags are accepted by `search` but not by `chat`. |
| `search` fails on `providers` | It takes a list (`["<name-or-tag>"]`), not a single string. |
| Tools time out on RAG | Cold local model; raise `SWIRL_MCP_RAG_POLL_TIMEOUT`. |
| `chat` returns `"status": "timeout"` with an empty reply | The model had not answered within the tool's wait (common with the bundled local model on CPU). Do not send the question again: call `chat` with the same `chat_id` and a short follow-up such as "continue", and a larger `timeout`. |
| Connection refused | `SWIRL_MCP_BASE_URL` wrong from the server's vantage point (containers: `host.docker.internal`, not `localhost`). |
| MCP port unreachable from another host after a 5.1 upgrade (compose) | 5.1 publishes the MCP port on 127.0.0.1 by default. Set `SWIRL_MCP_PUBLISH_ADDRESS=0.0.0.0` in `.env` only if other hosts must reach it directly. |
| Tools fail with 401 after the MCP account's password was changed or the account was deactivated | Either one removes the account's API token (5.1). Docker Compose: `docker exec swirl_app python manage.py ensure_token <username>` gives the account the token already in `SWIRL_MCP_TOKEN`; nothing else changes. Helm: run `helm upgrade`; the token job provisions it again. stdio set-up: run `python manage.py drf_create_token <username>` again and put the new value in the client's `SWIRL_MCP_TOKEN`. |
| Agent sees no providers | The token's user has no shared/owned providers - fix SWIRL-side access, not the MCP config. |
