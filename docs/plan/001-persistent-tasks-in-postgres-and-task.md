---
plan_id: 001-persistent-tasks-in-postgres-and-task
spec: 001-persistent-tasks-in-postgres-and-task
feature: Persistent tasks in Postgres and task list in the web UI
gitops_app: ika100-demo/taskboard36-gitops
status: draft
repos:
  - id: taskboard36-gitops
    shape: gitops-app
    summary: Postgres for the Task API, two API instances in dev and the web wired to the API
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.5, AC-001.7]
    order: before-merge
    gitops:
      - {resource: postgres}
      - {uses: postgres, component: taskboard36-api}
      - {replicas: 2, component: taskboard36-api, instance: dev}
      - {env: {TASK_API_URL: 'http://taskboard36-api:8080'}, component: taskboard36-web}
    depends_on: []
    done: false
  - id: taskboard36-api
    shape: service-python
    summary: Keep tasks in Postgres
    acs: [AC-001.1, AC-001.2, AC-001.7]
    criteria:
      - "Given tasks were created through `POST /tasks`, when the service is stopped and started again against the same database (`DATABASE_URL`), then `GET /tasks` returns `200` with the same tasks in creation order, oldest first, each with the `id`, `title` and `due_date` its create response returned (system AC-001.1) (replaces AC-001.7)"
      - "Given the service starts against a database without the task table, when it becomes ready, then it has created the table itself, and while the database holds no task `GET /tasks` returns `200` with `[]` (system AC-001.1) (replaces AC-001.4)"
      - "Given two instances of the service use the same database, when a task is created through `POST /tasks` on one instance, then a following `GET /tasks` on the other instance lists it with the same `id`, `title` and `due_date` (system AC-001.2)"
      - "Given the database is unreachable, when a client sends `GET /tasks` or a valid `POST /tasks`, then the response is `503` with the JSON body `{\"detail\": \"Task storage is unavailable\"}` within 5 seconds, and no task is created (system AC-001.7)"
      - "Given the database is unreachable, when `/ready` is called, then it answers `503` while `/health` still answers `200`; once the database is reachable again, `/ready` answers `200` and `GET /tasks` lists the tasks created before the outage (system AC-001.7)"
    arguments: |
      The system spec supersedes the non-goal "Persistent storage" of spec 001-create-and-list-in-memory-tasks: drop it
      from the new spec's non-goals. The request and response contract of POST /tasks and GET /tasks is unchanged except
      the 503 and the rule ids of the 422 named in the plan's contract (title gets an explicit min_length 1 so an empty
      title reports `string_too_short`). Config from DATABASE_URL / PG* injected by the postgres resource.
    depends_on: []
    done: false
  - id: taskboard36-web
    shape: web-nextjs
    summary: Task list and add-task form on the start page
    acs: [AC-001.3, AC-001.4, AC-001.5, AC-001.6, AC-001.8]
    criteria:
      - "Given the Task API at `TASK_API_URL` lists task A (due_date `2026-12-24`) and then task B (due_date `null`), when a person opens the start page `/`, then it shows a task list with A before B, A showing its title and `2026-12-24`, B its title and `No due date` (system AC-001.3)"
      - "Given the Task API answers `GET /tasks` with `200` and `[]`, when a person opens `/`, then the page shows the text `No tasks yet` and no list, together with the add-task form (system AC-001.4)"
      - "Given `/` is open, when a person enters the title `Buy milk`, picks the due date 2026-12-24 (or leaves it empty) and submits the form, then the Task API receives `POST /tasks` with `{\"title\": \"Buy milk\", \"due_date\": \"2026-12-24\"}` (`\"due_date\": null` when empty), and on its `201` the new task appears as the last list entry without a page reload and the form is cleared (system AC-001.5)"
      - "Given `/` is open, when a person submits a title that is missing, empty, only whitespace or longer than 200 characters, then the page shows `Enter a title of 1 to 200 characters` at the title field, keeps the entered values and sends no request to the Task API (system AC-001.6)"
      - "Given the Task API answers `POST /tasks` with `422` and a `detail` entry whose `loc` ends in `title`, when the form is submitted, then that entry's `msg` shows at the title field and the entered values are kept (system AC-001.6)"
      - "Given the Task API is unreachable, does not answer within 5 seconds, or answers `GET /tasks` with any status but `200`, when a person opens `/`, then the page shows `Tasks could not be loaded. Please try again later.` and no blank or error page (system AC-001.8)"
      - "Given the Task API is unreachable, does not answer within 5 seconds, or answers `POST /tasks` with any status but `201` or `422` (such as `503`), when the form is submitted, then the page shows `The task could not be saved. Please try again.` and keeps the entered values (system AC-001.8)"
    arguments: |
      Template-only repo: the start page replaces the template's landing content. The Task API is called from the
      web's server side only (server component, server action or route handler), with its base URL from the env var
      TASK_API_URL (server-only, never NEXT_PUBLIC_; document it in docs/env-vars.md); the browser never calls the API.
    depends_on: []
    done: false
