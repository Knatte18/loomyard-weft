---
dispositions:
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F6 (fixed as proposed), `_lym/discussion/decision-record.md` D4:
  the check paragraph names the revival check beside the launch and code-run checks.
  It is the check start `RevivalWrap` makes in `revivalLine`, which passes no guarded path and has no runner,
  so it resolves the credential paths itself, and a refused revival replays nothing.
  The migration sentence names the revival check too.
  The unverified fact is settled: `tenting.Check` reports only `NotEnforced` and `Writable` (`internal/tenting/tenting.go`),
  so D4 now states the read probe is new for all three checks.
  The Bound says the check probes at every session launch, code run and revival.
  It quotes the declared text whole and calls the old-place window the case its carve-out names, not a departure.
  The tier1 launch-check criterion gains the revival row.
- F7 (fixed as proposed), D1's landing bullet:
  the marked landing halts with a halting Stuck through `landingHalt`, so the run is `blocked` at Finalize.
  The way forward is `lym loom step --until-stop` from a host shell.
  The bullet states that `Shed.Step` takes the run lock (`Spec.LockPath`) and releases it on return, and that a parked driver holds none.
  It states that `stepLocked` calls a blocked run's current row again, so the host loop reruns Finalize, then the rows after it.
  The Open risks line on the run lock is dropped.
  The tier0 criterion holds the `blocked` halt.
  The host step reruns Finalize, so D1's Bound needed no other verb.
  Plain `lym loom step` reruns only Finalize, and the rows after it would then have no driver.
  So the way forward names `--until-stop`, which the loop spec loom arms supports (`internal/loomcli/arm.go`).

## Self-check

- fix-consistency, LOW, Scope's In line named only a launch check: fixed; the line names checks at every session launch, code run and revival.
- fix-consistency, LOW, support log had no Round 3 entry, and Round 2's F2 line still called the window a departure:
  fixed; a Round 3 section records F6 and F7 with what they rest on, and says it replaces the Round 2 reading.
- fix-claims, MEDIUM, and fix-proposal, MEDIUM, merged: the resume sentence held only for a live parked driver,
  and the Go driver's handling of a blocked landing halt was unstated. Fixed.
  D1 now states the halt's kind is not one `Deps.TransientLandingHalt` marks, so no driver reruns the landing in its tent.
  It states the driver hands the halt back and the orch takes the way forward from the recorded refusal.
  It states that a `lym loom resume` run inside a tent wakes or spawns a driver that runs in a tent, where Finalize refuses again.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
