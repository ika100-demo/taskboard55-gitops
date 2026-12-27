---
plan_id: 001-persistent-tasks-in-postgres-with-a-web
spec: 001-persistent-tasks-in-postgres-with-a-web
feature: Tasks stored in Postgres, and a task board on the website to see and create them
gitops_app: ika100-demo/taskboard55-gitops
status: draft
repos:
  - id: taskboard55-gitops
    shape: system
    summary: Postgres database for the Task API and the website wired to the Task API
    acs: [AC-001.1, AC-001.4, AC-001.5, AC-001.8]
    order: before-merge
    gitops:
      - {resource: postgres, type: database}
      - {uses: postgres, component: taskboard55-api}
      - {env: {TASK_API_URL: 'http://taskboard55-api'}, component: taskboard55-web}
    depends_on: []
    done: false
  - id: taskboard55-api
    shape: service-python
    summary: Store tasks in Postgres
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.8]
    criteria:
      - "Given tasks \"A\" (due_date \"2027-04-30\") and \"B\" (no due date) created through POST /tasks, when the service is restarted against the same database (DATABASE_URL), then GET /tasks returns 200 with both tasks with the same id, title and due_date as before, in creation order (system AC-001.1, AC-001.8) (replaces AC-001.7)"
      - "Given tasks exist in the database and the service was restarted, when a client sends POST /tasks with {\"title\": \"C\"}, then the response is 201 and its id is greater than every id GET /tasks listed before (system AC-001.1)"
      - "Given the service runs against an empty database whose tasks table does not exist yet, when it starts and a client sends GET /tasks, then the service creates its schema itself and the response is 200 with [] (system AC-001.1)"
      - "Given the service stores tasks in the database, when a client sends POST /tasks with a valid, a missing, a blank, a 201-character title or a due_date that is not a YYYY-MM-DD calendar date, then the responses are 201 with id, title and due_date, or 422 in the standard detail body, exactly as the criteria AC-001.1 to AC-001.6 of spec 001 state, and a rejected request stores no row (system AC-001.2)"
      - "Given the service is running and its database is unreachable, when a client sends GET /tasks or POST /tasks with a valid body, then the response is 503 with the JSON body {\"detail\": \"Task storage unavailable\"} within 5 seconds, no task is stored, and GET /ready still answers 200 (system AC-001.3)"
      - "Given the database was unreachable and becomes reachable again, when a client sends GET /tasks and POST /tasks without the service having been restarted, then they answer 200 and 201 as usual (system AC-001.3)"
    arguments: |
      Connection from DATABASE_URL (PG* variables are also set by the system); no new public endpoint, /ready unchanged (spec A6).
    depends_on: []
    done: false
  - id: taskboard55-web
    shape: web-nextjs
    summary: Task board on the start page
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8]
    criteria:
      - "Given the Task API at TASK_API_URL answers GET /tasks with [{\"id\": 1, \"title\": \"A\", \"due_date\": \"2027-04-30\"}, {\"id\": 2, \"title\": \"B\", \"due_date\": null}], when a person without credentials opens the start page /, then it shows a task list with \"A\" then \"B\", \"A\" with the due date 2027-04-30 and \"B\" with none; when GET /tasks answers [], the page shows \"No tasks yet.\" instead of the list (system AC-001.4)"
      - "Given the start page, when a person enters the title \"Buy milk\", optionally picks a due date in the date input, and submits, then the website's server sends POST /tasks to TASK_API_URL with {\"title\": \"Buy milk\", \"due_date\": \"<YYYY-MM-DD>\" or null} and, on 201, \"Buy milk\" (with its due date when given) appears at the end of the list without a page reload and the form is cleared (system AC-001.5)"
      - "Given the start page, when a person submits an empty or whitespace-only title or one longer than 200 characters, then the page shows \"Enter a title of 1 to 200 characters.\" next to the title field, keeps what was typed, and sends no POST /tasks (system AC-001.6)"
      - "Given the Task API answers POST /tasks with 422, when a person submits the form, then the page shows \"Enter a title of 1 to 200 characters.\" next to the title field and keeps what was typed (system AC-001.6)"
      - "Given the Task API is unreachable, slower than 5 seconds, or answers GET /tasks with 503 or any status other than 200, when a person opens the start page, then the page loads with status 200 and shows \"Tasks could not be loaded. Try again later.\" in place of the list (system AC-001.7)"
      - "Given the Task API is unreachable, slower than 5 seconds, or answers POST /tasks with 503 or any status other than 201 and 422, when a person submits a valid form, then the page shows \"The task could not be saved. Try again later.\" and keeps what was typed (system AC-001.7)"
      - "Given a task the Task API lists, when the website is restarted and the start page is opened, then the page shows that task, because the list is fetched from GET /tasks on every request and never cached by the website (system AC-001.8)"
    arguments: |
      The browser talks only to the website (spec A3): the list is rendered on the server, the form posts through a server action or route handler; no CORS. TASK_API_URL is the in-cluster address of the Task API.
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard55-api
    overlay: dev
    apply_after: taskboard55-api
    note: the pin-dev workflow pins the API's main build; the database and DATABASE_URL are already in place from the system entry
  - service: taskboard55-web
    overlay: dev
    apply_after: taskboard55-web
    note: the pin-dev workflow pins the website's main build; TASK_API_URL is already set by the system entry
---

## Decomposition

Three repos, one per concern: the system repo declares the database and the wiring, the Task API swaps its in-memory store for Postgres behind an unchanged contract, and the website builds the board against that contract. No library is needed: the website shares no code with the Python API, only the HTTP contract below. The API and the website have no `depends_on`: the contract is fixed here, the website's tests stub the API, and the system entry lands first (`before-merge`), so both builds run in parallel. Both components already run in `dev` and are already exposed (`taskboard55-api`, `taskboard55-web`), so no `expose` operation is needed.

