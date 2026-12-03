```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what reads, calls or describes it, and flagged any member the diff leaves wrong.

**Per-change list**

- **`shuttleengine.awaitAny` gains a `period` parameter.** Covered.
  - Callers: `AwaitAny` passes `pollFloor` (`await.go:24`); the new `AwaitAnyEvery` (`await.go:32`); the `TestAwaitAny` row at `await_test.go:284`.
  - No other caller exists in the module.
- **New export `shuttleengine.AwaitAnyEvery`.** Covered, with one note (F2).
  - It has one production caller, `detachfront.go:620`, and the package `doc.go:248` names it.
  - The `PATTERN-daemon-wakeups` background still says the capped front polls its exit file once a second.
  - That stays true: `defaultDetachSeams` sets `pollPeriod: frontPollPeriod` (1 s, `detachfront.go:61,117`), and `frontPoll()` falls back to that value when the period is ≤0.
  - The enforcing test `cmd/lym/daemonwakeups_test.go` lists `detachfront.go` (line 41) but only scans literal values; its header says a computed period is "left to review".
- **`detachSeams.slotPoll` and `testRequest.slotPoll`, set into `exe.pool.Poll`.** Covered, with one stale comment (F1).
  - Production: `defaultDetachSeams` leaves `slotPoll` zero, so `gateslot.Pool` keeps `defaultPoll` of 2 s (`pool.go:49,276`).
  - The run-detached runner rebuilds through `newCommand(..., seams)` (`cli.go:162`), so the value reaches the runner.
  - The other seam constructions, `cardfixer_test.go:240` and `cli_test.go:85`, take the zero default.
  - The `newCommand` doc comment at `cli.go:69` is now stale.
- **Moves: `run.go` → `closing.go`, scope guard scan → `guardscan.go`, verb-name helpers `detachfront.go` → `detachrun.go`.** Covered.
  - `internal/gatecli/doc.go` names none of the moved files or symbols (grep found nothing).
  - Every moved symbol keeps a production caller, so `PATTERN-test-only-code` holds.
- **File-length ratchet entries.** Covered.
  - `wc -l` gives `run.go` 1042, `scope.go` 1029 and `detachfront.go` 1054, matching `cmd/lym/filelength_test.go:44-47` exactly.
  - `closing.go` (169), `guardscan.go` (77) and `detachrun.go` (437) are under the cap.
- **New `callExit`, `callFailures`, `gateLoadRefusal`, `dropUnconcernedWatched` and `farmStatusOf`.** Covered.
  - Each has exactly its one production call site (`detachrun.go`, `run.go`, `run.go loadGate`, `guardscan.go:720`, `farm.go:314`) plus its tier-0 test.
  - Wording, exit codes and `loadErr` semantics are carried over unchanged from the old bodies shown in the diff.
- **Commit messages and trailers.** Covered.
  - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer appears in the range.
  - The ratchet changes only lower entries, so no loosened-check trailer is needed for them.
- **Declared PATTERN changes.** None are declared, so nothing is checked.
- **Stencils.** The diff touches none.

**Findings**

- **F1** — NIT, consistency, `internal/gatecli/cli.go:69`.
  - Summary: the `newCommand` doc says `seams holds the bounds and launcher of a capped call's front`, but `seams` now also carries every call's slot poll (`cli.go:122`, `slotPoll: seams.slotPoll`).
  - The diff updated the matching `detachSeams` type comment (`detachfront.go`, "and the slot poll of every call") but not this one.
  - Evidence: `cli.go:69` and `cli.go:122`.
- **F2** — LOW, design, `internal/shuttleengine/await.go:27-32`.
  - Summary: the exported `AwaitAnyEvery` accepts any period with no one-second floor.
  - The removed `awaitAny` comment said the wait "wakes at most once a second"; that guarantee now rests on each caller's seam default (`detachfront.go:123-127`).
  - The `PATTERN-daemon-wakeups` scan, `cmd/lym/daemonwakeups_test.go:5`, explicitly leaves a computed period to review.
  - Production behaviour is unchanged, since its one caller passes 1 s.
  - Evidence: `await.go:27-37` and `daemonwakeups_test.go:2-5,41`.

**Tool calls**

1. Grepped callers of `awaitAny`/`AwaitAnyEvery`, ran `wc -l` on the changed files, grepped `gatecli/doc.go` for the moved names, and listed `detachSeams` constructions and `seams` uses in `cli.go`: none of these callers, lengths or references were in context.
2. Grepped `pattern/`, `PATTERN.md` and `docs` for `AwaitAny`, and read `cli.go:60-75` and `detachfront.go:100-128`: I needed the `newCommand` doc comment and `defaultDetachSeams`, which context only showed in part.
3. Grepped for tests enforcing the wakeup rule: needed to find the `PATTERN-daemon-wakeups` enforcer.
4. Read the comment and `func` lines of `cmd/lym/daemonwakeups_test.go`: needed what the enforcer scans.

I created no throwaway repositories.
