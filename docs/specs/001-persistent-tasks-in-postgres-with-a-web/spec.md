---
spec_id: 001-persistent-tasks-in-postgres-with-a-web
title: Persistent tasks in Postgres with a web task board
status: done
priority: P1
shape: system
docs: needed
---

# 001 — Persistent tasks in Postgres with a web task board

## Problem

The Task API keeps tasks in its memory. Every restart or new deployment loses them, and two replicas would each show a different board. The only way to use the board is to call the API directly, because the freshly created website has no features yet. People who want to note a task and find it again later have no usable board today. This spec keeps tasks in a Postgres database and gives the website a task board where people can see and create tasks.

## Stories

As a person using the task board, I want the tasks I created to still be there after the system was restarted or redeployed, so that I can rely on the board as my record of what needs doing.
**Repos:** taskboard55-api, taskboard55-gitops

As a person using the task board, I want to open the website and see all tasks with their due dates, so that I know what is open without calling an API.
**Repos:** taskboard55-web, taskboard55-api, taskboard55-gitops

As a person using the task board, I want to create a task with a title and an optional due date in the website, so that I can record work without a technical tool.
**Repos:** taskboard55-web, taskboard55-api, taskboard55-gitops

As an API client, I want the task endpoints to behave as before, so that existing clients keep working after the storage change.
**Repos:** taskboard55-api

## Acceptance criteria

- **AC-001.1** Given tasks "A" and "B" created through `POST /tasks` of the Task API, when every instance of the Task API is restarted (or a new version is deployed), then `GET /tasks` returns both tasks with the same `id`, `title` and `due_date` as before, in creation order, and a task created afterwards gets an `id` greater than every existing `id`.
- **AC-001.2** Given the system with its database, when a client uses `POST /tasks` and `GET /tasks`, then the request and response contract of the Task API's spec 001 is kept unchanged: paths, the fields `id`, `title`, `due_date`, the status codes `201`, `200` and `422`, the title rule (1 to 200 characters, at least one non-whitespace character) and the `YYYY-MM-DD` due date rule. (guard)
- **AC-001.3** Given the Task API is running and its database is unreachable, when a client sends `GET /tasks` or `POST /tasks`, then the response is `503` with a JSON body holding `detail` `"Task storage unavailable"`, no task is created, and once the database is reachable again the same requests succeed without restarting the Task API.
- **AC-001.4** Given tasks "A" (due `2027-04-30`) and "B" (no due date) exist, when a person opens the website's start page without logging in or sending any credentials, then the page shows a task list with "A" and "B" in creation order, "A" with its due date shown as `2027-04-30` and "B" with no due date; given no tasks exist, the page shows the text "No tasks yet." instead of the list.
- **AC-001.5** Given a person on the website's start page who has not logged in or sent any credentials, when they enter the title "Buy milk", optionally a due date, and submit the form, then the page shows "Buy milk" (with its due date when given) at the end of the task list without the person reloading the page, the form is cleared, and `GET /tasks` of the Task API lists the new task.
- **AC-001.6** Given a person on the website's start page, when they submit the form with an empty or whitespace-only title or a title longer than 200 characters, then the page shows the message "Enter a title of 1 to 200 characters." next to the title field, keeps what they typed, and no task is created.
- **AC-001.7** Given the Task API (or its database) is unavailable, when a person opens the website's start page, then the page still loads and shows the message "Tasks could not be loaded. Try again later." in place of the list; when they submit the form in that state, the page shows "The task could not be saved. Try again later." and keeps what they typed.
- **AC-001.8** Given a task created through the website, when the website and the Task API are restarted, then the website's start page still shows that task.

## Non-goals

- Editing, completing, deleting or reordering tasks, in the API or the website.
- Users, login, ownership of tasks or per-person boards.
- Authentication of any kind: anyone who reaches the website or the Task API may see and create tasks, as before.
- Filtering, searching, sorting other than by creation, and paging of the list.
- Live updates of the board when someone else creates a task (a reload shows them).
- Moving the tasks held in memory at the time of the switch into the database.
- Database backups and restore (can be turned on later in the system configuration).

## Assumptions

- **A1** The database is one Postgres database owned by the system, run in the cluster in every environment the Task API runs in; no paid or external database service (other option: a managed cloud database; affects AC-001.1, AC-001.3, AC-001.8).
- **A2** Tasks held in memory when the new version is deployed are not carried over; the board starts empty in the database, as it already does after every restart today (other option: a one-off copy of the in-memory tasks; affects AC-001.1).
- **A3** The website reaches the Task API from its own server inside the system, so the browser talks only to the website and the API contract needs no cross-origin setup (other option: the browser calls the Task API's public address directly; affects AC-001.4, AC-001.5, AC-001.7).
- **A4** The board is the website's start page; there is no separate route for it (other option: a `/tasks` page; affects AC-001.4 to AC-001.8).
- **A5** The website checks the title rule before sending, with the same limits as the API, and the due date is chosen with a date input so that only valid calendar dates can be sent (other option: rely on the API's `422` alone; affects AC-001.6).
- **A6** A database outage answers `503` with `{"detail": "Task storage unavailable"}`; the Task API's `/ready` keeps its present behaviour (other option: `/ready` reports not ready while the database is down, which takes the API out of rotation; affects AC-001.3).
- **A7** Message wording on the website is English and as written in AC-001.4, AC-001.6 and AC-001.7 (other option: other wording; affects those criteria).
- **A8** Due dates are shown as stored, in `YYYY-MM-DD` form, without time zone conversion (other option: a localised date format; affects AC-001.4, AC-001.5).

## Notes for the architect

- The Task API's spec 001 has an active criterion AC-001.7 ("after a restart `GET /tasks` returns `[]`"), which AC-001.1 here reverses; the API's component spec derived from the plan must supersede it.
- The Task API reads its database connection from the environment; the system configuration declares the Postgres resource and lets the Task API use it, and wires the website to the Task API by its in-namespace name.

## Open questions

- ~~Who may see and create tasks, now that tasks are stored permanently and the website is exposed without login? The earlier answer (anyone who reaches the API, no authentication) was given for the in-memory first version only. (suggested: anyone who reaches the website or the API, no authentication, as before; affects AC-001.4, AC-001.5 or a new criterion)~~ Answered 2026-12-27: anyone who reaches the website or the Task API, no authentication, as before; folded into AC-001.4, AC-001.5 and a non-goal.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-27 created
- 2026-12-27 priority P1 proposed: P1: normal bug or feature
- 2026-12-27 amended: access question answered (anyone, no authentication); AC-001.4 and AC-001.5 clarified, non-goal added
- 2026-12-27 approved
- 2026-12-27 building
- 2026-12-27 done
