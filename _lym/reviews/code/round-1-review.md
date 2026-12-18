---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmroute.go:476
    summary: The landing gate (finalize) can still pass while its farm-skipped tests ran on no machine, when skips are not movable and this machine keeps the run's row off, and the change description claims the landing gate needs no new step
    fix: "In runFarm, on the after != nil branch (the peer rerun), when the call is not upkeepOnFarm, the result passed, movable is false and result.toolSkips is non-empty, fail the result as failOnCarriedToolSkips does: set record.ExitCode 1 and Outcome failed, append a line to log and causes saying the tests the farm skipped ran on no machine, with the way forward re-run the same command with --host local or give the farm the program the reason names. Add a row to fallbackCases in farmroute_integration_linux_test.go only if the rig can keep a row off (unverified: whether farmRig sets keptOff). Then correct the Design decisions bullet of _lym/landing/summary.md, which says the landing gate gets no new rerun step and lists the ran-nowhere cases as an upkeep pass, a failed farm attempt and a moved run that could not start here, so it also names this peer-rerun case and what the gate now does with it. If failing a pass for a row this machine keeps off is judged wrong, this becomes a decision for the run's parent: accept the gap as a ruling, or build the failure above."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:870
    summary: rerunAfterFarm drops the farm's skip count when its slot acquire fails (halt runEnd with no farmSkips) or its build fails (report of the build result, whose farmSkipped is 0), so the closing line omits tests that ran on neither machine
    fix: "In rerunAfterFarm, return runEnd{code: code, halt: true, farmSkips: farmSkipTally{skipped: farmSkipped, unrun: farmSkipped}} when acquireSlot gives no lease, and on the build-failure branch carry the farm's skips into the reported result so its tally counts every one of them unrun. The present tierResult.farmSkipTally cannot express the build case, since a local result with Host empty and no toolSkips yields unrun 0: apply F3's change first and set the build result's farm skips with ran-here false."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:836
    summary: tierResult.farmSkipTally counts as unrun every tool skip of a local rerun, not only the farm-skipped tests among them, so a test that skips here for another reason makes the closing line claim a farm-skipped test did not run here
    fix: "Replace tierResult.farmSkipped int (tierrun.go:89) with farmSkips []toolSkip, the farm attempt's own skips, and a bool farmSkipsRanHere set by rerunAfterFarm after its attempt runs and by runSkippedHere on its success path. farmSkipTally then gives skipped len(farmSkips), and unrun len(farmSkips) when farmSkipsRanHere is false, else the count of farmSkips whose pkg and test, the test cut at its first /, match a toolSkip of r.toolSkips. Set farmSkips in runFarm at farmroute.go:464 from result.toolSkips and pass the slice into rerunAfterFarm in place of the int. Extend the wantFarmSkips rows only where a fixture already gives a local skip outside the farm's set (unverified: whether one exists)."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:666
    summary: The user doc on farm-skipped tests says those tests are named in the call's output but not that the call now closes with a line counting them and those that did not run on the hub's machine
    fix: "In docs/gate-farm.md, after the paragraph ending at line 690 on how moved tests run, add one sentence: a call whose farm runs skipped tests closes with a line of its own counting them, and how many of them did not run on the hub's machine either, which the call's verdict does not cover."
---

### [MEDIUM] Landing gate can pass with farm skips that ran nowhere

**Location:** `internal/gatecli/farmroute.go:476`

**Issue:** The Goal asks that the landing gate run the farm-skipped set on the hub machine before it passes; the diff adds no change for it and the change description says existing code covers it.
A first farm attempt whose skips are not movable gets the cause from `farmRerunCause` (`farmroute.go:666`); with `e.keptOff` set it goes to `rerunOnPeer` (`farmroute.go:506`), whose attempt forces `cause = ""` (`farmroute.go:483`) and, with `movable` false, skips `runSkippedHere` (`farmroute.go:492`).
The pass then stands under `finalize` (`gateslot/tiers.go:177`), which `upkeepOnFarm` (`farmroute.go:262`) does not exempt.
The new closing line does count these tests as unrun, so the gap is visible, but the gate still passes.

### [MEDIUM] Whole-tier local rerun loses the farm's skip count on its early exits

**Location:** `internal/gatecli/farmroute.go:870`

**Issue:** `farmSkipped` is set on the result only at `farmroute.go:893`, after the attempt runs.
The halt return at `farmroute.go:871` and the build-failure `e.report` at `farmroute.go:886` carry no farm skips, so `callFailures.addRun` adds nothing and the closing line under-counts or is missing, though those tests ran on neither machine.

### [LOW] Unrun count mixes this machine's other skips with the farm's

**Location:** `internal/gatecli/farmroute.go:836`

**Issue:** For a local rerun, `unrun = min(len(r.toolSkips), r.farmSkipped)` takes every tool skip of the local run.
A test the farm ran but that skips here for another reason counts as a farm-skipped test that did not run here, and the line then says the verdict does not cover it.
The same overlap reaches `runSkippedHere` at `farmroute.go:807`.

### [LOW] docs/gate-farm.md does not describe the new closing line

**Location:** `docs/gate-farm.md:666`

**Issue:** The repository's user doc on farm skips (lines 664–690) names what the call's output says about them; the diff documents the new closing line only in `farmdoc.go`.

## Rejected

- Tests check only the tally, not the closing line's text and placement: the line is output an agent reads, and its wording is judged by reading `farmSkipTally.line`; the test-economy rule admits no test of static wording, and a missing single-case test is no finding.
- `--tier tier-1` parses to -1: the same value `--tier -1` already gave before the diff, so the diff adds no behaviour there.
- `--upto` still takes a number only: the Goal asks for `tierN` beside the bare number for `--tier`, and the change description states the choice.

## Focus departures

- "'Every farm-routed call's summary names the skip count on a line of its own': find each place a farm-routed call closes or summarises (halt, --stop-on-fail, detached runner and joined calls, card-verify, --gate calls, vet and guard runs, carried tiers, run records and report)". I settled the halt, `--stop-on-fail`, `--gate`, vet and guard, and carried paths through `run.go`'s loop, which reaches `printClosing` on every one of them. I did not trace the detached runner's relay to a joined call, card-verify, or the run records and `lym gate report`: the diff writes no record field for the count, and no finding rests on those paths.