gitops_pin: []
---

## taskboard36-gitops — Postgres for the Task API, two API instances in dev and the web wired to the API

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.5, AC-001.7 · **Depends on:** []

The system declares no database yet. The entry adds the one `postgres` resource (A8: one database of the system, used only by the Task API) and lets `taskboard36-api` use it, which injects `DATABASE_URL` and the `PG*` variables; that is the storage AC-001.1 and AC-001.7 rest on. AC-001.2 states two instances: the API's dev instance runs with `replicas: 2`, so the deployed system shows a task created on one pod listed by the other (dev is the only instance the system runs today; staging and prod have no instances). The web reaches the API only in-cluster, so `TASK_API_URL` is set to the API's Service `http://taskboard36-api:8080`, which the start page (AC-001.3) and the form (AC-001.5) need. The entry applies before the component PRs merge, so the API's new image finds its database on first start.

## taskboard36-api — Keep tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.7 · **Depends on:** []

The API replaces its in-memory `TaskStore` with a Postgres-backed store (connection from `DATABASE_URL`), creates its table on start, keeps creation order (a stored insertion order, not returned), answers `503` on the task endpoints when the database is unreachable and makes `/ready` check the database. Its component spec `001-create-and-list-in-memory-tasks` has two criteria that persistence contradicts: AC-001.7 (restart empties the list) and AC-001.4 (empty list "since the service started"); the new spec replaces both. AC-001.1 to AC-001.3, AC-001.5 and AC-001.6 of that spec stay as they are.

## taskboard36-web — Task list and add-task form on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.3, AC-001.4, AC-001.5, AC-001.6, AC-001.8 · **Depends on:** []

The web is a client of the Task API and nothing else (spec notes). The start page loads the list server-side, renders it or `No tasks yet`, and holds the add-task form (A2), which checks the title before sending (A4) and appends the created task without a reload. No `depends_on`: the contract below is complete, so the web builds and tests against it with a stubbed API, in parallel with the API.

One decomposition: two component repos plus the gitops entry. No shared library, because the only shared things are three title rules and the error format, which the contract carries.

## Contract

Base URL of the Task API inside the cluster: `http://taskboard36-api:8080` (the web reads it from `TASK_API_URL`). All bodies are JSON (`Content-Type: application/json`). No authentication (non-goal of the spec).

### `GET /tasks`

- `200` with a JSON array of tasks in creation order, oldest first, complete (no paging, no cap). Each task: `{"id": "<uuid string>", "title": "<string>", "due_date": "YYYY-MM-DD" | null}`. No other fields.
- `503` with `{"detail": "Task storage is unavailable"}` when the database cannot be reached.

### `POST /tasks`

