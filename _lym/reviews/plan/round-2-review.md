---
verdict: BLOCKING
findings:
  - id: F14
    severity: BLOCKING
    class: scope
    location: _lym/plan/07-farm-server-policy.md#internal/farmserve#scheduler.report
    summary: "Card 7 gives scheduler.report a peer parameter that filters holders and queued entries by the caller key prefix <peer>/. Existing callers of report() in tests the card does not list no longer compile, and the listed ones read holders whose caller key (hub) the filter hides. The card's batch gate then fails to build or asserts on an empty list."
    fix: "In card 7, add two targets to the Edit list: internal/farmserve#TestAnUpdateThatArrivesBrokenIsGivenUp (update_test.go, calls u.sched.report().Hold) and internal/farmserve#leasedSession.checkCleanedUp (runsession_integration_linux_test.go, calls s.sched.report().Holders and expects none); both are in package farmserve like the scheduler. Checked with lym loom validate-plan --overlay: the baseline run with {} and the run with card 7's two lines added both report ok true and no blocking finding. In the Queue report paragraph, state the rule for existing callers: scheduler.report(peer) with an empty peer returns the whole farm unfiltered, the farm's slots with no subtraction and every holder and queued request, as a zero peerShare has no cap; production passes the connection's peer, never empty because checkServable refuses an empty Peer; every existing call passes an empty peer and keeps its assertion unchanged. Name those calls: the report calls inside TestScheduler (TheReportListsHoldersAndQueuedRequests holds its run under the caller key hub, scheduler_test.go:328), TestEndRunKeepsTheLeaseOnlyWhenTheDirectoryWasEmptied (connection_test.go:119, caller key from connectionOn), TestAnUpdateThatArrivesBrokenIsGivenUp and leasedSession.checkCleanedUp. Unverified: that each of those tests still fails when the code it covers breaks; the fix leaves their assertions as they are."
prior:
  - id: F1
    status: resolved
    answer: "Card 7's Intent now states what -test-policy skips (the operator's policy file) and its bound (honoured only beside -test-root). Every farmkit.ProbeFlags caller passes -test-root: ConnectFarm (farmkit.go:296), the farmserve update, handoff, ramroot restart-script and probe tests, the gatecli rig and farm_integration tests, pair_integration (line 133), farmlisten/server_linux_test.go:45."
  - id: F2
    status: resolved
    answer: "The rig's servers read farmkit.Pairing (farmrun_integration_linux_test.go:340), and ProbeFlags' policy approves farmkit.Peer for farmkit.Origin, so every tier1 farm test stays admitted. No tier1 test runs a server on a pairing gatecli writes: sshPairing points pair at a loopback port where nothing listens (pair_integration_linux_test.go:705), so pair's probe finds the farm unreachable and runFarmPair never reaches startFarmOverSSH. Every other hand-built pairing literal (serve_test.go, update and handoff integration tests, pair_integration lines 118, 608, 616) is in card 7's list. Card 10 builds its policies from farmkit.Peer and farmkit.Origin as the rig's servers do."
  - id: F3
    status: resolved
    answer: "Card 7 now lists treeStoreItems, buildStoreItems, newTreeStore, newBuildStore and the three store-layout tests, and farmRig.seeTheWorktree for the trees glob at farmrun_integration_linux_test.go:1083. The grep of every reader of FarmTreeStoreDirName, FarmBuildStoreDirName and FarmTreeListName in internal finds no other walk or test reading the layout; the other newTreeStore calls use the key ab, which works unchanged."
  - id: F4
    status: resolved
    answer: "The design is now sound: scheduler.report keeps only this peer's holders and queued entries and subtracts other peers' holders from Slots, and connection.queueReport caps Slots at the peer's cap. Against internal/gateslot/chooser.go (farmHasFreeSlots, farmWait) a peer with a free cap reads free slots and sees no other peer's worktree. The fix's signature change broke existing callers; F14 carries that."
  - id: F5
    status: resolved
    answer: "Revoke and SetServing take farmUser, and PolicyNone covers a machine that only sends runs, so no setup script is named there. Each branch is reached by a CLI verb on a farm-user, own-user or send-only machine, and TestPolicyFileFollowsEveryChange has a row for each."
  - id: F6
    status: resolved
    answer: "Card 7's Admission paragraph now says pairing.Peer is the sender's own claim and names D5's forced command as the bound."
  - id: F7
    status: resolved
    answer: "Card 7 now has measure and grantHeads pick the same request, and scheduler.measure joins the Edit list. Lines 106 and 108 of the card read slightly differently on whether a cap-eligible request whose slots do not fit blocks those behind it; line 108 settles it as blocking, and the implementer can follow that."
  - id: F8
    status: resolved
    answer: "Card 9's farmStartScriptPath names the script <InstallDir>/<peer>/<prefix><hub>, and renderInstallProgram joins the Edit list. The start script reads its install directory from a value filled into it, not from its own path (pair.go startScriptRun), so a per-peer subdirectory breaks nothing there."
  - id: F9
    status: resolved
    answer: "Card 9 puts the peer check after the config load and before the empty-Farm.SSH check; in farmssh.go the load is at line 588 and the empty check at line 595, so the order is reachable."
  - id: F10
    status: resolved
    answer: "Card 5 now lists the FieldNames rows TestDecodePairing gains."
  - id: F11
    status: resolved
    answer: "Card 7 states that serveRuns sends the first queue report before any lease is answered and that offersSlots keeps the Hello's farm-wide count."
  - id: F12
    status: resolved
    answer: "Card 7 states pairings.go's new file header."
  - id: F13
    status: resolved
    answer: "Card 4 states its tier0 estimate, and the overview's tier0 budget line names card 4."
