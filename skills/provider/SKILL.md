---
name: provider
description: |
  SearchProvider wizard: connect a data source to SWIRL by choosing the right
  connector, building the provider JSON, creating it via the API, and testing
  it with a live query. /swirl:provider [source description]
user_invocable: true
---

# SearchProvider Wizard

A SearchProvider is a JSON-configured adapter that tells SWIRL how to query
one source and map its responses into SWIRL's unified result schema. Your job:
get from "I want to search X" to a provider that returns ranked results.

## Step 1 - pick the connector

Built-in connectors (the `connector` field):

| Source type | Connector |
|---|---|
| Any REST API returning JSON (GET) | `RequestsGet` |
| Any REST API returning JSON (POST body) | `RequestsPost` |
| Elasticsearch / OpenSearch | `Elastic` / `OpenSearch` |
| PostgreSQL / Oracle / Snowflake / Sqlite3 / BigQuery / MongoDB | `PostgreSQL`, `Oracle`, `Snowflake`, `Sqlite3`, `BigQuery`, `MongoDB` |
| Snowflake Cortex (AI) search | `SnowflakeAI` |
| Vector DBs | `QdrantDB`, `PineconeDB` |
| Microsoft 365 | `M365OutlookMessages`, `M365OneDrive`, `M365OutlookCalendar`, `M365SharePointSites`, `MicrosoftTeams` |
| Google Workspace | `GoogleDriveFiles`, `GoogleGmailMessages`, `GoogleCalendarEvents`, `GooglePeopleContacts` |
| Box | `RequestsGet` (the dedicated `Box` connector was retired in SWIRL 5.1; start from the preloaded "Files - Box.com" provider, which ships inactive) |
| SWIRL for Backstage index (5.1+) | `TantivyIndex` |
| Generative AI as a source | `GenAI` |
| SWIRL Semantic Cache (Enterprise) | `SwirlCorpusConnector` |

