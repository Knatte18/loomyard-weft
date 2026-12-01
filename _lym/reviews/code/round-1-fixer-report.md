---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: The error text is reworded to "was ended after its start window of <RecordWait> ran out, and recorded its start as it ended", since the proposed "did not record its start ..., and was ended after it recorded its start" contradicts itself.
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: The row is a direct test of classOf, since the settle table's loop asserts a go-rule re-step and a gate-parent stop is only handed back.
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

# Round 1 fixer-report

Nothing disputed, nothing deferred, no parent ruling reached me.
The gate (`lym gate test` over `internal/driftengine`, `internal/runproc`, `internal/driftcli`, `internal/sheddriver` and `internal/loomcli`) passes: 3080 discovered, 0 failed.

## What I changed

Commits, one per group of findings that share a file:

- `03a7ce487` F1, F2, F3, F6, F7, F8, F11, F12 (`internal/driftengine/spawn.go`, `spawn_test.go`, `internal/runproc/end.go`, `end_test.go`, `internal/driftcli/cli.go`, `PATTERN-daemon-wakeups.md`).
- `cc9ce1aee` F4.
- `6536599b8` F5.
- `b4099093e` F9.
- `0607f946a` F10.
- `dc0e86080` the changes the self-check produced, below.

Per finding:

- **F1.** `SpawnRequest.QueueCap` caps the wait for a queued child, and `awaitStart` sums its queue waits and returns `startQueued` once the sum reaches a non-zero cap.
  `StartCapture` then returns the child's pid with the new `ErrChildQueued`, and does not end the child.
  `startMainCapture` sets `QueueCap` from `shuttleengines.KeepWarm(w.configDirs(), os.Getenv(agentname.StrandNameEnv)).Cap`, logs a fallback at Debug, and answers `state: queued` with a way forward.
  `captureSpawnRequest` leaves `QueueCap` zero.
  `PATTERN-daemon-wakeups.md` and the verb's help text say so.
  The three unverified facts hold: `internal/driftcli` imports `shuttleengines` and `agentname` with no import cycle (`go list -deps` shows none), `startMainCapture` is not reached with a missing record on the queued path, and the Drift-Baseline row ignores the pid.
- **F2.** `awaitStart` reads the queue on each poll tick and enters the queued state at once; the window timer is reset with `window.Reset`, which needs no drain on this module's Go version.
- **F3.** The queued subtest now removes the wait record, and writes the running record only after the second read that finds the child gone, which is a poll after the window restarted.
  `TestNextQueueWait` pins the base, the doubling, the ceiling and the cut to the cap.
  `a wait record ... unreadable` rows cover the unreadable-record branch.
- **F4, F5.** One-line spec and pattern edits as proposed.
- **F6.** After a missed child is ended, `StartCapture` reads the capture record, and returns an error with no fresh start when it carries the child's pid.
- **F7.** An unreadable read keeps the last answer, as proposed, and a row pins it.
- **F8.** `runproc.EndRecord` ends one registered record by pid, with the processes below it, through the same ender; `endChild(child.pid)` uses it.
  `ender.end` now selects on the record, not its role.
  `runproc` has no such end beforehand, so the function is new, with a `TestEnd` row.
- **F9.** `TestClassOf_GateParentStuckIsARunQuestion` calls `classOf` directly, as the review's alternative names.
- **F10.** `TestCaptureSpawnRequest_StartsInTheAnchoredDirectory` asserts `WaitDir` against `<anchor>/.lym/gate`.
- **F11.** The fixed 100 ms wait is gone: a test-only `onQueueRead` hook counts the queue reads and releases the child on a count.
  Reads that take no wall time stand in for the sleep.
- **F12.** A row makes the second spawn fail after a missed window: 2 starts, 1 end, `drift: start the capture child: no fork`.

## Red-checks

Each break was made in the working tree, run through `lym gate test --tier tier0` for its package with a `-run` filter, and restored; `git diff` after the restore held only the intended changes.

- `TestStartCapture/a child that stays queued past the queue cap ...`: with the cap check disabled it failed at its 10 s deadline, "StartCapture() had not returned".
- `TestStartCapture/an unreadable wait record keeps a queued child queued`: with the error branch returning false it failed on the hook's assertion.
- `TestStartCapture/a child that records its start while it is ended ...`: with the check never matching, it failed.
- `TestStartCapture/a failed fresh start after a missed window ...`: with the error text changed, it failed.
- `TestStartCapture/a child queued for a gate slot is waited for, and the start window starts over ...`: with the poll-tick detection disabled it failed at the deadline; with the restart branch disabled it failed on "after 2 starts and 1 ends".
- `TestStartCapture/a wait record that stays unreadable stops holding a child queued`: with the failure limit removed it failed at the deadline.
- `TestNextQueueWait`: with the ceiling removed, `DoublingStopsAtTheCeiling` and `WaitStaysAtTheCeiling` failed; with the cap cut disabled, `WaitIsCutToWhatIsLeftOfTheCap` failed.
- `TestEnd/ending one record leaves another record of the same role ...`: with the pid predicate returning true it failed on both the signals and the ended list.
- `TestClassOf_GateParentStuckIsARunQuestion`: with the `classOf` case returning `ClassUnnamed` it failed.
- `TestCaptureSpawnRequest_StartsInTheAnchoredDirectory`: with `WaitDir` blanked it failed.

## Self-check

Four forks returned a report; each is saved beside this report as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness, MEDIUM: the cap overshoots by up to the ceiling. Fixed: `nextQueueWait(previous, queuedFor)` cuts the wait to what is left of the cap, and a row pins it.
- fix-code-correctness, LOW: a Warn per poll tick on a persistent bad record. Fixed: `awaitStart` logs the first failure of a run of failures only.
- fix-code-correctness, LOW: the F6 error text contradicts itself. Fixed, reworded.
- fix-proposal, MEDIUM: a repeat call of `lym drift capture` while the child queues starts a second child, since the lock reads free. Fixed with the fork's second option: the way forward says to run it again only after the capture ended. No entry guard is added: it would also refuse the Drift-Baseline row's own retry, which the review did not ask for.
- fix-proposal, LOW: a persistent corrupt record keeps a stalled child queued for ever. Fixed: after `maxQueueReadFailures` failed reads in a row the child reads as no longer queued, and a row pins it.
- fix-proposal, LOW: the Warn per tick, same as the correctness finding above; fixed once.
- fix-consistency, LOW: `EndRecord` is missing from the end-verb lists in `internal/runproc/doc.go` and `PATTERN-child-processes.md`. Fixed.
- fix-consistency, LOW: `internal/driftcli/doc.go` may lack the `queued` state. Not a defect: fix-affected-set read it and the other docs, and none describes the verb's result.
- fix-affected-set: no findings.

## Gate repair

The gate found five comment lines of this round that wrapped at a fixed column or ran to 120 characters.
They are in `internal/driftengine/spawn.go` (two), `spawn_test.go`, `internal/runproc/end.go` and `internal/sheddriver/lymsettle_test.go`.
Each is now broken at sentence or clause boundaries, one sentence per line, with no change to its meaning or to any code.
A second gate run flagged the header of `internal/runproc/end.go`, whose split broke one sentence mid-list.
It is now three sentences, one per line.

## Disputed

None.

## Deferred

None.

## Rulings

None.
