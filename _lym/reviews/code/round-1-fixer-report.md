---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: The proposed change drops the farm state's error whenever the gate read fails for any cause. A corrupt run record or slot read also fails the gate read, and a listener state read error on a listener that is not live reaches only the farm state, so that cause would be lost. The header now joins the farm state's error unless the gate's error text already holds it.
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1, `internal/gatecli/farmthrottle.go`, `farmthrottle_test.go` (c6ac2743b): the bar's farm field takes a state word.
  `farmBarState` picks `idle`, `down` or `up` in the order `readFarmState` uses, and `farmBarText` renders `farm <state>`.
  `TestFarmBarText` rows take the state and gain an `IdleWhileNoListenerRuns` row.
  Red-checked: with `farmBarText` fixed to print `farm down`, the idle row and the three up rows failed.
- F2, `internal/hubview/gateruns_test.go` (7202c74d0): the ended rows are kept by name, and the row `broken` is asserted to have tier `tier0`, host `here`, state failed and not in flight.
  The expected `tier0` is verified against `RunRecord.TierKey`.
  Red-checked: with `gateRows` setting the ended row's tier to `tier9`, `TestGateRows_ShowTheHubsRunsInFlightAndItsLatestEnded` failed at `gateruns_test.go:162`.
- F3, `internal/hubview/header.go` (dee3402c7, refined in 062ea6b6d): see the disposition's reason.
- F4, `internal/hubview/farm_test.go`, `server_test.go` (082291ad7): the `MachineWithNoFarmMachine` row is dropped, and `FarmPanelOfAnUnpairedHub` also asserts the body holds no `farm switch`.
  Red-checked: with `farm switch` added to the unpaired text of `templates/farm.html`, `TestServer/FarmPanelOfAnUnpairedHub` failed.
- F5, `internal/hubview/actions.go` (4df02619f): an asking open-pane with no waiting item names the session by its strand.

Every break of the red-checks was restored, and `git status` showed a clean tree afterwards.
The loosening rule needs no trailer: the dropped F4 row's assertions live on in `TestServer`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, F3's `gateErr != nil` condition drops a farm state read error that only the farm state sees: fixed differently, see F3.

## Disputed

None.

## Deferred

None.

## Rulings

None.
