---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lym/filelength_test.go:54
    summary: The diff shrinks internal/shuttleengine/run.go from 1911 to 1906 lines and leaves its file-length ratchet entry at 1911, which PATTERN-file-length forbids.
    fix: "In cmd/lym/filelength_test.go, change the entry `\"internal/shuttleengine/run.go\": 1911,` to `\"internal/shuttleengine/run.go\": 1906,`. Re-count run.go with wc -l after any other fix of this round touches it, and set the entry to that count."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/bug-hunt-sessions.md:8
    summary: The diff fixes the study's filed fault shuttle-run-record-stale-save but leaves the study's preamble outcome and its index entry naming only three fixed faults, which PATTERN-research-preamble forbids.
    fix: "In docs/research/bug-hunt-sessions.md, rewrite the preamble's outcome to read: open; four of the twelve filed faults are fixed (dobby-tidy-notice-stalls-tick, dobby-land-notice-ends-episode, dobby-watch-drop-hides-stop, shuttle-run-record-stale-save), and the other eight stay open. Keep status: open and every other field as it is. In docs/research/README.md, change the bug-hunt-sessions entry's `Outcome:` line (line 65) to the same text."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/relaunch.go:78
    summary: relaunchForReprompt writes the new strand into a record another process already made terminal and goes on to start it, so a live strand runs under a stopped record that nothing removes, unlike every other relaunch write, which goes through updateRelaunchRecord.
    fix: "In relaunchForReprompt, replace the run.recordMu.Lock/updateState/Unlock block with `stopped, saveErr := run.updateRelaunchRecord(func(rs *RunState) { ...same field changes... })`; updateRelaunchRecord takes recordMu itself, so drop the explicit Lock and Unlock. Keep the saveErr branch as it is. Add a branch for stopped: remove the new strand by strand.GUID with runner.reed.RemoveStrand(strand.GUID, false), logging a failure at Warn, then return the result of run.endStoppedRelaunch(false) as (result, finished, err). endStoppedRelaunch removes only run.state.StrandGUID, which is the old strand once the record is left terminal, so the explicit removal of strand.GUID is needed. Update the doc comment to say a record a stop made terminal ends the run with the new strand removed. Add one row or case to the existing tests reaching relaunchForReprompt only if a test there already drives it; unverified which test, if any, does."
---

### [BLOCKING] run.go shrank without lowering its file-length ratchet entry

**Location:** `cmd/lym/filelength_test.go:54`

**Issue:** `internal/shuttleengine/run.go` is 1911 lines at the base `426182d72` and 1906 at HEAD.
The ratchet entry still reads 1911.
`pattern/PATTERN-file-length.md` says a change that shrinks a listed file lowers its entry to the new count, and the guard fails for an entry whose file shrank below it.
`wait.go` stays at 2206, matching its entry.

### [BLOCKING] The bug-hunt study is not updated for the fault this diff fixes

**Location:** `docs/research/bug-hunt-sessions.md:8`

**Issue:** `docs/research/bug-hunt-sessions.md:47` files `shuttle-run-record-stale-save`, the fault this diff fixes.
Its preamble outcome (lines 8–9) and the index entry at `docs/research/README.md:65` still name three fixed faults and nine open.
`PATTERN-research-preamble` says a change that acts on a study updates the report's preamble and its index entry in the same change.
The previous fix from this study, commit `426182d72`, did so.

### [MEDIUM] The gate-resume relaunch writes a new strand into a stopped record

**Location:** `internal/shuttleengine/relaunch.go:78`

**Issue:** A stop from another process (`recordStop`, then `removeStrandIfPresent` in `stop.go:215-219`) removes the run's strand.
The next gated re-prompt then fails with `ErrStrandGone` (`wait.go:659-661`) and enters `relaunchForReprompt`.
It adds a fresh strand and writes it through `updateState`, which has no terminal check (`stop.go:36-44`).
The record keeps `stopped` but now names the new live strand.
The old strand is removed and `awaitStartup` runs, so the session goes on working while the record says it stopped.
Attach and the liveness readers skip a terminal record, and nothing removes the new strand.
Every other relaunch write goes through `updateRelaunchRecord` (`stop.go:101-126`), which leaves a terminal record alone and reports `stopped`.
Its callers then end the relaunch through `endStoppedRelaunch` (`accountrelaunch.go:285-286`, `403-417`).
At the base, the whole-copy save turned the record back to running, which lost the stop in another way.
This diff keeps the stop in the record, but the code still acts as if no stop happened.

## Focus verdicts

- `relaunchForReprompt` over a terminal record: a defect, F3.
- `updateState` leaves `run.state` unchanged on a failed write. For the notice offsets, `setAPIContinued` and `setOperatorHoldReminded`, the base already restored the previous value, so nothing changes.
  `markStarted` still sets `Started` in memory, and says so.
  After a failed `finalize` write, no production code reads the handle's `run.state.Outcome`: the only `Outcome` readers are the attach scan's `c.state`.
  After a failed write in `loadSkillsThenPrompt` the run is abandoned, and the following `finalize` writes only `Outcome`.
  The comments describe the new behaviour.
- Handle copy versus record: `updateState` changes only its own field in the handle's copy.
  It folds held usage waits into both the record and the copy, and `endOrAppendUsageLimitWait` is idempotent at one offset.
  The fold may write an ended wait into a record another process made terminal; that wait is true, and readers sum it as a real interval.
  The `!found` fallback writes the handle's copy, as `saveRunState` did; `UpdateJSON` creates the directory in both versions.
  `reconstruct`'s handle keeps the scanned state, as at the base, and no later write copies it back whole.
  `restoreUsageLimitWait` reads the handle's waits, which the base also did.
  Not a defect.
- Completeness: no `saveState` caller is left.
  The one remaining whole-state `saveRunState` call in production is `run.go:798`, which creates the record at start.
  In `typePendingPrompt`, the zero check still reads a copy taken outside the lock.
  The write now sets only `PromptOffset`, to the events file's current size, so no other field is reverted.
  Not a defect against the goal.
- `finalize` over a stopped, interrupted record: the record ends with the waiter's outcome and keeps `Interrupted` and `NoResume`.
  `resumableAfterInterruption` checks `NoResume` first, so a set-aside wins.
  `died` is resumable and `done` and `timeout` are not, whatever `Interrupted` holds, as at the base.
  `Runner.StopStrand` documents the outcome overwrite.
  Not a defect.
- Test coverage: each row of `TestRun_RecordWritesKeepFieldsAnotherProcessWrote` fails at the base, since the handle's copy held running, not interrupted, with no set-aside and no wait.
  No row exercises the relaunch write, the two `PromptOffset` writes, the absent record, the failed write or the fold of held waits through `updateState`.
  The change description names the first two gaps.
  None of these breaks lands wrong code, so none is a finding under the rubric's test-economy rule, apart from the case F3's fix adds.

## Rejected

- code-correctness finding 2, LOW: an undecodable `run.json` makes every handle write fail where the old whole save overwrote it. `run.json` is written atomically under its lock and no writer produces an undecodable file. `updateRelaunchRecord` and every cross-process writer already refuse such a file. Defending against a state the code's guarantees rule out is not asked for.
