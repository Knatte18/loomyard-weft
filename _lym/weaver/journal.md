## Batch 01-parked-ports-by-boot, attempt 1

Card 1 is committed. lymnet is its own Go module, so compile checks run as `go -C lymnet vet ./peerengine`.
Approve now reads the setup records itself (ReadSetupRecords) and returns an error for a malformed one;
dropFreedParks ignores such an error and frees nothing.
A re-approval with a fresh offer token on a farm-user machine is a key change that moves every port of the peer,
so a test that approves a peer twice keeps one token per peer name.
Cards 4, 5 and 9 add the Windows record and read Dirs.SetupRecordDir and Dirs.BootIDFile.

Reads:
- `lymnet/peerengine/record.go`: the record types and the approve, revoke, keep-off and serve verbs, with pinHubs and withRevokedPorts
- `lymnet/peerengine/setuprecord.go`: SetupRecord, ReadSetupRecords, readBoot, parkFreed, dropFreedParks and parkedWayForward
- `lymnet/peerengine/setup.go` lines 225-334: renderSetupScript, whose last step writes the peer setup record

## Batch 02-policy-public-keys, attempt 1

policyOf stores each peer's key as authorizedKey returns it (type and data alone), not as the offer made it:
a raw copy put an offer's trailing option and second line into the policy and so into the root-run setup script,
which TestPeerSetupScriptHoldsEachPeerToItsForcedCommandAndPorts refuses. That test's expected policy now holds public_key.
The record itself still holds the raw key.
The authorized-key line format now exists twice: KeyLines (policy.go) and authorizedKeysText (setup.go).
The card that stops the setup script writing authorized_keys should delete authorizedKeysText.
SyncPolicy and HasFarmUser have no production caller yet; peercli still does its own user.Lookup of the farm user.

Reads:
- `lymnet/peerengine/policy.go`: PolicyPeer, policyOf, KeyLines, HasFarmUser, SyncPolicy, writePolicy
- `lymnet/peerengine/setup.go` lines 105-160: shellQuote, authorizedKey, authorizedKeysText, sshdDropInText
- `lymnet/peerengine/setup.go` lines 234-314: renderSetupScript, the peer setup script's steps
- `lymnet/farmserve/modes.go`: mode words, RunMode and its doc, runEntryMode, runKeysMode, serveOptions and the -test- flags
- `lymnet/farmserve/entry_integration_linux_test.go`: entryFlags, the keys mode's test and the entry's test
- `lymnet/testkit/farmkit/probes.go`: PolicyFile, PeerPolicy, ProbeFlags, ProbeFlagsWithPolicy

## Batch 04-root-step-scripts, attempt 1

WriteRootSteps(dirs, RootSteps) writes both scripts. RootSteps.Port is a string, as Record.SetupPort returns it.
The caller fills Packages (empty for now), HubRecords and HubPathKey from lym's own names; with either hub field empty the Windows script skips its hub check.
approveWithKeySuffix was not deleted: TestKeyLinesHoldEachApprovedPeerToItsForcedCommandAndPorts in peerengine_test.go still uses it, so it moved there from setup_integration_test.go.
The gate fixer shortened the Windows script's logon command and put it in the batch variable lymlogon, because the registration line passed 8191 characters.
The fixer also added farmWatchMode in setup.go, since the guard forbids a peerengine import of farmwire. It repeats farmwire.WatchMode and no test holds the two equal.
The Windows script is not run on Windows anywhere; only its text is tested.
windowsHostPath(distro, linuxPath) in setup.go builds the \\wsl.localhost path of a file. It is unexported, so the card that prints the Windows script's path needs an exported form.
checkWindowsSteps caps neither the Distro nor the User length, so a very long name could push the run-once line past 8191 characters.
gatecli still holds its own Windows script until the hub-side card.
SyncPolicy and HasFarmUser still have no production caller, and peercli still does its own user.Lookup.

Reads:
- `lymnet/peerengine/setup.go`: RootSteps, WriteRootSteps, renderSetupScript, keysWrapperScript, sshdDropInText, installServerScript and scriptBuilder
- `lymnet/peerengine/windowssetup.go`: renderWindowsSetupScript, the logon command, encodePowerShellCommand and the Windows script constants
- `lymnet/testkit/farmstart/sshdinit_linux.go` lines 312-400: mountHostParts with the /usr tmpfs and installLogin with the keys command
- `lymnet/testkit/farmkit/peers.go` lines 41-70: SetupSSHD, which reads the drop-in, keys wrapper and login out of the written peer setup script

## Batch 04-root-step-scripts, attempt 2