- Request: `{"title": "<string>", "due_date": "YYYY-MM-DD" | null}`. `due_date` may be omitted or `null`; the web always sends it, `null` when the date field is empty.
- `201` with the created task (same shape as a list element); it is the last element of a following `GET /tasks`.
- `422` validation error, FastAPI's standard body (see Errors).
- `503` with `{"detail": "Task storage is unavailable"}` when the database cannot be reached; nothing is stored.

### `GET /ready`, `GET /health`

- `/health`: `200` while the process runs, independent of the database.
- `/ready`: `200` `{"status": "ready"}` when a `SELECT 1` on the database succeeds within 1 second, else `503`. Kubernetes keeps a non-ready pod out of the Service.

### Rules

```yaml
rules:
  - id: missing
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    provider: taskboard36-api
    consumers: [taskboard36-web]
  - id: string_too_short
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    provider: taskboard36-api
    consumers: [taskboard36-web]
  - id: string_too_long
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    provider: taskboard36-api
    consumers: [taskboard36-web]
```

The rule ids are the pydantic error `type` the API reports for each violation, because the error body's `rule` key is `type`.

Rules no tool checks:

- `title` must hold at least one non-whitespace character; a whitespace-only title is rejected with `422`, `type` `value_error`, `loc` ending in `title`. The web rejects it before sending, with the same message as the length rules.
- `title` is stored exactly as sent (no trimming).
- `due_date` is a calendar date `YYYY-MM-DD` or `null`; anything else is `422` with `loc` ending in `due_date`. The web sends only what its date input yields (`YYYY-MM-DD`) or `null`.
- The web shows `Enter a title of 1 to 200 characters` at the title field for every title it rejects before sending.

### Errors

```yaml
errors:
  status: 422
  body:
    list: detail
    field: loc
    rule: type
    message: msg
  unlisted:
    message: "The task could not be saved. Please try again."
```

A `422` body is `{"detail": [{"type": "<rule id>", "loc": ["body", "<field>"], "msg": "<text>", "input": ...}]}`. `loc` is a path; the field is its last element (a consumer also accepts `loc` given as the plain field name). When the API does answer `422` on submit, the web shows the `msg` of each entry at the field its `loc` names and keeps the entered values.

The `503` body is a single object `{"detail": "Task storage is unavailable"}`; its text is not shown.

Responses the contract does not list (any other status, a body that is not JSON, a connection error or a timeout): on `POST /tasks` the web shows the form message `The task could not be saved. Please try again.` and keeps the entered values; `503` is treated the same way. On `GET /tasks` (page load) any answer but `200` with an array shows `Tasks could not be loaded. Please try again later.` in place of the list, and the add-task form stays usable.

### Timeouts

- web to API `GET /tasks`: 5 seconds total; no retry. On timeout or a refused connection the start page shows `Tasks could not be loaded. Please try again later.` and still renders (status `200`, no error page).
- web to API `POST /tasks`: 5 seconds total; never retried automatically (a retry could create the task twice). On timeout or refusal the form shows `The task could not be saved. Please try again.` and keeps the values; the person may submit again.
- API to Postgres: connect timeout 3 seconds, statement timeout 2 seconds, so a task request answers `503` within 5 seconds when the database is down or slow. The API does not exit when the database is down; it keeps answering `/health` with `200` and `/ready` with `503`, and serves again once a connection succeeds (the pool reconnects; no restart needed).
- API `/ready` database check: 1 second.

## gitops-app PR

The entry applies before the component PRs merge: `postgres` resource, `uses: postgres` on `taskboard36-api`, `replicas: 2` on the API's dev instance and `TASK_API_URL` on `taskboard36-web`. No pins: the system runs only a dev instance, which follows each component's main build; there is no staging or prod instance to pin yet.

After Argo reconciles dev, verify: the postgres resource is healthy and the API pods carry `DATABASE_URL`; two API pods are ready; `taskboard36-web` has `TASK_API_URL=http://taskboard36-api:8080`. After both components deploy: create a task on `http://taskboard36-web.taskboard36-dev.localhost/`, see it listed, restart the API deployment, and see it still listed (AC-001.1, AC-001.3, AC-001.5).
