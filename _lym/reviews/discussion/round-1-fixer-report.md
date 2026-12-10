---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed one serial test per family sums each family's t.Setenv steps into one test against the 1 s bound, though the package pays their sum either way (hubevents, notifystamp and prreview_mail already run as three serial tests, prreview_mail's over a creel daemon and a recorded tmux). D6 instead keeps each t.Setenv step a serial top-level test of its own and never folds serial steps. The review's file list missed prreview_mail_integration_test.go, arrasrecord_integration_test.go and stencilpins_integration_test.go, which call t.Setenv in tier1 tests; D6 lists them, without pinning a family per file."
  - id: F2
    disposition: fixed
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
    reason: "The proposed \"a call whose load is far above the others is made again\" has no threshold and misses another hub's run overlapping all three calls alike. D1 makes a call again when its stated load is above the machine's core count, as nproc states it. The unverified end time holds: internal/gateslot/runlog.go:93-94 gives RunRecord a start and an end."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Round 1 fixer report — discussion

## Changes

All in `_lym/discussion/decision-record.md` unless named otherwise.

- **F1** (fixed differently): D6 states that a `t.Setenv` step stays out of its family's parallel broad test as a serial top-level test of its own, why (`t.Setenv` panics under `t.Parallel`), that serial steps are never folded, and the ten tier1 files that hold such steps.
  Each such test is held to the 1 s bound measured as D1 says.
  An open risk names the untimed serial tests and that a variable read through `os.Getenv` has no in-scope seam, so a test above 1 s reopens the bound or the Scope.
  `support-log.md` Turn 5 existing-paths 1 says D6 now settles the mechanism.
- **F2**: D1 reads every serial top-level tier1 test from the `--- PASS` lines of its calls and runs one above 1 s alone; the D6 criterion holds each at 1 s and has the change state it.
- **F3**: D4 counts twelve `TestFinalizeQueue_*` tests, "the fourteen tests", and the D2, D3, D4 criterion says fourteen.
- **F4**: the kept step exists: `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` in `TestParentPush_FlowOverOneHub` (`internal/loomcli/parentpush_integration_test.go:699`).
  D5's stay list names it as the step holding the kind; D2 words the kind "a landing held back from a push behind origin", which is what the step asserts.
  The criterion, relabelled D2, D3, D4, D5, adds that each of D2's four critical kinds is a named step of a kept flow.
- **F5**: D11 says each task makes D1's tier1 package call once, reads each flow's `--- PASS` line, and runs those above 6 s alone; the criterion reads "in the task's own tier1 call under D1's command, or task 3's package calls".
- **F6**: D7 covers every tier1 and tier2 hub, names the per-hub `stencilkit.SeedInto` calls of other hubs beside the queue hub's as what the cache replaces, and lets a test that builds no hub keep its seed; the criterion is narrowed as proposed.
- **F7** (fixed differently): D1 reads overlap from the tier run records `lym gate report` reads, comparing each record's `start` and `end` with the call's span; it names another hub's run as invisible there, and makes a call again when its load is above `nproc`.
  An open risk says that rule may turn away most calls.
- **F8**: D6 says the fold cuts only the steps whose rules move to `internal/loomcore` under D3's extraction and bound; D3's first sentence adds the rules D6 moves.
  `support-log.md` Turn 5 board-scope 3 updated to match.
- **F9**: the lone landing flow keeps the queue entry left when its removal fails; the accepted loss keeps only the queue directory that is a file.
  `support-log.md` Turn 5 bound-breaker 1 updated to match.

No test was added or changed, so no red-check applies.

## Self-check

- fix-consistency, MEDIUM, D6 criterion said one broad test per family against the new serial tests: fixed; the criterion allows the serial `t.Setenv` tests D6 keeps apart.
- fix-consistency, LOW, support log still said the fold cuts no step: fixed.
- fix-consistency, LOW, support log still counted two lost I/O failures: fixed.
- fix-consistency, LOW, D7 named only the queue hub's seed as replaced (merged with fix-proposal LOW on F6): fixed; D7 names every other tier1 or tier2 hub's own `stencilkit.SeedInto` call.
- fix-claims, LOW, `arrasrecord` and `prreview_mail` pinned to possibly wrong families: fixed; D6 lists the files and lets each step join the family its effect belongs to.
- fix-proposal, MEDIUM, one serial test per family sums steps against the 1 s bound: fixed; each `t.Setenv` step stays a serial test of its own (F1 now fixed differently).
- fix-proposal, LOW, the critical-kinds criterion's labels omit D5: fixed; relabelled D2, D3, D4, D5.
- fix-proposal, LOW, F7's load rule has no threshold and misses an overlap of all three calls (merged with fix-way-forward LOW 1): fixed; the threshold is the core count `nproc` states.
- fix-way-forward, LOW, the open risk's way forward needs a production seam outside the Scope: fixed; the risk says so, and that the task states it and the bound or the Scope is reopened.

## Disputed

None.

## Deferred

None.

## Rulings

None.
