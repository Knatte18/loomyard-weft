---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Told the two stops apart by the child status file's modification time, as proposed. Did not add the clearing of p.resume in runningStep and on a state change: every new failed write moves that time, so the clearing would change no behaviour and no test could fail without it."
  - id: F2
    disposition: fixed-differently
    reason: "Applied as proposed except that not-parked and busy refusals do not count toward resumeRestepAttemptCap. A live unparked driver is refused at once under --no-wait, so counting them used up the five attempts in 7.5 minutes at the 30 s probe, and parking writes no status file, so no new attempt would ever follow."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Added a subtest of its own, not the existing table row, and its fake spawn also turns the strand live. With the proposed row the strand stays dead after the spawn, so a later probe revives it and the asserted zero revives fails on the correct ordering."
  - id: F8
    disposition: fixed
---

# Fixer report, round 1

## Changes

- `internal/battenshed/innerrun_resumestop.go`: the watch is keyed by stop key and status file modification time.
  It waits only on the child's run lock or driver lock, and backs off by doubling up to `binaryRestepCeiling`.
  Not-parked and busy refusals are uncounted, and the doc comment says an owned-elsewhere refusal holds the run.
- `innerrun_memory.go`: the record keeps the write time and the interval.
- `innerrun_haltquiet.go`, `internal/battencli/dobbyreads.go`: `HaltQuiet` takes the status file's modification time
  and reads false when it differs from the one the re-step saw.
- `innerrun.go`, `doc.go`, `deps.go`: comments match the new behaviour.
- `contracts/specs/loom-status-spec.md`: the two sentences F4 asks for.
- `_lym/landing/summary.md`: the bullets, the file-length test under To check by hand, and blast radius `runs`.
  `lym loom validate-description` passes.

Unverified facts, as read:

- F2: a parked llm driver does re-step such a stop.
  The resume line makes it launch the loop at once (`contracts/stencils/shed/shed-template-driver.md`, Resume),
  and a step proceeds over a failed status (`internal/shedengine/run.go:240`). No stencil change.
- F1: other writers of a failed status exist, such as a recorded pause request. One costs a further re-step of a
  status that is still a resume stop, and the summary says so.
- F7: `ReviveStrands` is replaceable on the harness's deps, and the subtest fails with the revive moved first.

`TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` was run by the call the summary names and passed.

Commits: `8f1a2f1f7` (F1, F2, F3, F6, F7), `172b9fc6c` (F4), `e254d1ad8` (the self-check fixes).
The last guard gate passed before one comment rewrap in `innerrun_halted_test.go`; the filtered run after it compiled
that file.

## Red checks

All through `lym gate test --tier 0 ./internal/battenshed`, each break restored afterwards.

- Modification time dropped from the watch key: `OncePerStopAndAcrossARestart` failed, spawns 1, want 2.
- Live driver strand blocking again: `LiveDriverStrandIsLeftToTheBootstrap` failed, spawns 0, want 1.
- Interval not doubled: the retry-cap test failed, spawns at 0, 2, 4, 6, 8 s.
- `HaltQuiet` ignoring the write time: `AResumeStopWrittenAgainIsNot` failed, true, want false.
- Revive moved above the re-step: `ADeadDriverStrandIsReplacedBeforeAnyRevive` failed, revives 1, want 0.
- Not-parked refusals counted: `ADriverNotYetParkedIsRetriedPastTheCap` failed, no spawn at 31 s.

- Run lock no longer read: `HeldRunLockDoesNot` failed, spawns 1, want 0.

## Self-check

- fix-proposal, BLOCKING, not-parked and busy refusals exhaust the cap: fixed as proposed.
- fix-code-consistency, LOW, stale `resume` field comment in `innerrun.go`: fixed as proposed.
- fix-code-consistency, LOW, `doc.go` and the `HaltQuiet` test comment omit the rewritten-stop case: fixed as proposed.
- fix-code-correctness: no findings.

The consistency lens also noted, outside the change set, that `innerrun_binaryrestep.go:67` says an owned-elsewhere
refusal pauses the run, the wording F3 corrected in the other file. Left as it is.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