Attempt 2 deleted approveWithKeySuffix, which attempt 1 had moved into peerengine_test.go.
Tests now approve a farm-user peer with approveFarmPeer(t, dirs, peer, token, hubs...) and read the key with offeredKey(t, token).
TestKeyLinesHoldEachApprovedPeerToItsForcedCommandAndPorts builds gamma's offer inline, with an option and a second key line after its key.
Everything the attempt-1 journal lists still holds.
The Windows script is tested only as text, farmWatchMode repeats farmwire.WatchMode, windowsHostPath is unexported, and gatecli keeps its own Windows script.

Reads:
- `lymnet/peerengine/peerengine_test.go` lines 37-140: test helpers machineDirs, setBoot, writePeerSetupRecord, offerToken, approveFarmPeer, offeredKey, decodeLogonCommand
- `lymnet/peerengine/peerengine_test.go` lines 300-360: the KeyLines test and the start of TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot

## Batch 05-held-forward-under-sshd, attempt 1

farmstart.SSHD now has Binds (container directory to host directory), which only the held-forward test sets.
The entry's forward word now runs holdForward in lymnet/farmserve/entry.go, rereading the policy each minute
(-test-policy-recheck beside -test-root shortens it). entry.go is listed in unboundedWaitFiles.
On the farm machine the sshd tests skip and the gate reruns them locally, so a SKIP line in a farm log is not a gap.

Reads:
- `lymnet/farmserve/entry.go` lines 24-128: RunEntry, holdForward and hubPorts
- `lymnet/farmserve/sshd_integration_linux_test.go`: loginMachine, loginOffer, the login test and the held-forward test
- `lymnet/testkit/farmstart/sshd_linux.go` lines 38-100: the SSHD options, StartSSHD, Dial and ProxyCommand

## Batch 07-peer-service-mode, attempt 1

Card 7 is committed. `lym farm peer-service` runs `farmserve.RunPeerService` in lymnet/farmserve/peerservice.go.
RunMode dispatches it to runPeerServiceMode, which takes the full args and refuses any beyond the mode word.
The service makes the peers directory when it is missing, since it holds its lock and watch there.
A test that wants the service alone to write the policy file approves through a Dirs copy whose PolicyFile lies in a missing directory;
Approve itself writes the policy whenever the directory exists.
The test waits on the policy file by polling, since a watch event on the record can also wake the service.
peerengine.SyncPolicy and HasFarmUser now have a production caller; peercli still does its own user.Lookup.

Reads:
- `lymnet/farmserve/modes.go` lines 28-34, 207-245: mode words, RunMode dispatch and refuseUnknownMode
- `lymnet/peerengine/policy.go` lines 154-191: HasFarmUser and SyncPolicy
- `lymnet/farmserve/connection.go` lines 150-215: the watch.Watch pattern of a policy recheck loop
- `lymnet/farmserve/sshd_integration_linux_test.go` lines 34-90: loginMachine, loginOffer and how a test approves a farm-user peer

## Batch 08-farm-process-units, attempt 1

Card 8 is committed; both card gate calls after the last edit passed (tier0 and tier1; tier2-4 did not run).
TestContract_TheRealSystemctlAnswersAsRecorded (tier3, by hand) was compiled but never run.
Callers wire farmserve.UnitStarts{Units: farmserve.UserUnitsOf(<os.UserConfigDir()>), Lym, StateDir: <peerengine Dirs.State>};
StartOutcome.PID is set only when the own-user server serves outside its unit, and a direct PeerService start always reads as started.
internal/machinecli still has its own spawnOwnUserServer for the later card to remove.
farmkit.Systemd records each command in its Calls field; an unseeded unit reads as not found, and daemon-reload changes nothing.
The recorded enable-linger refusal reads "Could not enable linger: Connection timed out", so code treats any failed enable-linger as refused.
Recording used a throwaway oneshot unit with no ExecStart, since removed, and toggled this machine's linger on and back to its earlier "no".

Reads:
- `lymnet/farmserve/units.go`: UserUnits (Keep, State, Start, KeepLinger), ErrNoUserBus, PeerServiceUnit, OwnUserServerUnit
- `lymnet/farmserve/unitstarts.go`: UnitStarts, StartOutcome, startOwnUserServer, startPeerService, ownUserServes, probeOwnUser
- `lymnet/testkit/farmkit/systemd.go`: the recorded systemd stand-in: NewSystemd, SetState, RefuseLinger, NoBus, Run, Calls
- `internal/machinecli/farmserver.go` lines 38-140: startOwnUserServer of machine start and the spawnOwnUserServer it still calls

## Batch 09-start-engine, attempt 2

