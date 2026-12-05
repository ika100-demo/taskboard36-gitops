---
spec_id: 001-persistent-tasks-in-postgres-and-task
title: Persistent tasks in Postgres and task list in the web UI
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres and task list in the web UI

## Problem

The Task API keeps tasks in memory only: every restart or redeploy of the API loses all tasks, and two running instances would each hold a different list. Nobody can rely on the taskboard to remember anything. The web UI exists but shows no tasks, so the only way to see or add tasks today is to call the API by hand. This feature keeps tasks in a Postgres database so they survive restarts, and gives people a page in the web UI to see the task list and add tasks.

## Stories

As a taskboard user, I want the tasks I created to still be there after the system restarts or is redeployed, so that I can rely on the taskboard as my record of what needs doing.
**Repos:** taskboard36-api

As a taskboard user, I want to open the web UI and see all tasks with their due dates, so that I know what is open without calling the API by hand.
**Repos:** taskboard36-web, taskboard36-api

As a taskboard user, I want to add a task with a title and an optional due date in the web UI, so that I can record work without tools other than a browser.
**Repos:** taskboard36-web, taskboard36-api

## Acceptance criteria

- **AC-001.1** Given tasks were created through `POST /tasks`, when every instance of the Task API is restarted or redeployed, then `GET /tasks` returns `200` with the same tasks, in the same order, each with the same `id`, `title` and `due_date` the create response returned.
- **AC-001.2** Given the Task API runs with 2 instances, when a task is created through one instance, then a following `GET /tasks` lists that task whichever instance answers.
- **AC-001.3** Given tasks A and then B exist, when a person opens the web UI's start page, then it shows a task list with A before B, each entry showing the task's title and its due date as `YYYY-MM-DD`, or the text `No due date` when it has none.
- **AC-001.4** Given no task exists, when a person opens the web UI's start page, then it shows the text `No tasks yet` instead of a list, together with the form to add a task.
- **AC-001.5** Given the start page is open, when a person enters the title `Buy milk`, picks the due date 2026-12-24 (or leaves the date empty) and submits the add-task form, then the new task appears as the last entry of the list without a manual page reload, the form is cleared, and `GET /tasks` on the Task API lists the task with the same title and due date (`null` when left empty).
- **AC-001.6** Given the start page is open, when a person submits the add-task form with a title that is empty, only whitespace, or longer than 200 characters, then the page shows the message `Enter a title of 1 to 200 characters` at the title field, keeps the entered values, and no task is created.
- **AC-001.7** Given the Task API cannot reach its database, when a client sends `GET /tasks` or `POST /tasks`, then the response is `503` with an error body, no task is created, and `/ready` answers with a non-`200` status until the database is reachable again; once it is, the tasks created before the outage are listed again.
- **AC-001.8** Given the Task API is unreachable or answers with an error, when a person opens the start page or submits the add-task form, then the page shows the message `Tasks could not be loaded. Please try again later.` (on load) or `The task could not be saved. Please try again.` (on submit, with the entered values kept) instead of failing with a blank or error page.

## Non-goals

- Editing, completing or deleting tasks, in the API or in the web UI.
- Filtering, sorting options, search or pagination of the list.
- Users, login, ownership or per-user task lists; anyone who can reach the web UI or the API may see and create tasks, as the Task API already allows today.
- Moving tasks that exist only in the memory of the running Task API into the database; they are lost once at the switch, as they are on every restart today.
- Backups and restore of the task database (a separate decision).
- Changes to the Task API's existing request and response contract beyond the `503` answer of AC-001.7.

## Assumptions

- **A1** The Task API keeps its existing contract unchanged: `POST /tasks` and `GET /tasks`, fields `id`, `title`, `due_date`, validation answered with `422`, list in creation order, oldest first (other option: extend the contract, e.g. `created_at`; affects AC-001.1, AC-001.3, AC-001.5).
- **A2** The task list and the add-task form live together on the web UI's start page (other option: a separate `/tasks` page; affects AC-001.3 to AC-001.6, AC-001.8).
- **A3** The web UI shows due dates as `YYYY-MM-DD` and a missing one as `No due date` (other option: a localized date format; affects AC-001.3).
- **A4** The web UI checks the title rules (1 to 200 characters, not only whitespace) before sending, using the same rules as the API's `422` validation, and shows one fixed message (other option: show the API's error text; affects AC-001.6).
- **A5** A database outage answers `503` with an error body on the task endpoints and makes `/ready` fail, so traffic is held back until the database is back (other option: `500`, or keep `/ready` green; affects AC-001.7).
- **A6** The list in the web UI shows all tasks, with no cap (other option: show the newest 100 only; affects AC-001.3).
- **A7** The web UI's wording is English, with the fixed texts given in the criteria (other option: other wording or language; affects AC-001.4, AC-001.6, AC-001.8).
- **A8** The database is one Postgres resource of the system, used only by the Task API, in every environment the system runs in (other option: a database per component; affects AC-001.1, AC-001.2, AC-001.7).

## Notes for the architect

- The web UI stays a client of the Task API; the API remains the only component that reads or writes tasks and the only one wired to the database.
- AC-001.1 and AC-001.2 change the API component's own spec `001-create-and-list-in-memory-tasks`: its AC-001.7 (restart empties the list) and the non-goal "persistent storage" must be superseded in the API repo's component spec derived from this plan.

## Open questions

None.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-05 created
- 2026-12-05 priority P1 proposed: P1: normal bug or feature
- 2026-12-05 approved
- 2026-12-05 building
- 2026-12-05 done
