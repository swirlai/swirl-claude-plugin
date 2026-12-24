---
name: connector
description: |
  Develop a custom SWIRL connector when no built-in connector fits the
  source - subclassing patterns, federation lifecycle, and testing.
  /swirl:connector [source description]
user_invocable: true
---

# Custom Connector Development

Before writing code, challenge the premise: most sources are covered by
`RequestsGet`/`RequestsPost` with mappings (see `/swirl:provider`). Write a
connector only when the source needs custom request construction, a
non-HTTP protocol, multi-step auth, or response handling that mappings
can't express.

This is source-level work: it needs a checkout of SWIRL that you run or
build an image from, not a stock Docker installation. After adding the
files, apply the migration and restart SWIRL - the web process and the
workers both load the connector list at start.

## Architecture

Connectors live in `swirl/connectors/`. Every connector subclasses the base
`Connector` class (`swirl/connectors/connector.py`). For each provider in
each search, a Celery task calls `federate(session)` on it, which runs, in
order:

1. `process_query()` - runs the provider's query processors; the result is
   in `self.query_string_to_provider`.
2. `construct_query()` - build the request; store it in
   `self.query_to_provider`.
3. `validate_query(session=None)` - return False to stop (a blank query
   fails by default).
4. `execute_search(session=None)` - call the source; store the raw answer
   in `self.response` and set `self.found` and `self.retrieved`.
5. `normalize_response()` - turn `self.response` into a list of dicts in
   `self.results`, one per result. Source field names are fine.
6. `process_results(session=None)` - runs the provider's
   `result_processors`. `MappingResultProcessor` applies the provider's
   `result_mappings` to produce SWIRL's fields (`title`, `body`, `url`,
   `date_published`, `author`); keys with those names are copied as they
   are and everything else lands in `payload`.
7. `save_results()` - writes the Result row.

A new connector normally overrides only `execute_search()` and
`normalize_response()`, and `construct_query()` when the request is not a
plain string. Keep the `session=None` arguments: the base class passes
them. Leave `self.status` alone on success; after steps 4 and 5 it must
still be `FEDERATING` or `READY`, or the step counts as failed. If you
override `__init__`, keep the base signature and pass everything to
`super().__init__`.

The base class handles the step order, timing, status, messages and saving
the Result. Retries, timeouts, paging, auth headers and `query_template`
binding are in the `Requests` family, so an HTTP source should subclass
`RequestsGet`/`RequestsPost` (or `Requests`) rather than the root class. A
connector built on the root class must bring its own timeouts.

SQL sources: subclass `DBConnector` (`swirl/connectors/db_connector.py`)
and override only `execute_search()`. `DBConnector.construct_query()`
already cleans the search term, binds it into the provider's
`query_template`, adds the limit from `results_per_query` and builds a
count query; `fetch_sql_rows(connection)` runs both, and its
`normalize_response()` turns rows into dicts. In Enterprise,
`postgresql.py` is the pattern to copy: parse the connection string,
connect with a connect timeout and a statement timeout, wrap the
connection in `with closing(connection)`, call
`self.fetch_sql_rows(connection)`. (In Community the PostgreSQL connector
ships switched off and is not a good pattern; read `sqlite3.py` there.)

## Rules

- **Never build SQL from the raw search term yourself.** Inside a
  `DBConnector` subclass, leave query building to the base class, which
  sanitises the term before binding it into the template. If your source
  is not driven by a `query_template`, pass values as driver parameters.
- Respect `results_per_query`; never fetch unbounded result sets. In
  Enterprise call `self._get_results_per_query()`, which applies the
  provider setting and the `SWIRL_MAX_RESULTS_PER_QUERY` ceiling; in
  Community read `self.provider.results_per_query`.
- Errors: call `self.error('<what failed>: <the source's message>')` and
  return. It masks credential values, logs the error, puts the message on
  the Result and marks the provider as failed for this search; it never
  raises, and `federate()` catches anything you let through, so one dead
  source cannot fail the federated search. **Do not report an outage as
  zero results** - the source would look searched and empty. For a
  genuine empty answer set `self.found = 0`, `self.retrieved = 0` and
  `self.status = 'READY'`.
- Credentials come from the SearchProvider, never from code, and are never
  logged: the `credentials` field for HTTP sources (the `Requests` family
  already understands `bearer=`, `X-Api-Key=`, HTTP basic/digest and
  `key=value`), the connection string in `url` for the SQL connectors, and
  the searching user's own token through the provider's `authenticator`
  for OAuth sources.

## Registering it

1. Import the class in `swirl/connectors/__init__.py`.
2. Enterprise: add the class name to `_CONNECTOR_ALLOWLIST` in the same
   file. A name that is not in the set is refused at run time, with
   "rejected unknown connector" in the log.
3. Add `('<ClassName>', '<label>')` to `CONNECTOR_CHOICES` on
   `SearchProvider` in `swirl/models.py`, then run
   `python manage.py makemigrations swirl` and `python manage.py migrate`:
   a changed choices list produces a migration.
4. Enterprise 5.1 and later: decide who may use it - next section.

## Who may run it (Enterprise 5.1 and later)

- The base `Connector` has `runs_for_any_owner = False`: a connector built
  on it, or on `DBConnector`, runs only in a SearchProvider owned by a
  staff or superuser account. For anyone else the provider stops with
  status `ERR_CONNECTOR_NOT_ALLOWED`. Keep it that way for anything that
  opens a database, an index, a vector store or a file from the server's
  network.
- The `Requests` family sets it to True. If your connector only talks HTTP
  to a service and ordinary users should be able to use it, keep
  `runs_for_any_owner = True` and also add its name to
  `CONNECTORS_FOR_ANY_OWNER` in `swirl/provider_trust.py`: saving a
  provider is checked by name, running it by class, and a shipped test
  requires the two to agree.
- Send HTTP through the `Requests` family's own request method, not a
  direct `requests.get()` or an SDK call. That is where timeouts, retries
  and the outbound check are applied: internal addresses are allowed only
  for an administrator's provider, and redirects are held to the same
  rule. A direct call skips the check.
- Create the test SearchProvider with a staff or superuser account unless
  you have done the above; otherwise the save is refused or the provider
  reports an error instead of results.

## Testing

1. Unit-test `normalize_response()` with a captured real response: the
   empty case, the error case and a full page. The constructor loads the
   SearchProvider and Search rows, so either mark the test
   `@pytest.mark.django_db` and create both, or replace `SearchProvider`
   and `Search` in `swirl.connectors.connector` with stand-ins via
   `monkeypatch` (Enterprise: see `swirl/tests/test_db_connector.py`).
   Put the file in `swirl/tests/` and run
   `pytest swirl/tests/test_<name>.py`.
2. Create a SearchProvider using the new connector and run a live query:
   ```bash
   curl -s "http://localhost:8000/api/swirl/search/?qs=<test-term>&providers=<name>" \
     -H "Authorization: Token <api-key>"
   ```
3. Read the `messages` block of the search response first: a connector
   error appears there. For the stack trace, watch
   `logs/celery-search-worker.log` (Enterprise: the worker that serves the
   `search` queue) or `logs/celery-worker.log` (Community), or that
   worker's container log.
4. Mixed-search test: run the new provider alongside 2–3 others and confirm
   its results rank sensibly (normalized scores, not raw engine scores).

A connector is done when a federated search including it returns correctly
mapped, sensibly ranked results and a source outage shows as a failed
source, not as an empty one.
