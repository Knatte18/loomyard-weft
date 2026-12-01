---
verdict: BLOCKING
findings:
  - id: F1
    carries: F5
    severity: BLOCKING
    class: design
    location: internal/gatecli/farmattempt_test.go:98
    summary: "PATTERN-test-stand-ins: tests still hand-script other repository modules (gateslot's farm lease, the listener's lease answers, gitrepo's tree and gaterun's listing in gatecli; farmserve's end in farmlisten; farmlisten's end in farmserve; farmlisten's state record in gatecli)"
    fix: "Remove the stand-ins and drive the real modules, as the decision record's Constraints say (the server and listener are driven for real). (1) internal/gatecli: move the rows of TestRunFarmAttempt (farmattempt_test.go) and TestRunFarmFallsBackAndRerunsLocally (farmroute_test.go) that use scriptedLease, scriptedTree, trackedLease, scriptedLeaser and the listUntracked fake to tier1 tests over the real listener and server, as farmrun_integration_linux_test.go does through farmRig. A command or fixture in the tree provokes the outcome (failing test, exit 134, shortage line, stray file, timeout, cancelled call, lost server). (2) internal/farmlisten: replace scriptedFarm (relay_test.go) and socketFarm (socket_test.go) with a built farm server started through lymbin.StartFarm with -test-root, as tier1 tests. The other-protocol refusal needs no farm end: newRelay checks held.farm.Protocol before it touches the connection, so a package farmlisten test can set hub.held to a heldFarm whose Farm, farmlisten's own type, says protocol 1. (3) internal/farmserve: replace connectCaller and checkOversizedResultIsDropped's scripted caller end in runsession_integration_linux_test.go with the real listener (farmlisten.Run in the test, gateslot.RequestFarmLease on its socket) and a server started through lymbin.StartFarm. (4) internal/gatecli/farm_test.go: TestFarmStatusReadsALiveListenerByItsLock writes farmlisten.State by hand; move the reason logic of farmDownReason to a method of farmlisten.State and table-test it in internal/farmlisten, where hand-built values of its own type are allowed, leaving gatecli's status cases to the real listener. Support two packages share goes in a kit under internal/testkit/. Unverified: whether the real server can be driven into low free space during a run (its root would have to fall under 256 MB), a slice-pressure kill, a memory-cap line, an oversized result or a run held mid-upload; whether any real module can produce each of those; and that each moved assertion still fails once the code it covers is broken. A case with no real route is tested in the package that owns the value it reads, or its row is removed."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: open
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
  - id: F25
    status: resolved
  - id: F26
    status: resolved
  - id: F27
    status: resolved
  - id: F28
    status: resolved
  - id: F29
    status: resolved
---

### [BLOCKING] Tests still stand in for repository modules

**Location:** `internal/gatecli/farmattempt_test.go:98`

**Issue:** The parent ruled the prior finding in scope, and the fixer report gives it no disposition.
`scriptedLease`, `scriptedTree`, `trackedLease`, `scriptedLeaser`, `scriptedFarm`, `socketFarm` and `connectCaller` are all still there,
and the round's fixes added rows over several of them.
`PATTERN-test-stand-ins` says an interface the module under test declares does not make its fake the module's own.

`lym gate test --tier 0 --tier 1` over `farmlisten`, `farmserve`, `farmwire`, `gatecli`, `gaterun`, `gitrepo` and `gateslot`
passed in this round (1787 passed, 0 failed, 1 skipped).

## Rejected

- Hand-passed flags that name caller-side paths, such as `-modfile`, `-pgo` or an absolute `-coverprofile`, still reach the farm.
  An absolute `-coverprofile` would leave no file on the caller.
  The in-repo caller that adds such a flag, red-first, now stays local in both its forms.
  What is left needs an unusual hand-typed flag, which is below the BLOCKING bar of an incremental round.
- `gitrepoPinnedRunBoundMethods` also gained `WriteWorktreeTar`, `ExcludePatterns` and `InitEmpty` with no `Loosened-Check:` trailer; only `HasUncommittedChanges` and the raw-site count have one.
  The plan asks for these entries, and the gap is below BLOCKING.
- `HasUncommittedChanges` is a local read through the git CLI, against the go-git preference of `PATTERN-gitrepo-client-boundary`.
  The package already pins CLI reads, and its doc states why this one cannot use go-git's status as is.
- The fixer report's intermittent failure of `TestFarmRunMatchesLocal/PrebuiltCarriesTheCallersIdentity` may come from the listener's drain reading `gate.yaml` mid-write.
  The cause is unconfirmed, it did not show in this round's run, and the drain's read is not a hunk the fixes changed.
- Focus questions with no defect left: the runner mode word is declared once, `internal/gatecli/doc.go` names the keys in full, and a repeat refusal logs at Debug.
  An oversized run request falls back, a farm lost during the upload refuses the lease, and an empty run end keeps the buffered output.
  The exclude patterns, guard settings, lost-connection cleanup and drain before replacement each have a test.
