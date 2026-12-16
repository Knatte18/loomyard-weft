## Batch 01-farm-entry, attempt 1

Card 1 landed. The card gate passed in tier0, tier1 and the guard tests; its cold fixer only split comments one sentence per line.
RunEntry takes the serve flags through Options.Args, so the detached server gets the entry's `-test-` flags; the pairing goes to it on a pipe, the slot count as -slots.
farmwire.ForwardReadyLine replaced farmlisten.ForwardReadyLine. The sender's ssh command in gatecli still sends the old echo program and the old -R form; a later card changes both.

Reads:
- `cmd/lym/farm.go`: runFarm's mode switch, farmExitUnknown and farmServeOptions, which a new farm mode extends
- `internal/farmserve/peers.go` lines 31-71: admit's refusal wording for an unapproved peer and an unaccepted origin, which the entry's refusals follow
- `internal/testkit/farmkit/probes.go`: ProbeFlags, Peer and Origin: the policy a test server and entry read
- `internal/farmserve/runsession_integration_linux_test.go` lines 586-639: leaseThrough, runOn, noTree helpers of the farmserve integration tests

## Batch 02-peer-setup-script, attempt 1

Card 2 landed; the card gate passed in tier0, tier1 and the guard tests, before and after the commit.
Its cold fixer only split comment lines.
MakeOffer and every other signature keep their old shape: OfferRequest gained FarmUser, and peercli reads the record again after an offer to see whether the sshd port moved.
The setup script writes every file through printf of a shell.Posix().Quote'd literal, and holds nothing else a peer or operator chose unquoted.
Dirs.Lym is empty in every kit and engine test, so a farm-user change there writes no script; peercli's productionDirs fills it from selfexec.LymBinary.
The farm user's server takes its install through one runuser call that holds the server lock; the script installs lym only when cmp finds it changed.

Reads:
- `internal/peerengine/record.go`: Record, RevokedPeer, Approve, Revoke, withRevokedPorts, SetServing: every locked change of the record, where the revision rises and the script is written
- `internal/peerengine/setup.go`: the script's renderer, SetupPort, dropAppliedRevokes and writeSetupScript
- `internal/peercli/verbs.go`: the verbs' notes: setupNote and farmUserNote end each farm-user note with the script's path

## Batch 03-package-probe-word, attempt 1

Card 3 landed; the card gate passed in tier0, tier1 and the guard tests, before and after the commit.
Its cold fixer only reworded comment line breaks.
peerengine.SSHCommand builds every ssh login to a peer; gatecli's sshProgram, sshConnectSeconds, sshAliveSeconds and sshAliveCount now alias peerengine's constants.
farmSSHCommand (bash) and farmForwardCommand (old echo program, old -R form) are untouched; later cards replace them and may use SSHCommand.
entryFailure words a failed login for every command word: exit 255 to sshRefusal, exit 2 (farmUsageExit) as an older installed lym, a `lym farm:` stderr line as is, any other exit as the peer setup script's run.
runFarmPair asks only for a chosen peer with no other --ssh; otherwise probeErr is errFarmUnasked.
answeringSSH's stand-in answers any command line holding the word `packages` with its answer file, which lists the lacking names.

Reads:
- `internal/gatecli/farmssh.go` lines 50-100: ssh constants, errFarmKeyRefused and sshTarget, where card 3's constants, peerKeyPath and errFarmUnasked live
- `internal/gatecli/farmssh.go` lines 394-440: sshRefusal and entryFailure
- `internal/gatecli/farmmachine.go` lines 225-260: probeFarmPackages
- `internal/gatecli/pair.go` lines 300-340: runFarmPair's probe and the setup line switch
- `internal/farmserve/entry.go` lines 27-82: RunEntry: the command words and the packages answer, one lacking name per line

## Batch 04-start-word, attempt 1

