---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The fixer await reads the waits through a WaitReader capability of its Starter, which the wired runner implements, instead of a new Deps field. Every place that builds gatefixer.Deps passes the runner as Starter, so a field would have to be filled at each of them."
  - id: F3
    disposition: fixed-differently
    reason: "F1 removed the strand from request.json, so the proposed request.Strand assertion has no field to read. TestFrontRun_RecordsTheCallersWait drives front.run and reads the wait back through CallWaitsIn."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- F1: each capped call that starts or joins a run writes a wait record under `<run dir>/waits/`, and `CallWaitsIn` reads those records.
  `detachRequest.Strand` is removed.
  The `--wait` path records no wait; the `CallWaitsIn` doc and the change description state that bound.
- F2: `newStrandRig` wires `CallWaitsIn`.
  `Runner.WaitedWithin` unions usage-limit and gate waits, and `gatefixer.Await` reads it.
  The change description's claim about which sessions make long gate calls is corrected.
- F3: new test `TestFrontRun_RecordsTheCallersWait`.
- F4: `**Door:** one-way`.
- F5: comment on `Runner.gateWaits`; the `paneCwd` comment lost one line to keep the file's length.
- F6: `Runner.HasGateWaits`, asserted by the loom, hub Webster and card fixer wiring tests (the last renamed to `TestNewStrandRig_RunnerIsWired`).

Red checks, each run with the covered code broken, all failed as expected:

- `TestCallWaitsIn/CallWithNoReturnEndsAtItsDeadline`, deadline bound disabled: the span ran to the window's end.
- `TestFrontRun_RecordsTheCallersWait`, record call removed: no span.
- `TestAwait/GateWaitKeepsFixerRunningPastTheTimeout`, `WaitReader` branch disabled: dead on timeout.
- `TestNewStrandRig_RunnerIsWired`, `TestWire_ModeHubSelectsHubMode`, `TestWire_EverySeamFilled`, each `SetGateWaits` call removed: `HasGateWaits() = false`.

The gate passed over `gatecli`, `gatefixer`, `shuttleengine`, `loomcli` and `webstercli` after the last edit.

## Self-check

- fix-code-correctness, LOW, `recordCallWait` doc misstated what a failed end write costs: fixed.
- fix-consistency, LOW, the change description's intro still described a running call: fixed.
- fix-proposal: no findings; its aside on the same intro sentence is covered by the line above.
- fix-affected-set: no findings. It noted, outside this fix, that the tackler, intake, dobby, arbiter and answerer deadlines leave out only usage-limit waits; whether those sessions run gate calls was not checked.

## Disputed

## Deferred

## Rulings
