---
dispositions:
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed-differently
    reason: "The proposed assertion that RerunHost differs from rig.machine was not made: hostOf falls back to machinename.Name() for a local record, which equals rig.machine in the rig, so the row asserts FirstHost, FirstSeconds, RerunSeconds and an empty RerunVoid instead."
---

## Changes

- F14, commits 07d1af62e and e9fd037e5, `internal/gatecli/budget.go#rerunOnOwnSlots`:
  - The re-run takes its slots through `acquireSlot` with `io.Discard` as its output, so the wait record and the `slots` phase are written.
  - It reports the `running` phase before `rerunInSlots`, as `rerunAfterFarm` does.
  - A nil lease gives the void "the call was cancelled" when the context is done, else "its slots on this machine could not be taken".
    The pool error's text is not kept, since `acquireSlot` writes it only to its output argument.
  - The first commit carries the `Pattern-Departure:` trailer the ruling asks for.
- F15, commit afca9ca5b: a row "a passing farm run over the package budget, re-run on local slots" in `TestRunFarmFallsBackAndRerunsLocally`, with the shared constant `farmFixturePackage` in `farmrun_integration_linux_test.go`.
  The row sets a 1 s package budget and marks the fixture package touched.
  It asserts one local attempt, the phases `slots tier6 <machine>`, `running tier6`, `slots tier6`, `running tier6`, and one finding with FirstHost, FirstSeconds 5, RerunSeconds 5 and no RerunVoid.
- Red-check: `TestRunFarmFallsBackAndRerunsLocally` row for F15, run with `lym gate test --tier 1`.
  With the `phaseRunning` call removed from `rerunOnOwnSlots` it failed on the phases assertion (the final `running tier6` was missing).
  The line is restored and `git diff` showed only the intended change.

## Self-check

- fix-consistency: no findings.
- fix-affected-set: no findings.
- fix-code-correctness: LOW, the void lost the cancel and the pool error's text; fixed-differently, the cancel is told apart in the void, and the pool error's text stays unavailable since `acquireSlot` writes it only to its output.
- fix-proposal: LOW, the same finding; merged with the one above, same disposition.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
