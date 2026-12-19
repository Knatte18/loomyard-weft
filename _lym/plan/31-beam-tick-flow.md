# Card 31 — beam-tick-flow

**Create:**
- `plan:internal/beamcli#TestHubDobbyDeps_TickFlow` -> `func TestHubDobbyDeps_TickFlow(t *testing.T)`

**Delete:**
- `internal/beamcli#TestHubDobbyDeps_TicksStartThePrimesPushersAndRunEveryModule`
- `internal/beamcli#TestHubDobbyDeps_PrimeTickEnsuresRelay`
- `internal/beamcli#TestHubDobbyDeps_WaitReminders`
- `internal/beamcli#TestHubDobbyDeps_WaitReminderPostReachesTheSlackRelaySignedAsTheDobby`
- `internal/beamcli#TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick`
- `internal/beamcli/dobbynoticestamp_integration_test.go`

**Uses:**
- `internal/beamcli#startCreelDaemon`
- `internal/beamcli#startPrimeOrch`
- `internal/beamcli#orchMailHub`
- `internal/beamcli#postedMails`
- `internal/beamcli#journaledPosts`
- `internal/beamcli#landingHub`
- `internal/beamcli#hubDobbyDeps`

**After:**
- `27-beam-rig`

**Intent:**
Add `internal/beamcli`'s `tier1` dobby tick flow over the rig card 27 made (D4): pushers, relay, reminders, Slack post, and run settings read once.

`TestHubDobbyDeps_TickFlow` goes in `internal/beamcli/dobbydeps_integration_test.go`, over one hub, creel daemon and prime orch from the rig, ticking the dobby's deps from `hubDobbyDeps`:
- the prime's tick starts its pushers and runs every module;
- the prime's tick ensures the relay, and a run's lines go out through the relay signed and stamped;
- a wait reminder is posted, and its post reaches the Slack relay signed as the dobby;
- one tick reads the board's run settings once, however many runs it judges.
Each step asserts what the rig records: the pushers started, the mail and journal the daemon holds, the posted notices, and the board reads counted.
It holds the cases of the five deleted tests and of `TestHubDobbyDeps_RunLinesGoOutThroughTheRelay`, the one test of `dobbynoticestamp_integration_test.go`, whose helpers card 27 moved, so that file is deleted.
`TestHubDobbyDeps_PushSummary…`, `TestHubDobbyDeps_PrimeTidyShuttle` and the package's other `tier1` dobby tests stay for card 34 to judge.
The flow stays `tier1`, the lowest tier a real hub and creel daemon run in.

**ImpactSummary:** Test-only inside `internal/beamcli`'s `tier1` files: six tests fold into one flow and one emptied file goes; no production file or other package changes.
