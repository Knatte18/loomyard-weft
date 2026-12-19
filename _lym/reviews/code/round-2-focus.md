---
round: 2
focus:
  - "Cancel of a pass while a pause holds its catch-up fetch: follow the error from the gate wait in internal/gitexec/gitexec.go through fetchFailure (internal/fabricengine/codetipsettle.go), fetchRunForCatchUp (internal/battencli/catchup.go) and passExitCode (internal/battencli/drive.go), and settle what exit and way forward the dobby gets, both while the pause stands and after it lifts."
  - "Which network calls made on a pass's behalf pass the gate its context carries: check the host probe reached through awaitHost (internal/gitexec/hostgate.go), both hand-over branches of PushRun (internal/pairteardown/handover.go) and the Land row's pull (internal/battencli/land.go), and settle for each whether it is held and marked, or else named in the Not covered list of _lym/landing/summary.md."
  - "The pass wiring (gateNetworkCalls and networkContext in internal/battencli/inprocess.go, and tendercli.PassGate): settle whether a test fails when a pass stops carrying its gate."
---

The entries follow the three gating concerns of this round: cancel reporting, coverage of the carried gate and test coverage of the wiring.
