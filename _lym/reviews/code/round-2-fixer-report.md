---
dispositions:
  - id: F15
    disposition: fixed
---

## Changes

F15, commits 38740061d and bddfe62ba, in `internal/shuttleengine/usagelimitwait.go` and `usagelimitwait_test.go`:

- `finishUsageLimitWait` builds an ended `UsageLimitWait` and, through the new `endOrAppendUsageLimitWait`, ends the wait the record holds at its offset or appends the ended one.
  The write-failure fallback applies the same end-or-append to `run.state` under `run.recordMu`.
  A wait the record never took keeps its ended interval, so `observePause` keeps excluding it.
- The harness gains a `readOnlyRunDir` row key: it makes the run directory read-only through `permkit.Chmod`, skips when the directory stays writable, and restores it after Wait.
  With no record on disk it reads the run's own state.
- Row `AWaitTheRecordNeverTookStillCountsForTheRunsDeadlineOnceItEnds`: every write fails; the run ends `OutcomeDone` after the one re-send.
  Red-checked: with the append removed from `endOrAppendUsageLimitWait` it fails with outcome `timeout`.
  Its first version passed with the defect in place, since the re-send's reaction wrote the output file, so the output now arrives from a step 30 seconds after the re-send.
- Row `AWaitTheRecordNeverTookIsRecordedEndedWhenALaterWriteSucceeds`: the directory is writable again before the end write, so the record closure appends.
  Red-checked: with the closure reverted to `endUsageLimitWait` it fails with outcome `timeout`.
- The doc comment of `endOrAppendUsageLimitWait` is two sentences, one per line, each under 120 characters.
  A gate finding flagged its earlier two-line wrapped form, and a third commit rewrote it.

The package passes under `lym gate test ./internal/shuttleengine`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the doc line over 120 characters — fixed.
- fix-proposal: LOW, the closure's append had no row — fixed with the second row above.
- fix-proposal: MEDIUM, an ended wait kept only in `run.state` is dropped once a later record write succeeds — deferred, see below.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

- F14 is a `decision`-class finding held by the parent; not fixed, disputed or reported here.
- Self-check finding, fix-proposal MEDIUM: after both writes fail, `updateRelaunchRecord`'s next successful write sets `run.state` from the disk record and drops the in-memory ended wait.
  It needs a design change beyond F15: a store for in-memory waits that `updateRelaunchRecord` does not overwrite, or a write-back on the next successful write.
  The same limit holds for the existing `run.usageWait` fallback in `observePause`.
  Left to the parent.

## Rulings

None.
