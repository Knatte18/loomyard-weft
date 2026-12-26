# Fix the causes of nine tests that failed only now and then

The landing commits on `main` since 2026-12-12 list tests that failed and then passed when run again on the same head.
This change fixes nine of them.
Two of the causes are faults in production code.

The lists hold no failure text, so each cause is read from the code, not reproduced.

## Faults in production code

- **`internal/slackengine`, `TestSocketHolder/ABlockedHintWriterStallsNeitherTheAckNorThePing`, listed twice.**
  The socket holder wrote a hub's resync hint and only then stopped owing it.
  A resync owed during the write was dropped with the old one.
  `payOwed` now drops the debt before the write and owes it again when the write fails.
  The test now holds the first write open, so it meets the race on every run.
- **`internal/battencli`, `TestHubCatchUpFlow_PushesTheScopeAndHandsOwedPushesToThePusher`,
  case "An unreachable prime origin hands the prime to the pusher and still pushes the pair", listed once.**
  The case waits 5 ms for a lock.
  `AcquireWriteWithin` in `internal/lock/oslock` made no attempt when that wait ran out first,
  and reported a free lock as held.
  It now tries once before it starts to wait.
  A new row in `TestAcquireWriteLockWithin` takes a free lock with no wait left.
  `AcquireWithin` in `lymnet/internal/filelock` had the same fault and is fixed the same way,
  though no listed test traces to it.

## Races in tests, each listed once

- **`internal/creelengine`, `TestScheduler_Injects/PersistingStallIsToldOnceToALaterWaiterAndEachChangeOnce`.**
  The queued inject wakes the delivery worker, whose own reading could reach the waiter
  before the test looked for an early note.
  The pane read now waits until the test has looked.
- **`internal/gatecli`, `TestRunBuild/ABuildThatOutlivesItsTimeout`.**
  A real 200 ms timeout could end the build before its shell had counted the run.
  `execution` has a new field `buildClock`, and the test's clock stands still until the run is counted.
  Production leaves the field nil and keeps its clock.
- **`internal/gatecli`, `TestFallbacksOverAScriptedFarm`,
  case "a kept-off row whose rerun on the farm still skips a test it cannot select fails".**
  The test expected the second request to name one second,
  which holds only while the first attempt runs for at most a second of real time.
  It now expects the time the first attempt's record holds, in whole seconds rounded up,
  and requires that time to be above zero and within the duration of the call.
- **`internal/gitexec`, `TestRun_RemoteBounds`,
  case "a deadline at or under the stall bound kills a silent remote once, at the deadline".**
  The deadline fired once the count file existed, which is before the shell writes the count into it.
  It now fires once the count is written.
- **`internal/testkit/testmain`, `TestSnapshotProcesses_NamesAChildWorkingInTheDirectoryAndLeavesOutThisBinary`.**
  A new child's command line reads empty for a moment after the start returns,
  and the snapshot skips such a process.
  The test now waits for the child's command line first.
- **`lymnet/peerservice`, `TestJoinedMachinesLinkAndNoOtherDoes/AKnownNameUnderANewKeyIsRefusedFromTheSameNode`
  and `TestJoinedMachinesLinkAndNoOtherDoes/ARelayThatReplaysAProofAndIsRefused`.**
  `freePort` let go of its port before the service bound it,
  so another parallel test or a connection could take the port.
  It now picks a port below Linux's default range for connections, free at all three loopback addresses,
  and never returns the same port twice in a process.

## Still open

- **`internal/loomcli`,
  `TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce/APlainProcessAfterItsPatience/fixture`,
  listed once.**
  A killed process gets 100 ms to disappear, which a loaded machine can exceed.
  The fix raises that time limit, which this change does not do.
  Filed as note `fixture-kill-wait-flake`.
- **`internal/slackengine`, `TestBridgeSend/RelaySettlesAcceptedMessagesBeforeAnyTakeAndPostsTheRest`, listed once.**
  No cause was found.
  The relay makes one bridge round at its start and the test never advances the clock to a later one,
  so any error in that round leaves the test waiting until its 10 s bound.
  The test also reads the machine's own peer links.
  Filed as note `bridge-first-send-flake`.

## Already fixed or removed on `main`

| Test | Listed |
| --- | --- |
| `internal/hubview` `TestRun/DevServeKeepsItsOwnPortAndTheDevMarks` | 8 |
| `internal/reedcli` `TestSmokeSelvage/SurvivesCtrlCAtIdlePromptAndKillsOnlyAForegroundJob` | 6 |
| `internal/testcover` `TestRunAlone/MemoryCapped` | 4 |
| `internal/viewcli` `TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds` | 3 |
| `internal/cardverify` `TestRunner`, the case of a raw line inside the tenter | 2 |
| `internal/shedverbs` `TestLoopIntegration_ChildTreeDiesWithLoop`, the case of a deliberate end that names its process | 2 |
| `internal/hubview` `TestRun/FailedReexecEndsTheServerAndAKeptIdentityServesAgain` | 1 |
| `internal/boardserve` `TestRun/WriteInFlightCompletesBeforeRunReturns` | 1 |
| `internal/shedverbs` `TestUntilStop_EnvelopeCurrency`, the case of a stale halt envelope | 1 |
| `internal/gaterun` `TestPrebuildLymKeyedBySource/EditedTestFileReusesTheBuild` | 1 |
| `internal/shuttleengine/claudeengine` `TestShellGuardDenies_PythonRowAsksTheHubOnAMatch/AllowedByTheHub` | 1 |
| `internal/viewcli` `TestViewHalts_HeaderSwitchesAndInboxActionsAct` | 1 |
| `lymnet/farmserve` `TestServerDialsTheNextCandidateAndFollowsAMovedListener` | 1 |
| `lymnet/peerservice` `TestTwoPeerServicesMeet…/RecordsOffersThatNeedApprovalAndGrantsNothing` | 1 |
| `lymnet/peerservice` `TestARelayConnectsTwoPeersThatReachOnlyIt/AnIntroductionOfABlockedMachineIsRefused` | 1 |

For `TestViewHalts_HeaderSwitchesAndInboxActionsAct` the fix is the likely one, since the list holds no failure text:
6c65d596b stopped the binary that its header check replaces from failing to start with "text file busy".

## To check by hand

- `AcquireWriteWithin` now takes a free lock even when the wait is zero.
  `HoldRecordsWriteLock` documented that a zero wait never tries, and its comment is corrected.
- `payOwed`: a failed write owes the hub again even when a read has meanwhile dropped the hub.
  The next read of the live hubs drops it once more.
- Not every commit that fixes `AcquireWriteWithin` in `internal/lock/oslock` or `payOwed` in `internal/slackengine`
  carries a `Root-Cause:` trailer.
- The kept-off case in `internal/gatecli/farmroute_integration_linux_test.go` takes its expected lease seconds
  from the record that the code under test writes.
  Check that bounding the recorded time by the duration of the call is enough.

## Merge danger

**Door:** two-way
**Blast radius:** locking
