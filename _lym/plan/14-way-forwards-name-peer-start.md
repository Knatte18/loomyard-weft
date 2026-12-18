# Card 14 — way-forwards-name-peer-start

**Edit:**
- `lymnet/farmserve#RunEntry`
- `lymnet/farmserve#connection.admit`
- `lymnet/farmserve#loadPairings`
- `lymnet/farmserve#probeNotRoot`
- `lymnet/farmserve#server.keepPeerRuns`
- `lymnet/farmserve#noRootRefusal`
- `lymnet/farmserve#prepareRAMRoot`
- `lymnet/farmserve#machine.provision`
- `lymnet/farmlisten#forwardCause`
- `lymnet/farmlisten#LymWaysForward`
- `lymnet/farmlisten#hub.swapBackAndReport`
- `internal/gatecli#peerCause`
- `internal/gatecli#askFarmPort`
- `internal/gatecli#sshRefusal`
- `internal/gatecli#entryFailure`
- `internal/gatecli#resolveSSHTarget`
- `internal/gatecli#runFarmStart`
- `internal/gatecli#farmStartCmd`
- `internal/peercli#unlinkedWayForward`
- `lymnet/farmserve#TestAdmitNamesTheShareOrTheCauseAndWayForward`
- `lymnet/farmserve#TestFarmEntryServesItsCommandWordsAlone`
- `lymnet/farmlisten#TestLeaseOfAFarmOfAnotherProtocolIsRefused`
- `internal/gatecli#peerLink.stayWithNoFarm`
- `internal/gatecli#peerLink.dropAnEarlierBuildsPairing`
- `internal/peercli#TestPeerVerbs`
- `lymnet/farmserve/doc.go`
- `lymnet/farmlisten/doc.go`
- `internal/gatecli/doc.go`
- `internal/peercli/doc.go`

**After:**
- `10-peer-start-verb`
- `13-hub-drops-windows-script`

**Intent:** D9: an approval no longer needs a root step, so no message names the peer setup script as the step after an approval; each names `lym peer start` on the serving machine, which prints the root step that machine lacks.

Every production message found by `grep -rn "peer setup script" --include=*.go internal lymnet cmd`, outside `lymnet/peerengine`'s own script text and comments, is reworded:
- a step after an offer and approval (`RunEntry`'s refusal of an unapproved peer, `connection.admit`, `loadPairings`, `peerCause`, `sshRefusal`, `forwardCause`, `unlinkedWayForward`) names `lym peer start` on that machine in place of the peer setup script;
- a missing directory or farm user a root step makes (`probeNotRoot`, `server.keepPeerRuns`) names `lym peer start` and the root step it prints;
- a newer `lym` the root step installs (`askFarmPort`, `entryFailure`, `runFarmStart`, `farmStartCmd`'s `Long`, `LymWaysForward`, `hub.swapBackAndReport`) names a signed release, or the peer setup script that `lym peer start` on that machine writes and prints;
- `resolveSSHTarget` names `lym peer start` on the farm machine in place of the setup script pair writes;
- a missing RAM root (`noRootRefusal`, `prepareRAMRoot`), which the hub-written setup script mounted, names `lym-farm-setup.cmd`, which `lym peer start` in the distribution writes and prints, run as administrator;
- `machine.provision`'s lacking-package refusal, which named the setup script `lym gate farm pair` writes, names `sudo apt-get install --no-install-recommends <packages>` in the farm's distribution, as card 13's pair line does, and its doc comment's package sentence follows, as does the sentence of `farmserve`'s `doc.go` saying the setup script installs the named packages.
Those three were found by `grep -rn "setup script" --include=*.go internal lymnet cmd`, the wider search beside the first.
Each keeps its other wording and its way forward's shape.
The package docs that describe these messages follow.

Tests asserting the old text, found by `grep -rn "peer setup script\|setup script" --include=*_test.go internal lymnet cmd`, want `lym peer start`:
`TestAdmitNamesTheShareOrTheCauseAndWayForward` (tier0), the entry test's `APeerThePolicyLacks` row (tier1), `TestLeaseOfAFarmOfAnotherProtocolIsRefused` (tier0), the peer-link test's `stayWithNoFarm` and `dropAnEarlierBuildsPairing` checks (tier1), and `TestPeerVerbs`' list row (tier0).

**ImpactSummary:** Wording of about fifteen refusals across farmserve, farmlisten, gatecli and peercli, and the six tests that assert it; no behaviour changes.