## taskboard55-gitops — Postgres database for the Task API and the website wired to the Task API

**Shape:** `system` · **Criteria:** AC-001.1, AC-001.4, AC-001.5, AC-001.8 · **Depends on:** []

Declares the `postgres` resource (type `database`, one in-cluster CloudNativePG cluster per environment, spec A1, no backup per the non-goals), lets `taskboard55-api` use it (the API gets `DATABASE_URL` and `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER` and the password variable from the Secret `taskboard55-postgres-app`), and sets `TASK_API_URL=http://taskboard55-api` on `taskboard55-web` (spec A3: the website's server calls the API inside the namespace). It owns the persistence part of AC-001.1 and AC-001.8 (a database outlives pod restarts) and the reachability part of AC-001.4 and AC-001.5. The current images ignore the new variables, so the entry is safe to apply before the component PRs merge.

## taskboard55-api — Store tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.8 · **Depends on:** []

Replaces the in-memory store with a Postgres table (identity `id`, `title`, nullable `due_date`, ordered by `id`), creates its schema at start-up or first use, keeps `POST /tasks` and `GET /tasks` byte-for-byte as in its spec 001 (AC-001.2 is a guard: its existing tests stay green), and maps an unreachable database to `503 {"detail": "Task storage unavailable"}` with reconnection on the next request (AC-001.3). Its spec 001 AC-001.7 (empty after restart) is superseded by the first criterion. `/ready` stays as it is (spec A6).

## taskboard55-web — Task board on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8 · **Depends on:** []

Builds the board on `/` (spec A4): server-rendered list from `GET /tasks`, a form with a title field and a date input (spec A5) that posts through the website's server to `POST /tasks` and appends the created task without a reload, the client-side title check, and the fixed English messages of spec A7. Due dates are shown as returned, `YYYY-MM-DD` (spec A8). No login of any kind (non-goal).

## Contract

Provider `taskboard55-api`, consumer `taskboard55-web` (server side only). The website reaches the API at `TASK_API_URL` (`http://taskboard55-api` in every environment). No authentication, no CORS. All bodies are JSON (`Content-Type: application/json`).

Task object: `{"id": <integer, assigned by the API, increasing>, "title": <string>, "due_date": <"YYYY-MM-DD" string or null>}`.

| Call | Request | Success | Other answers |
|---|---|---|---|
| `GET /tasks` | none | `200`, JSON array of task objects in creation order (ascending `id`), `[]` when there are none | `503` `{"detail": "Task storage unavailable"}` when the database is unreachable |
| `POST /tasks` | `{"title": <string>, "due_date": <"YYYY-MM-DD" or null, optional>}`; unknown fields are ignored | `201`, the created task object | `422` validation error (see Errors); `503` `{"detail": "Task storage unavailable"}`, nothing stored |

Unchanged from the Task API's spec 001; the only addition is the `503` answer. `GET /health` and `GET /ready` keep their behaviour. No events.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard55-api
    consumers: [taskboard55-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard55-api
    consumers: [taskboard55-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard55-api
    consumers: [taskboard55-web]
```

Prose rules: a title must contain at least one non-whitespace character (the API answers `422` with `type` `value_error`; the website checks `title.trim() !== ""` before sending) and is stored as sent, not trimmed. `due_date` is a calendar date in `YYYY-MM-DD` form or `null`; the website sends the value of its date input (always that form) or `null` when the input is empty, and the API answers `422` otherwise. Past dates are accepted.

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "The task could not be saved. Try again later."}
  shown: {taskboard55-web: fixed}
```

The website never shows the API's `msg` text: on `422` from `POST /tasks` it shows its own fixed message "Enter a title of 1 to 200 characters." next to the title field and keeps the input. `503` from either call, any status the contract does not list (including other `4xx` and `5xx`), a body that is not the expected JSON, a connection error or a timeout is treated as unavailable: for `GET /tasks` the page shows "Tasks could not be loaded. Try again later." in place of the list, for `POST /tasks` it shows "The task could not be saved. Try again later." and keeps the input. The website's start page itself still answers `200` in these cases.

### Timeouts

- Website to `GET /tasks`: 5 seconds overall; on timeout or connection error the page renders with "Tasks could not be loaded. Try again later." No retry within the request.
- Website to `POST /tasks`: 5 seconds overall; on timeout or connection error "The task could not be saved. Try again later." No automatic retry (a retry could create a duplicate task); the person submits again.
- Task API to Postgres: connect timeout 3 seconds and statement timeout 3 seconds, so the API answers `503` within the website's 5 seconds when the database is down or slow; each request tries a fresh connection from the pool, so the API recovers without a restart once the database is back.

## System repo PR

The system entry (`/resource:add postgres` with type database, `uses: [postgres]` on `taskboard55-api`, `env.TASK_API_URL` on `taskboard55-web`) lands before either component PR merges; after Argo reconciles, verify in `dev` that the CloudNativePG cluster `taskboard55-postgres` is healthy, the Secret `taskboard55-postgres-app` exists, and both Deployments rolled out with the new variables. Each component's merge to main is pinned in `dev` by the pin-dev workflow. After both pins: `GET /tasks` on the API answers `200`, the website's start page lists the tasks, a task created on the website survives `kubectl rollout restart` of both Deployments (AC-001.8), and scaling the database to zero makes the API answer `503` and the website show its two unavailable messages.
