---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposal covered the gate fixer through Class alone, by moving the ErrSetupScreen test to the top. That does not suffice: gatefixer's markTransient puts a TransientAgentStart mark on the error, Mark returns an error with an existing mark unchanged, and the driver reads TransientOf, so the mark still relaunched the step (the gate failed the proposed shedtransient rows with TransientOf(Mark) = agent-start). The fix guards the mark at its source in internal/gatefixer/spawn.go markTransient and drops the two pre-marked shedtransient rows the proposal asked for, keeping the fixer-spawn row. Every other part was made as proposed."
---

## Changes

Commit `6bdaf3c04`, one commit for F1.

- `internal/shedtransient/shedtransient.go`: `Class` tests `ErrSetupScreen` right after the nil check, before the `ErrFixerFork` and `TransientOf` checks; the switch case is gone and the doc comment says so.
- `internal/gatefixer/spawn.go`: `markTransient` returns an error matching `ErrSetupScreen` unmarked. This is the part that differs from the proposal.
- `internal/seatengine/engine.go`: `seatRun` gains `setupScreen`, set at the failed advisor or writer start from `errors.Is(err, ErrSetupScreen)`; `SeatResult` gains the exported `SetupScreen`, copied in `result`.
- `internal/shedadapters/multillm.go`: `writerExit` builds a start failure's cause with `shuttleengine.Result{SetupScreen: seat.SetupScreen}.NotStartedCause()`.
- Tests: a `TestClassAndMark` row for a setup-screen fixer spawn failure; a `SetupScreenStartIsNoTransient` row and a `wantClass` column in `TestSpawnOrAttach`; a writer-seat start-failure row in the `writerExit` table, with a `wantSetupScreen` check; a setup-screen start row in the seatengine advisor start-failure test, with a `SetupScreen` check.

The review left one fact unverified: that webster's `fixerForkError` construction passes the gate fixer's error through with `%w`.
It does: `internal/websterengine/verifyfixer.go:251` and `planfixer.go:173` wrap the cause with `%w`, and `Unwrap` returns it.

Red-check:

- `TestSpawnOrAttach/SetupScreenStartIsNoTransient`: with the `markTransient` guard removed, the gate reported `transient class = "agent-start"; want ""`. The guard is restored and `git diff` showed only the intended change.
- The `shedtransient`, `shedadapters` and `seatengine` rows were not red-checked by a break of their own code; the correctness fork reasoned that each fails with its code removed.

Gate: `lym gate test` on `seatengine`, `shedadapters`, `shedtransient` and `gatefixer` passed with 0 failures.
`lym loom lint-comments` reported no findings.

## Self-check

- fix-code-correctness, MEDIUM, disputed (premise false): `burlerfix.go` and `burlerreview.go` rebuild plain `ErrNotStarted` for a `NotStarted` result, but `burlerengine` sets `NotStarted` only for `ErrNotStarted` without `ErrSetupScreen`, so a setup-screen start never reaches them.
- fix-consistency, no findings.
- fix-proposal, no findings.
- fix-affected-set, no findings.

All four forks returned a report.

## Disputed

- Ground `premise false`, a fork finding on `internal/shedadapters/burlerfix.go:343-345` and `burlerreview.go:487-495`.
  Those branches run only when `result.NotStarted` is set.
  `internal/burlerengine/review.go:280` and `internal/burlerengine/fix.go:333` set it only under `errors.Is(runErr, shuttleengine.ErrNotStarted) && !errors.Is(runErr, shuttleengine.ErrSetupScreen)`.
  A setup-screen start returns an error instead, so those branches never see one.

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached this round.