Card 9 is committed; the card gate passed on tier0 and tier1.
LackingRootSteps takes distro (empty outside WSL) in place of the wsl bool, since the Windows step's command needs the distribution name.
RootStep names are the constants PeerSetupStepName and WindowsSetupStepName; the Windows command reads "run as administrator: <path>".
The peer script is lacking only in recorded farm-user mode, so a farm-user machine with a recorded own-user mode still has the script written but not named.
storeSetupDestination records SSHPort only when none is held, so a later offer with another port no longer moves it; peercli's offer note on a moved port never fires until the next cards rework it.
MissingPackages now lives in lymnet/peerengine/packages.go; the error reads "read the dpkg status: ..." without the farmserve prefix.
Start is in lymnet/peerengine/start.go, its test in start_test.go; no production caller of Start, RecordPeerServiceStarted or LackingRootSteps yet.

signature change: lymnet/peerengine#LackingRootSteps: func LackingRootSteps(dirs Dirs, record Record, wsl bool) ([]RootStep, error) -> func LackingRootSteps(dirs Dirs, record Record, distro string) ([]RootStep, error) (the Windows step's command is the distribution's \\wsl.localhost path, which needs the distro name; an empty distro means no WSL)

Reads:
- `lymnet/peerengine/start.go`: StartRequest, StartResult, RootStep, Start, LackingRootSteps, RecordPeerServiceStarted
- `lymnet/peerengine/setup.go` lines 128-175: Record.SetupPort, normalizePort, destinationPort and storeSetupDestination
- `lymnet/peerengine/start_test.go`: the start test's StartRows and LackingRows tables over machineDirs

## Batch 10-peer-start-verb, attempt 1

Cards 10 and 11 are committed; the card gate and the batch gate passed on tier0 (tier1 to tier4 did not run).
runStart is in internal/peercli/start.go with wslDistro, rootStepsNote and lackingRootSteps; its test is internal/peercli/start_test.go.
deps gained wsl, operator, units, tailnet and hostName; units is a func returning (farmserve.UserUnits, error).
setupNote(d, dirs, record, farmUserPending) names lagging root steps with `lym peer start` as the way forward and is "" when none lags.
approve, revoke and offer pass farmUserPending true, so a farm-user machine that never ran start names its peer setup script;
keep-off and serve pass false, so a never-started farm-user machine gets no note there, which the keep-off no-note row needs.
The harness machine reports address 100.64.0.7 and host name <machine>.lan; newHarness has a recorded systemd stand-in and unit directory.
A test that starts an own-user machine calls h.startServing, which seeds the farm server unit active so no start probe or spawn runs.
A refused own-user server start returns an error envelope with the peer fields; the peer service start is recorded before it.
runOffer no longer notes a moved sshd port; a farm-user --ssh with another port than the recorded one is refused naming --ssh-port.
The hub-record shell pattern is a constant in start.go and repeats gatecli's farmHubRecords until the hub-side card removes that script.

Reads:
- `internal/peercli/start.go`: runStart, keepAndStart, wslDistro, rootStepsNote and lackingRootSteps
- `internal/peercli/verbs.go` lines 51-95: policyNote, setupNote and farmUserNote, the notes of the granting verbs
- `internal/peercli/verbs.go` lines 108-260: runOffer, recordedPort, offerDestination and tailnetAddress
- `internal/peercli/cli_test.go` lines 37-100: harness and newHarness with the systemd stand-in, unit directory and fixed address
- `internal/peercli/start_test.go`: TestPeerStart rows and the start, startServing and callsHolding helpers

## Batch 12-machine-start-units, attempt 1

Card 12 is committed; the card gate passed on tier0 and tier1 (tier2-4 did not run).
machinecli deps now hold units (func returning farmserve.UserUnits) and stateDir (func returning the peer state directory) in place of farmServer.
startPeerService and startOwnUserServer in internal/machinecli/farmserver.go share unitStartsOf, which reads the peer record, the units and the state dir; a failure there is the failed outcome of the step.
startResult.PeerService is the peer service's outcome, json peer_service.
newStartDeps builds a farmkit.Systemd kept in startCalls.systemd, units over a temp directory, and a temp state dir.
The direct and unit start rows live in farmserve's own test; machinecli's test seeds unit states through Systemd.SetState.
lymdirs.OwnFarmStartLogName now has no production caller in internal/machinecli; the gate did not object.

Reads:
- `internal/machinecli/farmserver.go`: startOwnUserServer, startPeerService, unitStartsOf, readPeerRecord and the startFarmServer outcome type
- `internal/machinecli/cli.go` lines 41-175: the deps seams and productionDeps wiring of units and stateDir
- `internal/machinecli/start_test.go` lines 121-210: newStartDeps with the systemd stand-in, units and state dir

