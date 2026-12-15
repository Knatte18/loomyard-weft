# Hub view Board and Cost layouts; retire the board server

The hub view (`lym view`) gains a Board layout and a Cost layout.
The Board layout takes over every write the standalone board server made, so one server writes the board.
The board server is removed.

## What changes

- **Board layout.**
  `internal/hubview` gains a `board` panel laid out as the board README, with its forms and write handler in `boardforms.go` and `boardwrite.go`.
  Writes run in process through the board's exported methods: `Board.Expecting`, `UpsertTaskReporting` and `MoveInQueue`.
  The write kinds the board server had stay, and queue move, park, unpark and priority are new.
  Park, unpark and priority go through the upsert under `checkParkChanges`.
  The write handling and checks of `internal/boardserve` moved into `hubview`.
- **Revision check.**
  A write carries the entry revision the page showed, and the check runs under the write lock.
  A stale write answers 409 with the fresh entry beside the operator's edit.
- **`lym board open`** opens the hub view at the hub's Board layout through `viewcli.Open`, and no longer starts a board server.
  It stays refused from a run's agent session.
- **Board server removed.**
  `internal/boardserve`, `lym board serve`, the `board-serve` state directory name in `internal/lymdirs`
  and the served mode of `board.html` are gone.
  `boardengine/board.html` keeps its file mode, written by `internal/boardengine/render.go`.
  `runproc.RoleBoardServer` stays, so a record an older binary's board server left is still ended and pruned.
- **Cost layout.**
  Panels `cost-daily`, `cost-live`, `cost-landed` and `cost-run` read through `internal/reportengine`.
  Charts are SVG drawn in Go, each mark with a `<title>` tooltip.
  The layouts ship in `internal/viewconfig/template.yaml`.
- **`reportengine` aggregate.**
  `costdays.go` adds cost by UTC day and model.
  A session whose model has an unknown cost adds no dollars and is counted apart (`UnpricedSessions`, `UnpricedSession`).
  `costruns.go` and `cost.go` give the live-run and per-run reads the panels use.
- **Wiring packages.**
  `internal/hubboard` holds a hub's board-config wiring (moved from `boardcli`'s `foreignhub.go` and `layoutseams.go`).
  `boardcli` imports `viewcli` for `lym board open`, so `viewcli` and `boardcli` could not share it otherwise without an import cycle.
  `internal/viewcli` carries the board and the cost reader to `hubview` in the `Hub` value it builds.
- **`PATTERN-hub-view`** is new, with `pattern/PATTERN-hub-view.md`:
  only `internal/hubview` starts an HTTP server, and a `cmd/lym` test scans the production packages for `http.Server`, `http.Serve` and `http.ListenAndServe`.
  `PATTERN.md` stays under its headroom line through shorter entries for `PATTERN-file-length`, `PATTERN-research-preamble`,
  `PATTERN-test-speed`, `PATTERN-test-stand-ins`, `PATTERN-test-isolation` and `PATTERN-test-only-code`;
  each dropped clause already stands in the entry's background file.
  The board server's wake loop leaves `PATTERN-daemon-wakeups`, and `PATTERN-cli-cobra`'s `viewcli` line lists its new imports.
- **Docs.**
  `docs/hub-view.md` is completed (verbs, trust boundary and its bound, URL shape, `view.layouts`, each panel).
  `docs/design/gui/spec.md`, `docs/overview.md` (new packages, `internal/boardserve` dropped) and `docs/reference/claude-accounts.md` follow.
  The `docs/research/gui-contents-research.md` preamble and its index entry in `docs/research/README.md` record that this change acted on the study.

## Design decisions

- The board's writes stay in process, not through a child lym verb, so the revision check and the write lock are the board's own.
- The 409 answer shows the fresh entry beside the edit, so the operator can reapply it instead of losing it.
- `board.html`'s file mode is kept: `render.go` writes it with `board-data.js`, and it works without a server.

## To check by hand

Not run in a browser:

- Open the Board layout with `lym board open` and apply each write kind, including a stale-revision write that shows the 409 view.
- Open the Cost layout and hover the chart marks for their tooltips.
- With a `board-server` run record left by an older binary, confirm a subject's process end still ends and prunes it.
- The full test run failed once in `github.com/Knatte18/loomyard/internal/loomcli` and passed on a rerun; the diff does not touch that package.

## Merge danger

**Door:** two-way
**Blast radius:** board

A revert restores the board server and its verb, and the change writes no record or board format another binary reads.
The board's write path moves into `hubview`, so a defect in the revision check or `checkParkChanges` could lose or overwrite an entry.
Anything outside the repository that calls `lym board serve` breaks, since the verb is gone.
