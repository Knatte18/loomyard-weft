# Report what an interactive hub view should hold

Adds `docs/research/gui-contents-research.md`, a study of what an interactive HTML view of a hub should show and let the operator do,
and lists it in `docs/research/README.md` under the board topic, at `status: open`.
No code changes.

## What the report says

- The operator's largest gap is not the board, which `board.html` already shows, but an attention inbox:
  halts whose `stopclass` verdict goes to the operator, open parent-review asks, dobby notices,
  pull requests waiting on the operator's word, and sessions in state `asking`.
  Every fact it needs already exists in run status records and machine-local files; only a reader is missing.
- It groups 35 items into views (header, inbox, runs in flight, board, beams, cost, timing, gate, sessions, history, settings).
  Each item names its data source, whether it needs new data, and whether it is interactive.
- The ordered list marks the inbox, run list, row strip, run detail, header and the ported board as must.
  None of the must items needs new data.
  Cost, timing, gate and session views are should or later.
- The header should show the Claude accounts' five-hour and seven-day usage windows.
  The reason: `cost_usd` is priced at API list prices, while those windows are what runs out.
- New data appears only for the later items and a few board writes: `priority` and `parked` in `BoardView`,
  queue, park and priority write kinds, a cost-by-day aggregate, and budget config keys.
- It marks the items the chosen stack makes hard.
  The stack is Go templates, htmx and Go-drawn SVG, with no hand-written JavaScript.
  The hard items:
  - the token handoff, which needs a cookie set by the launcher in place of the fragment and `sessionStorage`;
  - the board's open-from-file mode;
  - queue move by drag and drop, which buttons replace;
  - chart zoom and hover;
  - dependency graph layout;
  - a streamed pane tail;
  - the CSP's limits on htmx's inline style and `hx-on`.
- A section on comparable tools (CI dashboards, agent and workflow UIs, LLM cost dashboards, issue boards) keeps only what shaped the list.

## Design decisions

- The GUI stack was decided before the report: lym's Go server, Go templates, htmx and Go-drawn SVG.
  The report does not weigh it, and only marks items it makes hard.
- Nothing was run.
  The report rests on reading the code, the verbs' `--help` output, and web search results.
  The search results were not read as full pages, and the report says which tools it found nothing on.

## Merge danger

**Door:** two-way
**Blast radius:** docs
