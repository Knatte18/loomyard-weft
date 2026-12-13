---
round: 1
entries:
  - key: tented-driver-shed-step-not-brokered
    status: closed
    finding: F1
    reason: "757657a7d: shedcli resolvePersistentPreRun runs the recipe's TentedStep for a tented step on every loomcli-armed recipe, and tentedStep accepts any run id resolving to the worktree name"
  - key: tented-shuttle-open-empty-prompt-refused
    status: closed
    finding: F2
    reason: "757657a7d: checkSpecRequest admits an empty prompt for an unawaited spec, runBrokeredOpen serves it with Runner.Open and records the strand, and TestDecide has the row"
  - key: failed-brokered-start-reads-as-success
    status: closed
    finding: F3
    reason: "757657a7d, 4fd06b85a: startBrokered returns an error for a recorded result with no strand that carries an Error or a StartError, with a TestRunner_Brokered row"
  - key: tented-arbiter-reads-nonexistent-attempt-zero
    status: closed
    finding: F4
    reason: "757657a7d, 4fd06b85a: the tented call sends its envelope and report paths through RunArbiter, and runBrokeredLoomArbiter builds its Input from them without reading an attempt record"
  - key: tented-step-stop-ends-no-strand
    status: closed
    finding: F5
    reason: "757657a7d: stopRecorded on a brokered runner ends a listed strand through stopBrokeredStrand, and a TestRunner_Brokered row drives StopStepRuns and asserts the End request"
  - key: brokered-stop-of-removed-strand-errors
    status: closed
    finding: F6
    reason: "757657a7d, 4fd06b85a: ErrStrandNotListed is tolerated at the webster, gatefixer and weaver reclaims; circling.go keeps the error after the scope check the finding required, since its caller's scope may not reach a live arbiter"
  - key: config-key-literal-in-no-daemon-reason
    status: closed
    finding: F7
    reason: "bd852e15c: the no-daemon reason in creelengine/brokercall.go now says 'while tenting is on' and names no config key"
---