## Batch 13-hub-drops-windows-script, attempt 1

Card 13 is committed; the card gate passed on tier0 and tier1 (tier2-4 did not run).
gatecli no longer renders or writes a Windows script; updateFarmMachine(dir, change) writes the record alone.
farmInstallCommand(packages) in farmlacking.go returns the backticked `sudo apt-get install --no-install-recommends <packages>`;
pair's lacking line and farmLackingWarning both use it, followed by "in its distribution".
farmLackingNotice dropped SetupScript; an earlier build's notice with setup_script still decodes and warns (a subtest holds it).
The pair envelope has no setup_script. Unreachable, refused and unasked farm machines get the line "Run `lym peer start` in the farm machine's distribution ...".
Remaining "peer setup script" wording in gatecli (farmpeer.go peerCause, farmssh.go entryFailure and askFarmPort) names the peer script and stays for a later card.
docs/overview.md lines about `lym gate farm pair` writing the farm machine's setup script and pattern/PATTERN-gate-farm.md were not in the card's targets and still say so.
The gate's cold fixer only split comment lines into one sentence per line.

signature change: internal/gatecli#writeFarmMachineSetup: func writeFarmMachineSetup(stateDir, hubPath string, target sshTarget, destination string, packages []string) error -> func writeFarmMachineSetup(stateDir, hubPath string, target sshTarget, destination string, packages []string) error (built as declared; listed only because the old signature returned a script path and packages)

Reads:
- `internal/gatecli/pair.go` lines 230-355: runFarmPair's write of the record, the probe switch with the setup, lacking and default lines, and the envelope
- `internal/gatecli/farmmachine.go` lines 45-100: writeFarmMachineSetup and updateFarmMachine over the farm machine record
- `internal/gatecli/farmlacking.go`: farmLackingNotice, farmLackingWarning and farmInstallCommand
- `internal/gatecli/farm_test.go` lines 775-900: TestWriteFarmMachineSetup over the record, and TestFarmLackingWarning

## Batch 14-way-forwards-name-peer-start, attempt 1

Card 14 is committed; the card gate passed on tier0 and tier1 (tier2-4 did not run), and so did TestPeerLinkDecidesWhichRunsReachAFarm by hand.
Refusals now name `lym peer start`; a newer-lym refusal names the peer setup script that `lym peer start` writes and prints.
noRootRefusal and prepareRAMRoot name netdirs.WindowsSetupScriptName run as administrator.
machine.provision names `sudo apt-get install --no-install-recommends <packages>` built from the lacking list.
resolveSSHTarget gained a `lym peer start` step before its pair step.
farmkit's setPeers now revokes and re-offers a held peer whose destination differs from the approval's;
before, a re-approval by name kept the old destination and TestPeerLinkDecidesWhichRunsReachAFarm failed at tier1 (batch 1's helper change).
TestPeerVerbs needed no edit: unlinkedWayForward already named `lym peer start`.
Remaining "peer setup script" text in comments of peercli, lymdirs, netdirs and farmkit describes the script itself and stays.

Reads:
- `lymnet/farmserve/peers.go` lines 60-120: connection.admit and its refusal per admission
- `internal/gatecli/farmssh.go` lines 132-153: resolveSSHTarget
- `internal/gatecli/farmssh.go` lines 262-299: askFarmPort
- `internal/gatecli/farmssh.go` lines 358-411: sshRefusal and entryFailure
- `lymnet/testkit/farmkit/peers.go` lines 127-165: setPeers, which approves a record's peers for tests

## Batch 15-farm-docs, attempt 1

Card 15 is committed; the card gate passed on tier0 (tier1 to tier4 did not run). Docs only, no code touched.
docs/gate-farm.md now describes `lym peer start`, the Windows script `lym-farm-setup.cmd` with the `lym farm logon` task, the keys command and the units.
docs/gate-farm.md still says in a few places "the setup script" for the peer setup script (the Moving a root-paired farm section and the reaching-away passages); they read correctly in context.
The doc says the farm's `packages` word names `sudo apt-get install --no-install-recommends <packages>`, per the packages decision (RootSteps.Packages empty until D13).

Reads:
- `docs/gate-farm.md`: the farm setup doc, edited in its opening, Pairing, Peers, Serving peers as your own user and Moving sections
- `lymnet/peerengine/windowssetup.go` lines 17-138: the Windows script's constants, logon command and numbered steps
- `lymnet/peerengine/setup.go` lines 307-403: renderSetupScript, the peer setup script's steps
