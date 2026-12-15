---
format: 5
approved: false
language: go
---

# Plan: Hub view Board and Cost layouts, retiring the board server

The hub view gets its last two layouts.
Board is one panel laid out as the board README, and it writes the board in the server's own process.
Cost is four panels over `internal/reportengine`, which gains the cost by day and model and per run.
`lym board open` then opens the Board layout, and `internal/boardserve`, `lym board serve` and `board.html`'s served mode go.
With one browser server left, `PATTERN-hub-view` and its scan land.

## Card Index

1 — board-view-fields — give the board's view projection the README facts it lacks
2 — hub-board-config — move the wiring of a hub's board config into `internal/hubboard`
3 — board-panel — add the read-only Board panel, its file route and the Board layout
4 — board-writes — write the board from the panel, in process, with the revision check and the 409 answer
5 — open-at-a-layout — let an open name the layout the browser lands on
6 — retire-board-server — open the Board layout from `lym board open` and remove the board server and its verb
7 — board-html-file-mode — cut `board.html` to its file mode and mark the board server's role as an older binary's
8 — board-open-file-names — rename the files of `lym board open` after the one verb left
9 — pattern-hub-view — add `PATTERN-hub-view` with its background and its scan
10 — cost-by-day — add the cost by day and model to the cost report, unknown-cost sessions apart
11 — cost-per-run — add each landed and live run's cost, by row, to the cost report
12 — cost-day-and-live-panels — add the daily chart, the live runs' costs and the reader behind them
13 — cost-run-panels — add the landed runs and one run's breakdown
14 — spec-and-study — bring the design spec and the research study in line

## PATTERN changes

- `PATTERN-hub-view` — adds: Serving a browser page: only `lym view`'s one machine-wide loopback server, cookie token, own-origin CSP; its actions run lym verbs as children from its action table, board writes in process. (test)
- `PATTERN-test-stand-ins` — changes: A stand-in: never for a repository module's state, records, config or output; drive that module or move the test there. Outside: below the one module reaching it, one per boundary, only recordings, held by a contract test.
- `PATTERN-test-isolation` — changes: Testing package: hermetic git and `tmuxkit.Main`; shared support in one `internal/testkit/<kit>/`; a read-only or unreadable directory via `permkit.Chmod`; hub fixtures via `hubforge`; a farm server started only through `lymbin`. (test)

## Shared Decisions

### Decision: board-state-in-the-url

- **Decision:** what is folded, expanded or open as a form on the Board panel is a query parameter of the page.
- **Rationale:** a panel is drawn anew every 5 seconds, so a state held only in the browser would be lost.
  A URL also makes the state a bookmark, as the other panels' filters are.
- **Applies to:** cards 3 and 4; the Cost panels' selections in cards 12 and 13 follow it.

### Decision: undraft-is-release

- **Decision:** the board server's `undraft` has no op of its own in the view; `release` carries it.
- **Rationale:** both call `SetStatusReleasingProject` with a nil status, and the spec gives a draft one button, `Release`.
- **Applies to:** cards 4 and 6.

### Decision: board-tests-drive-the-board

- **Decision:** tests of the Board panel and its writes run over a real `boardengine.Board`, never a stand-in.
  The Cost panels draw `hubview`'s own types, which `viewcli` fills from the cost report, as `HubRun` is filled from a run's records.
  Their `tier0` tests hand in values of those types, and no test builds a `reportengine.CostReport`.
  A `tier1` test drives the real report through `viewcli` into the panels.
- **Rationale:** `PATTERN-test-stand-ins` forbids a stand-in for another module's output, which a hand-built report is.
- **Applies to:** cards 3, 4, 12 and 13.

### Decision: hub-board-package

- **Decision:** the wiring of a hub's board config moves to a new package, `internal/hubboard`, which the record's package list does not name.
- **Rationale:** `viewcli` needs the wiring `boardcli` holds, and `boardcli` imports `viewcli` for `lym board open`,
  so a package both import is the one place without an import cycle.
- **Applies to:** cards 2, 3 and 6.

### Decision: tier0-budget

- **Decision:** the plan's `tier0` tests add about 1.7 seconds to one run, of the 60 the budget allows.
- **Applies to:** cards 1, 3, 4, 9, 10, 11, 12 and 13.

## Rename mechanic

1. For a file pair (both sides file self glyphs or paths), run `git mv <old> <new>` FIRST, before any other change to the moved file.
2. Then make ONLY surgical edits (package declaration, imports, identifier
   retargeting) — no unrelated rewrites.
3. A genuinely new file with no predecessor belongs in a separate `Create` card, never folded
   into the `Rename` pair.
4. Never write the relocated file from scratch and delete the original — that loses
   git history exactly as an unstructured create+delete pair would.
5. For a symbol pair, run the hub's structure-aware rename tool the implementer prompt names (`language.rename_tools`), never a text or regex replace, then grep for zero remaining old-name references and confirm the symbol's doc comment opening names the new name.
