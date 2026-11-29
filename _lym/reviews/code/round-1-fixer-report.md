---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed condition excluded a live driver strand, so start would still wake a parked driver while the run lock was held, though resume waits there. The wait also covers a parked driver whose run lock is held."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Code review round 1: fixer report

## Changes

Commits: `c4ce6e2e6` (F1–F6), `0a945bf55` (the F2 case the self-check found) and `8460b15d7` (comment line breaks).

- **Comment line breaks.** A gate finding named comment lines this round added that wrapped mid-sentence, in `internal/loomcli/start.go` and `internal/loomcli/parkwait_test.go`.
  `8460b15d7` rewrites them as one sentence per line and changes no code.

- **F1.** `refuseRestart` (`internal/loomcli/ownercheck.go`) holds the pause, owner-machine and act-rule checks.
  `resume` runs it before every attempt, and `start` runs it in `RunE` and again after each pause in `spawnOrAwaitPark`.
  Both verb tables have a row where a pause lands during the wait.
- **F2 (fixed differently).** `runDriverSpawnAndWait` waits for a held run lock over a halted run, then refuses with `driver_not_parked`.
  The proposed condition (no live strand, no driver lock) is widened to a parked live driver too, as the reason above says.
  `TestSpawnOrAwaitPark` has rows for a released lock (spawn, and resume of a parked driver), a lock held past the cap and a running run left alone.
  The `start` help, `doc.go`, `docs/overview.md` and `_lym/landing/summary.md` say the same.
- **F3.** `newLoomCLI`'s seam test asserts `parkWait`.
  `startParkWaiter` reads `start`'s `--no-wait` flag and has its own test; this is the alternative the finding offered.
  `startCmd`'s `RunE` cannot run on the test receiver, since the seed commit and `reed.Up` come first.
  Batten's child argv is `childStartArgs`, asserted in `wire_test.go`.
- **F4.** `fakeParkClock` has `sleepErr`; `TestResumeVerb_WaitsForThePark` has rows for a cut-short pause and an undecodable wait record.
- **F5.** `drivingMessage` takes the outcome clause: `resume` keeps "nothing was changed", and `start` says it put no driver to work.
  The `start` help and the summary follow.
- **F6.** Settled by F2: `start` now waits for the run lock, as commit `f5802f6` says.

The gate over `./internal/loomcli`, `./internal/battencli` and `./cmd/lym` passed at tier0 on the changes of each of these commits (0 failed, 147 skipped).
The new rows were not run against the unfixed code.

## Self-check

- fix-consistency 1, MEDIUM (`start` skips the run lock for a parked driver): fixed as proposed, `0a945bf55`.
- fix-consistency 2, LOW (summary sentences disagree with the new refusal): fixed as proposed.
- fix-consistency 3, LOW (summary's test tally): fixed as proposed.
- fix-consistency 4, LOW (`ownercheck.go` header omits the pause check): fixed as proposed.
- fix-code-correctness 1, LOW (same gap as fix-consistency 1): fixed, by making `start` wait.
- fix-code-correctness 2, LOW (wiring tests pass if a call site drops its helper): disputed.
- fix-affected-set 1, MEDIUM (same gap as fix-consistency 1): fixed.
- fix-proposal 1, MEDIUM (same gap as fix-consistency 1): fixed.
- fix-proposal 2, LOW (same as fix-code-correctness 2): disputed.

## Disputed

- **fix-code-correctness 2 / fix-proposal 2** — ground: `every fix worse`.
  The premise holds: the tests pin `startParkWaiter` and `childStartArgs`, not that `startCmd` and the `Spawn` closure call them.
  Reaching either call site from a test needs one of these:
  a production seam that exists only for the test, since `Spawn` resolves its binary through `selfexec.LymBinary`, which refuses a test binary (`internal/selfexec/binary.go:36`, `internal/battencli/wire.go:1542`);
  a source-text scan;
  or a run over a real hub and tmux, since `RunE` seeds, commits and brings reed up before it builds the waiter (`internal/loomcli/start.go:641`, `internal/loomcli/start.go:665`).
  Each costs the test suite more than the one-argument assertion it adds.

## Deferred

## Rulings
