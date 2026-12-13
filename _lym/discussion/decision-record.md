## Goal

```markdown
## Aim

Find out what an interactive HTML view of a lym hub should hold, and write a report with a clear, prioritized list of it.
The list is the input for a later sampler run that draws static SVG sketches of the views; this task builds no GUI.

## What exists

- `internal/boardengine/viewer.go` embeds `board.html` and writes `board-data.js` per render.
- `internal/boardserve` is a loopback HTTP server with a token, serving `/`, `/api/board` (long poll), `/api/write` and `/file/`.
- Cost data: each archive tag holds `_lym/usage/run.json` and `session-*.json` with row, role, model, tokens, `cost_usd`, start and end.
  `lym report cost` gives only recipe and profile cells.
- Run state: the run's status, rows, halts, forwards and the dobby's run-watch lines.

## What the report covers

1. What an operator of a hub needs to see and do, grouped by view, such as overview, board, runs in flight, cost and timing.
   Each item says what it shows, where lym holds the data today, and whether it needs new data.
2. Which items should be interactive (filter, drill-down, sort, a write such as release or queue move) and which can stay static.
3. A clear list ordered by value, each item marked must, should or later.
4. What comparable tools show (CI dashboards, agent orchestration UIs, cost dashboards), only where it informs the list.

Backend and frontend stack are out of scope; the GUI's backend is lym's Go server.

## Bounds

The writer reads lym's code and docs and may search the web.
It runs no lym run, trial or test, and commits the report under `docs/research/`.
```

## Scope

## Decisions

### Added after Discussion (operator, 2026-12-13): GUI stack is decided

Decision: The GUI is part of lym, served by lym's Go server, built with Go templates, htmx and SVG charts drawn in Go, with no hand-written JavaScript, no TypeScript and no Node. The report does not weigh the stack; it marks each item the stack makes hard.

Rationale: Operator, 2026-12-13: avoid Node and hand-written JS; the GUI reads lym's own data, so it lives in lym rather than a separate repository.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