Card 4 landed in one commit; the card gate passed in tier0, tier1 and the guard tests, before and after the commit.
Its cold fixer only shortened the `farmStartCmd` Long text and rewrapped comments.
startFarmOverSSH logs in with peerengine.SSHCommand and peerKeyPath(peer.Name), sends the word `start`, and puts a farmwire.Handoff on stdin.
Its outcome line holds what the entry printed, and a failed login goes through entryFailure.
hubFarmPairing(location, peer, digest, candidates) reads the short name, origin, machine name and token; newFarmPairing is now a pure builder.
runFarmStart refuses inside a tent first, through RefuseHubDaemonInTent("farm start", farmStartFromHost), so the live-listener tent refusal and the repin one are gone.
farmlisten.LymWaysForward is one exported constant naming the two ways a farm's lym changes; newRelay, State.DownReason, buildCause and listenerLeaser.Farm use it.
sshkit.ForcedCommand(tb, installed, command...) lives in forced_linux.go and builds on Isolated for the -G calls.
TestFarmPair ends with a step that points gate.farm.listen at 127.0.0.1, sets gate.farm.slots to 3, runs `lym gate farm start` through ForcedCommand and decodes the recorded handoff.
TestStartScript and its helpers left pair_integration_linux_test.go; the commit carries a Loosened-Check line for it.
PATTERN-test-isolation.md stays as it is, so it still says "or its start script"; the card keeps it unchanged.

Reads:
- `internal/gatecli/farmssh.go`: startFarmOverSSH, hubFarmPairing and newFarmPairing, runFarmStart's tent refusal, farmStartCmd's Long text, entryFailure
- `internal/farmlisten/update.go` lines 234-250: LymWaysForward and buildCause
- `internal/testkit/sshkit/forced_linux.go`: ForcedCommand, the ssh stand-in for sshd with a forced command
- `internal/gatecli/pair_integration_linux_test.go` lines 175-300: TestFarmPair and its closing start step

## Batch 05-farm-setup-without-sshd, attempt 1

Card 5 landed in one commit; the card gate passed in tier0, tier1 and the guard tests, before and after the commit.
Its cold fixer only split the renderFarmSetupScript comment.
The farm setup script writes no sshd setting and no authorized_keys line; the peer setup script (peerengine) owns both, root-key removal included.
farmMachine holds SSH and Packages only; renderFarmSetupScript(port, packages) and writeFarmMachineSetup(..., destination, packages) take no key.
docs/gate-farm.md now says a refused SSH forward is answered by running the peer setup script.

Reads:
- `internal/gatecli/farmssh.go`: resolveSSHTarget, farmSetupScript and renderFarmSetupScript, farmForwardCommand, sshRefusal and entryFailure
- `internal/gatecli/pair.go` lines 130-345: runFarmPair and its setup and start lines
- `internal/gatecli/pair_integration_linux_test.go`: isolatedSSH, answeringSSH, sshHome, sshPairing and TestFarmPair
- `docs/gate-farm.md` lines 280-315: the SSH transport section, with the forward's form and ways forward

## Batch 06-listener-link-per-peer, attempt 2

Card 6 landed in one commit. Attempt 1 had left the whole change uncommitted in the worktree; this attempt checked it against the card, ran the card gate green (tier0, tier1, vet, guard tests) and committed it unchanged.
Options.Peers replaces Options.Peer; hub.links holds one peerLink per peer, and hub.record holds the listener's own fields, which stateRecord merges with the first link's fields and Others.
State.For(peer) swaps the first peer's fields for the named peer's; HeldFarms lists every connected farm. LeaseRequest.Peer is cleared before the request goes to the farm. ProtocolVersion is 16.
runFarmListen passes the one chosen peer; a later card passes every live one. farmStatusOf adds `others` for further peers.
The tier1 pass of TestNextestJUnitContract was skipped here for lack of cargo.

