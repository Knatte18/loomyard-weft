---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "cancel stays enabled on a cancelling run, since the verb does not refuse that state and running it again finishes an interrupted cancel (internal/battencli/cancelmarker.go:171); goto is refused from the loom run's status and park mark, not from the derived state, since a parked run is admitted and a batten pause intent leaves the loom run running"
  - id: F3
    disposition: fixed-differently
    reason: "a halt with no ending entry reads resumed only when the status its history comes from reads running, not whenever the derived state differs from halted, which would show a paused, cancelling or batten-halted run as resumed"
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "records are checked through os.Root at _lym and must be regular files, which also refuses a directory link that leaves _lym; skipping only linked entries and Lstat on the three single records would let a linked plan or review directory through"
  - id: F10
    disposition: fixed
---

# Fixer report, round 1

## What changed

- F1, F9 (`internal/viewcli/records.go`): each record's name is its path under `_lym`, taken from the path its owner returns, and round files are matched with `shedadapters.ParseRoundReviewName`.
  Only a regular file reached by no link out of `_lym` counts as written.
  Friction notes are now named `loom/friction/<note>.md` rather than `friction/<note>.md`, which changes their record URLs.
- F2 (`internal/viewcli/runs.go`, `internal/hubview/runrows.go`, `templates/runrows.html`): `pause`, `goto` and `decision` are disabled with a refusal as tooltip.
- F3, F7 (`internal/hubview/runhalts.go`): skipped entries end no halt, a running run's trailing halt reads resumed, and the time shown is the ending call's start.
- F4 (`runspanel.go`, `header.go`, `header.html`, `inbox.go`): the run links are plain text on a hub whose layouts have no `Runs` layout.
- F5 (`internal/hubview/actions.go`): the worktree is checked before the arguments.
- F6 (`runs.go`, `runrows.go`): `WorktreeHere` picks between the absent-worktree refusal and the unread-rows refusal.
- F8 (`internal/viewcli/doc.go`): the package doc names what the readers read.
- F10 (`_lym/landing/summary.md`): the goldmark sentence is corrected, and the description follows the behaviour changed above.
  `lym loom validate-description` passes.
- `docs/hub-view.md` follows F2, F3, F4 and F6.

Commits: e532adbd7, aaaf9335f, 98d3c5dac, 5b8c5d2bb.

## Tests

`lym gate test --guards ./internal/viewcli ./internal/hubview` passes, as does `TestRunPanels_ShowARunsRowsAndRecords` at tier 1.

Red checks, each with the covered code broken and then restored:

- `TestVerbRefusals`: failed on `Running`, `NoLoomRun`, `LoomRunDone` and `DiscussionWriteRunning` with no refusal returned,
  and on `ParkedReadsRunning` with the park mark ignored.
- `TestRunsPanels/RowsShowTheStripEachRowReachedAndTheActions`: failed on the three new disabled buttons with the template conditions removed.
- `TestRunsPanels/HaltsShowNewestFirstWithHowEachEnded`: failed with skipped entries ending a halt, with the running case removed,
  and with the ending entry's end time shown.
- `TestCheckRunAction/GotoWithNoWorktree`: failed with the old order, on the no-such-row refusal.

No test covers the link refusal of F9, the plain-text links of F4, the unread-rows refusal of F6 or the inbox path's new order.

## Self-check

- fix-code-correctness, LOW, a parked run under a pause intent disables `goto`: fixed.
- fix-code-correctness, LOW, a resumed halt still open under a pause or cancel intent: fixed differently.
  The intent cases are fixed.
  A `pause --before` stop that fires before the resumed run writes an entry still shows the halt open, since the status then reads paused.
- fix-code-consistency, MEDIUM, the docs claim `decision` is disabled wherever the verb refuses: fixed differently.
  The button stays enabled past Code-Review because a bug's entry is still taken there; the docs and description now say so.
- fix-code-consistency, LOW, the inbox path checks arguments before the worktree: fixed.
- fix-proposal, MEDIUM, a halt of the batten run reads resumed: fixed.
- fix-proposal, LOW, the `WorktreeHere` comment overstates: fixed.

## Disputed

## Deferred

## Rulings