---

### [BLOCKING] scheduler.report's new peer parameter breaks existing callers card 7 does not list

**Location:** `_lym/plan/07-farm-server-policy.md#internal/farmserve#scheduler.report`

**Issue:** Card 7's Queue report paragraph makes `scheduler.report` take the peer name and keep only the entries of callers whose key starts with `<peer>/`.
The scheduler's current zero-argument `report()` has callers the card names only in part.
`internal/farmserve/scheduler_test.go` calls it inside `TestScheduler` at lines 139, 146, 220, 236, 243, 260 and 328.
`update_test.go:339` calls it in `TestAnUpdateThatArrivesBrokenIsGivenUp`, and `runsession_integration_linux_test.go:130` in `leasedSession.checkCleanedUp`.
`connection_test.go:119` calls it in `TestEndRunKeepsTheLeaseOnlyWhenTheDirectoryWasEmptied`.
Card 7 lists `TestScheduler` and the connection test, but it does not say how their `report()` calls change.
It lists neither the update test nor `checkCleanedUp`, so the package does not compile once the signature changes, and the card's batch gate fails at build.
The listed tests would also break if they passed a peer: their runs sit under the caller keys `hub` and `hub#<n>`, which the `<peer>/` prefix filter hides.
`TheReportListsHoldersAndQueuedRequests` would then see no holder, and `checkCleanedUp`'s check that no holder remains would pass whether or not the code releases the run.

## Rejected

- Card 7's `-test-policy` bound (focus 1): not a defect.
  A farm-user login that writes the server's argv can also pass `-test-root`, so the `-test-root` condition does not stop that login.
  The farm user's key has no forced command and so already gives a shell as the farm user, and the card states that D5's forced command is the real bound, in its Admission paragraph.
  The flags add no reach beyond what that shell already gives.
  The Intent's sentence reads as if `-test-root` were the bound against a login; that wording is not blocking.
- The overview's "One batch" decision (focus 2): not raised, since an incremental round raises only BLOCKING findings on a changed hunk and this is not one.
  `internal/batcher/doc.go` says the plan does not decide batching, so the statement cannot be enforced by the plan.
  It is also not needed: every hand-built pairing that reaches a real server is updated in card 7, and no tier1 test sends a pairing `gatecli` writes, so card 7's `checkServable` refusal passes its own gate.
- `runFarmPair` with `--ssh` on a hub that approves a peer but names no `gate.farm.ssh` (focus 7): not raised.
  The peer choice is made on the loaded config before `--ssh` is written, so a first pairing may print the peer cause instead of the start line.
  That is a later-call correction, not a gate failure or a data loss.