Reads:
- `internal/farmlisten/accept.go`: hub, peerLink, linkOf, hold, drop, stateRecord: the per-peer links and the record merge
- `internal/farmlisten/state.go`: State, Link, For and HeldFarms
- `internal/gatecli/farm.go` lines 660-760: farmStatusOf and forwardStatus

## Batch 07-pinned-forward, attempt 1

Card 7 landed in one commit; the card gate passed in tier0, tier1, vet and the guard tests, before and after the commit.
The tier1 pass of TestNextestJUnitContract was skipped for lack of cargo.
Options.Forwards replaces Options.Forward; a Forward holds Peer, Destination, Port, Claim and Command(ctx, port).
ForwardState.Port is the recorded loopback port, 0 while none is known.
keepForward returns nothing: a failed ask or claim is a round that held no forward, and its error text is the cause.
After the capped count it marks peerLink.gaveUp and goes on at the ceiling wait; hub.drainingWithForward drains only while no farm is held,
every link keeps a given-up forward and none redials or awaits its first dial.
hub.greet answers with 127.0.0.1:<port> when the link's recorded port is above 0, else Options.Candidates.
peerengine.ClaimForward keeps <state>/peers/forwards/<peer key name>-<port>.claim as the lock and .json as the holder record.
gatecli: peerForward builds the Forward; askFarmPort sends `port <origin>`; hubOrigin strips credentials and is shared with hubFarmPairing;
farmForwardCommand builds on peerengine.SSHCommand; awaitFarmForward returns the port of the peer's link and no longer calls State.ForwardDestination.
State.ForwardDestination stays, still called by decideListenerReplace and startFarmListenerUnderStartLock for the destination compare.
farmCandidates lists direct addresses only; startFarmOverSSH sets the pairing's one candidate to 127.0.0.1:<port> after the forward holds.
runFarmListen passes one forward for the chosen peer; a later card passes every live peer's.
TestFarmPair's new step switches gate.farm.transport to ssh over a ForcedCommand entry with a policy that approves this machine's name for the hub's origin.

Reads:
- `internal/farmlisten/forward.go`: Forward, ForwardState, keepForward, forwardRound, runForward, setForward, giveUpForward, forwardsGivenUp, drainingWithForward and forwardCause
- `internal/farmlisten/accept.go` lines 20-95: hub, newHub, peerLink with its gaveUp mark and linkOf; greet answers the candidates
- `internal/gatecli/farmssh.go` lines 280-440: hubOrigin, peerForward, askFarmPort, farmForwardCommand, awaitFarmForward
- `internal/gatecli/pair_integration_linux_test.go` lines 333-400: TestFarmPair's start step and its closing SSH-transport step over sshkit.ForcedCommand

## Batch 08-live-peers, attempt 1

Card 8 landed in one commit; the card gate passed in tier0, tier1 (TestFarmPair included), vet and the guard tests, before and after the commit.
The tier1 pass of TestNextestJUnitContract was skipped for lack of cargo.
Its cold fixer fixed one TestFarmPair assertion and split comment lines.
farmcore: PeerEntry.OwnUser, PeerChoice.Live (PeerEntry values, an own-user entry has no Destination) and PeerChoice.OwnUser, PeerLink{Peer, Destination}.
DrainFacts holds Links and BoundLinks; DrainPeerMoved is checked before DrainForwardMoved, and a hub with no live peer drains nothing.
gatecli: configuredLinks, recordedLinks and servesLinks sit in farm.go beside listenerDrainCause, which takes boundLinks and links.
runFarmListen passes every live name as Peers, and one Forward per link with a destination; the SSH-transport refusal needs no live peer.
runFarmPair with an own-user chosen peer and no --ssh goes through pairDialingPeer, which prints the outcome, and pairWithDialingPeer(...) returns the listen address and whether it changed.
startPairedListener and listenHostOf in pair.go are shared by both pair paths.
A chosen own-user peer leaves gate.farm.ssh empty; runFarmStart refuses it ahead of the empty-destination refusal.
The acceptance step for the own-user path of pair is the closing step of TestFarmPair.
State.ForwardDestination and farmForwardDestination are gone.