Most REST sources need no code - `RequestsGet`/`RequestsPost` plus mappings
cover them. The M365 and Google connectors need their Authenticator
(Microsoft, Google) configured first (they delegate the user's own
credentials - SWIRL never sees content the user can't already see). Box
(Enterprise) has no connector or preloaded Authenticator of its own: its
preloaded provider needs a Box OAuth2 access token that the user
supplies, for example as an `Authorization: Bearer <access-token>` entry
in `http_request_headers`; its content fetch uses the same token.

Edition note: the HTTP, search-engine, vector and most database
connectors, the Microsoft 365 connectors (Teams included) and
`TantivyIndex` are in both Community and Enterprise. Enterprise only: the
Google Workspace connectors, `SnowflakeAI`, `SwirlCorpusConnector`
(Semantic Cache) and the preloaded Box provider. In Community the
`PostgreSQL` connector is switched off as shipped: uncomment its import
in `swirl/connectors/__init__.py` and its entry in `CONNECTOR_CHOICES` in
`swirl/models.py`. The connector table in the Developer Reference at
https://docs.swirlaiconnect.com marks the Enterprise-only connectors;
check it before promising a Community user a specific connector.

## Step 2 - build the provider JSON

Core fields:

```json
{
  "name": "My Source",
  "description": "What this source contains and when to use it",
  "connector": "RequestsGet",
  "url": "https://api.example.com/search",
  "query_template": "{url}?q={query_string}",
  "query_mappings": "",
  "response_mappings": "FOUND=total,RESULTS=items",
  "result_mappings": "title=name,body=description,date_published=created,url=link,NO_PAYLOAD",
  "results_per_query": 10,
  "credentials": "<api-key-or-auth-spec>",
  "tags": ["example", "docs"],
  "active": true,
  "default": true
}
```

- `query_template` interpolates `{url}` and `{query_string}`; SQL connectors
  interpolate into the query text instead. If the API's URL already has
  parameters, keep them in `url` and continue with `&`:
  `"{url}&<param>={query_string}"`.
- `response_mappings` example for a nested response:
  `FOUND=query.searchinfo.totalhits,RESULTS=query.search`.
- A result with no URL field of its own: build one from another field
  with a quoted template, e.g.
  `url='https://en.wikipedia.org/?curid={pageid}'`.
- `http_request_headers` (a JSON object) for sources that want a header
  such as `User-Agent`.
- `default`: `true` puts the provider in every search that does not name
  its sources; `false` means it runs only when asked for by `providers=`
  or a tag.
- Quickest start: GET an existing provider that uses the same connector
  (`/api/swirl/searchproviders/<id>/`) and copy its shape; fields this
  skill does not mention (`query_processors`, `result_processors`,
  `query_mappings`, `page_fetch_config_json`) can keep the values that
  provider has.
- `response_mappings` says where the response holds the hit count
  (`FOUND=`) and the list of results (`RESULTS=`), as JSON paths - set it
  when the list is not at the top level of the response.
- `result_mappings` maps source fields → SWIRL schema
  (`title`, `body`, `url`, `date_published`, `author`); `NO_PAYLOAD` drops
  unmapped fields. For a nested field write the dotted path bare:
  `author=created_by.name`. Single quotes are only for a template that
  builds a value from fields in braces, such as
  `url='https://example.com/item/{id}'`; a quoted path without braces is
  stored as literal text. Fetch one raw response from the source first
  and map from reality, not from API docs.
- `credentials` formats vary by connector (e.g. `bearer=<api-key>`,
  `X-Api-Key=<api-key>` header form, DB connection strings); leave it
  empty for a public source. Never print real values back to the user.
- `tags` let users scope a search by putting the tag before the terms
  (`example:quarterly report`) or with `providers=example`, and let
  agents select providers. Four tags carry a rule: an active provider
  tagged `github`, `confluence`, `jira` or `gitlab` is refused (400 on
  `query_template`) unless its query template restricts the scope (a
  repository or organisation, a space, a project, a group) or `config` is
  `{"swirl": {"scope_unrestricted": true}}`.
- For `RequestsGet`/`RequestsPost`, `results_per_query` above 10 only
  works when `query_mappings` has a `PAGE=` entry that tells SWIRL how
  the source pages, such as `PAGE=start=RESULT_INDEX` or
  `PAGE=page=PAGE_INDEX` (also `RESULT_ZERO_INDEX`, `PAGE_ZERO_INDEX`).
  Without it SWIRL uses the first response only.

## Step 3 - create it

Via the admin UI (`/admin/` → SearchProviders) or the API. Creating,
changing and deleting a provider through the API needs username and
password sign-in in both editions. On Enterprise an API token can read
the list (under `/api/swirl/`) but a token POST is refused with 403
"CSRF Failed"; on Community a token is not accepted on this endpoint at
all:

```bash
curl -s -u <username>:<password> -X POST http://localhost:8000/swirl/searchproviders/ \
  -H "Content-Type: application/json" \
  -d @provider.json
```

The answer is the saved provider with its `id` (HTTP 201); a refused one
answers 400 naming the field. `@provider.json` is read from the shell's
current directory. Never put a real password in a file or in the chat;
have the user run the command, or use the admin UI.

The answer repeats the whole provider, `credentials` and
`http_request_headers` included, and so does a GET by its owner or an
administrator's list. When a real key is in play, do not show that
output: add `-o /dev/null -w '%{http_code}\n'` to the curl, or print
only `id` and `name`. On Enterprise the answer may also carry a
`warning` when credentials are set on an inactive provider.

Create it as a superuser if others should use it: on 5.1 Enterprise a
provider saved by anyone else, staff accounts included, is stored private
to that user whatever `shared` the request sent, until a superuser sets
`shared` to true - so someone else's Step 4 test would not see it.

## Step 4 - test it (never skip)

```bash
curl -s "http://localhost:8000/api/swirl/search/?qs=<test-term>&providers=<provider-name-or-tag>" \
  -H "Authorization: Token <api-key>"
```

`qs=` returns the results in the same response. `providers=` takes ids,
exact names or tags, comma-separated.

From SWIRL 5.1, a `providers=` value that matches no active provider is
answered with HTTP 400 and a message naming the value - fix the name, id or
tag (or activate the provider) rather than reading it as "no results". If
only some of the values match, the search runs on those that did.

Confirm: results come back, titles/bodies/urls are populated (not raw JSON
blobs; `<em>` tags around matched words are SWIRL's highlighting), dates
parse, and relevancy scores look sane. The exact request SWIRL sent is in
the response at `info.<provider name>.query_to_provider`, next to `found`
and `retrieved`. If zero results, compare that request with what the
source expects, then check `logs/celery-search-worker.log` for the
source's actual response - the error is almost always visible there.

On an installation with the Semantic Cache, "Files - SWIRL Cache" is
part of every restricted search and may return cached copies of the same
documents; that is expected, not a leak from another source.

## Gotchas learned the hard way

- A provider that copies raw engine scores (e.g. Elasticsearch `_score`) can
  flood mixed searches - prefer SWIRL's normalized re-ranking unless the
  source is searched alone. Mapping a score field does not do this by
  itself; `config.swirl.high_relevancy` on the provider does, so leave it
  off for a provider used in mixed searches.
- SQL providers: the query string placement and date fields serialize
  differently per database - always test with a date-bearing row.
- SWIRL 5.1 Enterprise caps one query to one source at
  `SWIRL_MAX_RESULTS_PER_QUERY` results (default 100); a higher `results_per_query` gets the cap and a
  warning in the log.
- SWIRL 5.1 Enterprise: providers that use database, index, vector or file
  connectors, or that point at internal network addresses, run only when
  owned by a staff or superuser account. Providers saved by other users
  are private to them until a superuser shares them.
- Page size limits are source-side; if the source limits how far it
  pages, keep `results_per_query` within that.
