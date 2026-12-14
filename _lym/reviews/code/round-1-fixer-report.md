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
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

## Changes

- **F1**: `runAction` reads the child's output after `cmd.Wait` returned.
  Red-check: `TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal`, with the new "gave no refusal" assertion,
  failed on the unfixed code with that generic text.
- **F2**: added `open.go` and `anchor.go` to `unboundedWaitFiles` and the anchor wait to `PATTERN-daemon-wakeups`.
  Red-check: `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor` failed on a 200 ms poll put into each file.
- **F3**: exported `ActionCirclingContinue` and `ActionCirclingAccept`, used in `circlingActions`.
- **F4**: the dev server reads its directory through `os.OpenRoot`.
  Red-check: the new link assertion in `TestServer/DevMode` got 200 with the outside file's content on the unfixed code.
- **F5**: `moveAnchor` reads passes and view actions in one loop.
  Red-check: the updated log of `TestChangeAnchor` failed on the two-loop code.
- **F6**: the `viewcli` line names the review's seven packages, and also `shedrun`, `pairteardown`, `runfsm`,
  `burlerengine` and `landingshed`, which `viewcli` calls too.
- **F7**: removed the `KillPushersOnCleanup` call and the allowlist entry.
  Measured over five runs of the farm test: no process with its working directory in the hub was left after the server's stop.
  The same probe, taken while a switch's child was held, listed that child and the farm listener.
- **F8**: `hubCancelDeps.LiveRecords` leaves out the record of the cancel's own pid.
  The Windows path was read, not run.
- **F9**: a done flight's refusal shows only when it finished at or after the item began.
  Added a stale-refusal assertion to `TestInboxPanel`; it failed on the unfixed code.
- **F10**: `readFarmState` reads the listener's record whether or not the listener is live.
- **F11**: `serveEnd` answers 422 when nothing was ended, and on Windows names the `taskkill` line (see Self-check).
- **F12**: `FarmFacts.OverridesCause` carries the failed overrides read, so the switches still show.
- **F13**: `SetAutonomy` detaches its child. The guard tests pass with `hubgeom` importing `internal/proc`.
- **F14**: one square per gate slot, the slot count read from the hub's gate config;
  account bars are amber past 80 % and red at 100 % or while blocked, with `blocked_until` in the tooltip.
- **F15**: the capped wait with no listed action says the server has not ended yet.
- **F16**: refusal pages carry the dev mode mark and the reload script.
- `docs/hub-view.md` follows F4, F10, F12, F14, F16 and the Windows end answer.
- **Gate finding**: `lifecycle.notes` had no caller and failed
  `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` before any change of this round reached it; deleted.

No test was added for F8, F10 to F16, or the Windows end answer: none is a coverage gap the review raised.

## Self-check

- fix-code-correctness, MEDIUM (F11: on Windows the end answer names a retry that cannot work): fixed.
- fix-code-correctness, LOW (F4: absolute links are refused too, which the texts did not say): fixed.
- fix-proposal, MEDIUM (F11, same as above): fixed.
- fix-proposal, LOW (F4, same as above): fixed.
- fix-code-consistency: no findings.

## Disputed

## Deferred

## Rulings