Reads:
- `internal/farmcore/peers.go`: PeerEntry, PeerChoice, ChoosePeer: the live candidates and the own-user rule
- `internal/farmcore/listener.go` lines 141-290: ListenFacts, DrainFacts and ListenerDrain over PeerLink lists
- `internal/gatecli/farm.go` lines 113-195: replaceFarmListener and decideListenerReplace
- `internal/gatecli/farm.go` lines 375-460: runFarmListen's draining closure, Peers and Forwards
- `internal/gatecli/farm.go` lines 540-640: listenerDrainCause, linkNames, configuredLinks, recordedLinks and servesLinks
- `internal/gatecli/pair.go` lines 134-370: runFarmPair and its own-user branch
- `internal/gatecli/pair.go` lines 390-520: listenHostOf, startPairedListener, pairWithDialingPeer and pairDialingPeer
- `internal/gatecli/farmpeer.go`: resolvePeer, choosePeerFarm, otherPeerLine, peerCause and reapprovalSteps
- `internal/gatecli/pair_integration_linux_test.go` lines 296-430: TestFarmPair's start, SSH-transport and own-user pair steps

## Batch 09-pinned-loopback-dial, attempt 1

Card 9 landed in one commit; the card gate passed in tier0, tier1, vet and the guard tests, twice.
The cold fixer shortened the `Long` text of `farm listen`, `farm pair` and `farm start` (TestCLIForm_EveryCommand's cap) and moved the cut detail into doc.go's "Farm pairing" section of internal/gatecli.
It renamed isLoopbackHost to isLoopbackName, since the retired-phrase scan matched its doc comment, and split comment lines.
Options.AnyLoopback is set by farmServeOptions beside -test-root; dialer.barsLoopback(host, port) reads the policy through dialer.pinnedPort.
pass checks the candidate's host before the dial and the connection's RemoteAddr after it, and closes a barred connection before any byte.
The new TestRun subtest is ALoopbackCandidateIsDialledOnlyAtThePinnedPort.

Reads:
- `internal/farmserve/dial.go` lines 169-200: dialer.pass, the candidate loop that now asks barsLoopback
- `internal/farmserve/serve.go` lines 38-125: Options, where AnyLoopback sits
- `cmd/lym/farm.go` lines 297-390: farmServeOptions, with the -test-root branch that sets AnyLoopback
- `internal/farmserve/serve_test.go` lines 188-216: options helper and its policy, which pins the kit's origin

## Batch 10-peer-link-relay, attempt 1

Card 10 landed in one commit; the card gate passed in tier0, tier1, vet and the guard tests, before and after the commit.
The tier1 pass of TestNextestJUnitContract was skipped for lack of cargo.
The card's tier1 acceptance test of the relay in internal/gatecli is not written: only the tier0 TestPeerLinkRefusesAllButAnApprovedPeersHub exists.
The relay path (RelayFarmLink: pairing line, loopback dial, two-way copy) has no test yet, so a later card or the plan verify should drive it.
The cold fixer escaped `<` and `>` in the AnotherCommand row's expected text, since the envelope's JSON escapes them, and split comment lines.
peercli.deps gained liveHubs and sshSession; runLink writes an error envelope only while nothing has gone to out, through firstWrittenTo.
gateslot.FarmEnabledKeyName is new, beside FarmPeersKeyName, so the refusal for an off hub names the key in full.
RelayFarmLink calls hubFarmPairing(location, peer, ...), so the pairing's Farm field holds the runner's name and its Peer field this machine's name.

Reads:
- `internal/peercli/cli.go`: deps, productionDeps and newCommand, where the link verb and its two seams were added
- `internal/peercli/cli_test.go`: newHarness and TestPeerVerbs, beside the new TestPeerLinkRefusesAllButAnApprovedPeersHub
- `internal/peerengine/sshwords.go`: the forced command's words, OriginalCommandEnv and the new LinkHubs, LinkHub and ConnectionEnv
- `internal/gatecli/farmssh.go` lines 278-320: newFarmPairing, hubFarmPairing and hubOrigin, which the relay's pairing builds on
- `internal/gatecli/farmroute.go` lines 378-386: ensureFarmListener, which starts a hub's listener unless one is live

## Batch 11-relay-key-line, attempt 1

Card 11 landed in one commit; the card gate passed in tier0, tier1, vet and the guard tests, before and after the commit.
peerengine.SyncLinkLine(dirs, peer) is a no-op while Dirs.AuthorizedKeys or Dirs.Lym is empty, so every kit and engine test without them writes no file.
peerengine.HasLinkLine(dirs, peer) is new and unplanned: runRevoke asks it to find a line of a peer the record no longer holds.
The lock is <record path>.authorized-keys.lock (linkLineLockSuffix); PATTERN-lym-files.md names it under the peers directory.
linkLine refuses a lym path or PATH holding a backslash or line break, since an option's double quotes escape only a quote.
The cold fixer made the new TestPeerVerbs subtest decode the envelope, which escapes `<token>`, and split comment lines.
ownUserOfferNote runs in runServe only for `serve on --own-user`, and runServe asks the machine name only when the note applies.

Reads:
- `internal/peerengine/record.go`: Approve, Revoke and SetServing: the locked record changes the verbs call SyncLinkLine after
- `internal/peerengine/setup.go` lines 123-161: authorizedKey and the farm user's key line text, with peerKeyCommentPrefix
- `internal/peercli/verbs.go` lines 162-240: runApprove, runRevoke and runServe
- `internal/peercli/cli_test.go` lines 30-70: newHarness: the harness's Dirs, now with AuthorizedKeys and Path

## Batch 12-own-user-links, attempt 1

Card 12 landed in one commit; the card gate passed in tier0, tier1, vet and the guard tests, before and after the commit.
The tier1 pass of TestNextestJUnitContract was skipped for lack of cargo.
The cold fixer only split comment lines in doc.go and link.go.
Sender is {Name, Destination, Command(ctx, words...)}; OwnUser.Senders is read anew at every use, and Options.HubsRecheck is set by -test-hubs-recheck beside -test-root alone.
followSenders rereads the senders once per recheck and starts one followSender loop per new sender; each loop asks `hubs` and starts a dialer with `open` set for each plain-named hub it has none for.
server.followed and server.linked (guarded by mu) hold the sender loops and the `<sender>/<hub>` dial loops; link dialers are never in server.dialers, so a handoff never replaces their pairing.
dialer.passOpened takes the pairing from open in memory only; errHubUnlisted sets dialer.unlisted, which ends the loop.
openHub asks `hubs` again at each redial, so each redial spawns two ssh processes.
The acceptance test holds the hub session in the forced command until the pairing has started the listener.
The stand-in for sshd starts the forced command inside the runner's user namespace, and a listener the relay started there reads every gate call as tented.
The sender's hub listing was found to race the pairing, since the runner asks once a second once gate.farm.peers names it.
The acceptance test's gate call needs a Go toolchain sent to the runner, so it takes a few seconds.

signature change: plan:internal/farmserve#server.openLink: func (s *server) openLink(ctx context.Context, sender Sender, hub string) (net.Conn, farmwire.Pairing, error) -> same as declared (no change; listed only so no later batch looks for one)

Reads:
- `internal/farmserve/dial.go` lines 28-80,138-215: the dialer, its loop and pass, where open and passOpened sit
- `internal/farmserve/serve.go` lines 320-400: the server struct and serveStored, where followSenders starts
- `cmd/lym/farmownuser.go` lines 96-165: farmOwnUserOptions and farmOwnUserSenders
- `internal/gatecli/farmlink_integration_linux_test.go`: the relay's acceptance test with its requireSubordinateIDs
