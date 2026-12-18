```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with a concrete input.

**Cases run**

- `raddleparser.(*checker).dependencies`, foreign branch:
  - `ten:release-v1` listed and held passes. Correct.
  - `ten:ghost` gives `depends-unknown` with its cause and a way forward. Correct.
  - A nil `ForeignDependency` falls through to the local lookup, as before. Correct.
  - A part slug comes first through `isPart`, so a part is never sent to the foreign check. Correct.
  - A `ten:x` that the proposal also lists in `board_checked` is now judged only by the foreign check. Correct: it no longer passes as gone-landed.
  - `ten:x` that is done, then pruned from its hub's board before filing: wrong, see F1.
- `raddleparser.(*checker).foreignDependency`, nil seam and non-nil seam: correct.
- `dependencies` cycle walk with a foreign dep: the dep is unvisited and no part, so it is skipped. Correct.
- `reachable` with a foreign dep: it is neither part nor entry, so it adds a node and recurses into nothing. Correct.
- `hubboard.CheckForeignDependency`:
  - `ten` (no separator) returns `(false, nil)`. Correct.
  - `ten:`, `:x` and `ten:a:b` (the slug fails `ValidateEntrySlug`) return the form error. Correct.
  - A held slug returns `(true, nil)`. Correct.
  - A missing slug returns the "holds no entry" error. Correct.
  - A registry or board read failure returns a wrapped error. Correct.
  - An unlisted hub returns an error, but its text is misleading, see F2.
  - The run's own hub shortname resolves to its own board and passes, the same as `checkForeignWaits`. Consistent.
- `boardengine.(*Board).fileRaddleEntry` dependency filter:
  - On-board dep: kept.
  - Gone local dep: dropped.
  - `ten:x`: kept.
  - The run entry: dropped. A foreign value never equals `f.RunEntry`.
  - All correct.
- Filing write through `boardCriticalSection`: `checkForeignWaits` with `listedHub` passes any listed hub. That is weaker than the propose check, so it refuses only when the registry changed in between. `seedForeignWaits` reads the added refs. `checkRaddleWaits` judges only raddle-recipe tasks, and filed parts are not those. Correct.
- `openHubBoard`'s other callers: `ReleaseRaddleParts`, `EndRaddleEntry`, `SetRunStatus`, `GetTask`, `HoldsRaddleFiling`, `ListTasksFull`, `DecisionRecord`.
  - `checkForeignWaits` judges only new deps, and `seedForeignWaits` reads only added refs.
  - So neither changes behaviour for writes that add no foreign dep. Correct.
- `RecheckBoard` with `ten:x` in `board_checked`: it is reported in `Landed`, and in `Dropped` when filing. Misreported, see F3. Nothing outside raddleparser reads `Dropped`.

**Findings**

- **F1.** MEDIUM, design, `internal/raddleparser/check.go:507-513` (`dependencies`, foreign branch).
  A foreign wait whose entry is done and then pruned from its hub's board fails `depends-unknown` while the wait is already met.
  - Filing re-runs the check, so Raddle-File's `verify` halts the run with "the proposal fails its checks". Evidence: `raddlewiring.go` `Check` calls `CheckRaddleProposal(..., true)`, and `loomshed/raddlefile.go:232-237`.
  - `CheckForeignDependency` refuses any slug the board does not hold (`hubboard/foreignhub.go:41-42`).
  - `Prune` removes done entries (`boardengine/store.go:843-846`), and `ForeignDone`'s doc says a pruned done entry keeps the wait ended (`boardengine/foreign.go`).
  - The local rule passes a gone `board_checked` entry as landed whether or not the run is filing (`check.go:461`).
  - The other hub's normal housekeeping can therefore stall an approved filing.
- **F2.** LOW, consistency, `internal/hubboard/foreignhub.go:37-39`.
  When `lym creel hubs` does not list the hub, the error reads "the board of hub X does not read: …".
  - The `hubPathOf` lookup error is wrapped as a board-read failure.
  - The function's doc names "does not list the hub" as its own case, but no branch reports it as that.
- **F3.** LOW, design, `internal/raddleparser/recheck.go:30-33,50-58`.
  A `<hub>:<slug>` that a proposal also lists in `board_checked` is never on the local board.
  - `RecheckBoard` therefore reports it in `Landed` ("now done or gone from the board"), and in `Dropped` at filing, although the foreign entry may be open.
  - `verify` returns `Landed` to Raddle-File's caller, so the parent can be told an open foreign entry has landed.
  - The diff makes such values valid without teaching `RecheckBoard` to skip them.

Tool calls:
1. Read `internal/boardengine/raddlefile.go:120-260` and `checkRaddleWaits` in `sketch.go`, to trace `FileRaddle`'s write path, its `f.Check`, and the raddle-wait rule. The manifest held only the diff hunks of those functions.

No throwaway repositories created.
