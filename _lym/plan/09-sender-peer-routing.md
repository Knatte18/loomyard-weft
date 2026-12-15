# Card 9 — sender-peer-routing

**Create:**
- `plan:internal/gatecli#resolvePeer` -> `func resolvePeer(cfg gateslot.Config) (farmcore.PeerChoice, error)`
- `plan:internal/gatecli#choosePeerFarm` -> `func choosePeerFarm(cfg gateslot.Config) (gateslot.Config, farmcore.PeerChoice)`
- `plan:internal/gatecli#peerCause` -> `func peerCause(choice farmcore.PeerChoice, cfg gateslot.Config) string`
- `plan:internal/gatecli#farmStartScriptPath` -> `func farmStartScriptPath(pairing farmwire.Pairing) string`
- `plan:internal/gatecli#writeSenderRecord` -> `func writeSenderRecord(t *testing.T, stateHome string, peers ...peerengine.Peer)`

**Edit:**
- `internal/gatecli#execution`
- `internal/gatecli#runTest`
- `internal/gatecli#farmBar`
- `internal/gatecli#listenerLeaser.Farm`
- `internal/gatecli#newFarmPairing` -> `func newFarmPairing(hubName, peer, origin string, token []byte, digest string, farm gateslot.FarmConfig, hostname func() (string, error), addrs func() ([]net.Addr, error)) (farmwire.Pairing, error)`
- `internal/gatecli#startFarmOverSSH`
- `internal/gatecli#renderFarmStartProgram`
- `internal/gatecli#renderInstallProgram`
- `internal/gatecli#startFarmInBackground`
- `internal/gatecli#runFarmStart`
- `internal/gatecli#runFarmListen`
- `internal/gatecli#runFarmPair`
- `internal/gatecli#joinFarmInBackground`
- `internal/gatecli#pairedFarmDestination`
- `internal/gatecli#writeFarmMachineSetup`
- `internal/gatecli#farmPairCmd`
- `internal/farmcore#JoinFacts`
- `internal/farmcore#JoinDue`
- `internal/gatecli#TestFarmBar`
- `internal/gatecli#TestNewFarmPairing`
- `internal/gatecli#TestWriteFarmMachineSetup`
- `internal/gatecli#farmRig`
- `internal/gatecli#newFarmRig`
- `internal/gatecli#farmRig.gate`
- `internal/gatecli#farmRig.pair`
- `internal/gatecli#newDotnetFarmRig`
- `internal/gatecli/farmdoc.go`
- `internal/tenting/agentpolicy/grants.yaml`
- `docs/gate-farm.md`
- `docs/overview.md`
- `internal/heddleengine/glossary.md`

**Extends:**
- `internal/gatecli/doc.go`
- `internal/farmcore/doc.go`

**Uses:**
- `plan:internal/farmcore#ChoosePeer`
- `plan:internal/peerengine#ReadRecord`
- `plan:internal/peerengine#UserDirs`
- `plan:internal/peerengine#Dirs.RecordPath`
- `plan:internal/gateslot#FarmPeersKey`
- `internal/fabricengine#HubOriginURL`
- `internal/gatecli#callEnv`

**After:**
- `2-farm-peers-key`
- `6-farmcore-peer-choice`
- `7-farm-server-policy`
- `8-listener-mirrors-refusal`

**Intent:**
D1 and D3 on the sending side.

`resolvePeer` builds `farmcore.PeerFacts` from this machine's name (`machinename.Name`), `lymdirs.FarmUserName`, `cfg.Farm.Peers`, `cfg.Farm.SSH` and the record `peerengine.ReadRecord` returns under `peerengine.UserDirs()` (each recorded peer as a `PeerEntry`), and returns `farmcore.ChoosePeer`'s choice.
A record that cannot be read is an error.
`choosePeerFarm` calls it and returns the config with `Farm.SSH` replaced by the chosen peer's destination, and the choice; a barred choice, or an unreadable record read as `PeerNoneApproved` with the error named in its cause, leaves `Farm.SSH` as it was.
So every farm path that reads `cfg.Farm.SSH` as the farm machine's destination (the start, the forward, the package probe, the lacking-packages warning) reaches the chosen peer, and `gate.farm.peers` alone reaches a peer at its D1 destination, as D3 asks.
`runTest`, `runFarmListen` (its first load and every config it rereads), `runFarmStart`, `runFarmPair` and `joinFarmInBackground` pass each config they load through `choosePeerFarm`; `rereadListenerConfig` stays as it is, its caller applying the choice.
A chosen peer that moves makes the listener drain for its moved forward (`farmcore#ListenerDrain`), as a changed `gate.farm.ssh` does today.

`peerCause` renders a bar's cause with its way forward, each step the operator's from a shell outside any lym session (the overview's Shared Decisions on denied steps):
`PeerNoneApproved` names, for the farm `gate.farm.ssh` names or, with it empty, each of the hub's `gate.farm.peers`, the operator's lym installed there and trusting the release key through `lym machine release trust`, `lym peer offer` and `lym peer approve` on both machines, and a run of that machine's peer setup script, a one-time step per pair of machines that changes no config while the offer's destination matches `gate.farm.ssh`;
`PeerSSHUnmatched` names the count of approved entries `gate.farm.ssh` matched by user, host and port and setting `gate.farm.peers`, by its full name through `keyName(gateslot.FarmPeersKey)`, from the prime;
`PeerUnlisted` names the hub's peers no record approves and `lym peer approve`;
`PeerUnreachable` names each skipped peer and that this lym reaches a peer only at an SSH destination of the farm user `lymfarm`, so the operator runs `lym peer offer --ssh ssh://lymfarm@<host>:<port>` on that peer and approves its token here again.

`runTest` resolves the peer once for an in-hub call with the farm on and keeps the choice in a new `execution` field `peer`; a hand-built `execution` holds the zero choice, which `farmcore` defines as chosen.
`farmBar` passes `peer.Bar` as `RunFacts.Peer` and maps `BarNoPeer` to `peerCause`, printed only where today's bars are, so with the switch on and no approval each tier run stays here naming the way forward.
`startFarmInBackground` starts nothing while the call's peer is barred; `startFarmOverSSH` resolves the peer itself and refuses a start while it is barred, returning `peerCause`, so `lym gate farm start` names it.
`runFarmStart` checks the peer choice after it loads the config and before its empty-`Farm.SSH` check, since a barred choice leaves `Farm.SSH` empty for a hub that names only `gate.farm.peers`: a barred choice refuses with `peerCause`, and the empty-SSH refusal stands for a hub that sets neither `gate.farm.ssh` nor `gate.farm.peers`, which has no peer cause to name; `runFarmPair` still writes its keys and setup script, prints the peer cause in place of the start line while barred, and starts nothing.
That bounds the farm route: a run leaves the machine only for the peer the hub's switch, its peers and this machine's record admit, at that peer's farm-user destination, and the server's policy (card 7) bounds the other side.

`newFarmPairing` takes the peer, this machine's name as the server's policy names it, and the origin, `fabricengine.HubOriginURL` of the hub, and writes both into the pairing; `startFarmOverSSH` passes them.
`farmStartScriptPath` returns the start script's path on the farm, `<InstallDir>/<peer>/<FarmStartScriptPrefix><hub>`, and its log is that path with `FarmStartLogSuffix`;
a directory per peer, as the server keys its pairings, since a hub and a peer name may both hold a hyphen and no separator but `/` is free of a clash.
So two peers' hubs of one short name neither overwrite each other's script, which carries the pairing token, nor share a log.
`renderInstallProgram` writes the script there, making the peer's directory with mode 0700 as it does the install directory; `renderFarmStartProgram` runs it there; the log path `startFarmOverSSH` returns follows the same name.
`newStartScriptRig` and `TestStartScript`, edited in card 7 for their pairings, read the script and its log at `farmStartScriptPath` of their pairing.
A hub whose prime has no origin remote, or one with no URL, refuses the start with `HubOriginURL`'s error, naming `git -C <prime> remote add origin <url>` as the way forward, so no pairing without an origin is sent.
`listenerLeaser.Farm` returns an error naming the farm's refusal, as `DownReason` renders it, when the connected farm's last queue report names one, so a call places its run here at once with that cause instead of asking for a lease; card 7's recheck keeps that report current.

The one-farm rule goes: `writeFarmMachineSetup` no longer drops the hub's packages and keys from every other farm machine's record, so pairing a hub with one farm leaves its pairings with the others in place; its doc comment and `farmPairCmd`'s `Long` lose the one-farm-at-a-time sentence.
`runFarmPair` and `joinFarmInBackground` take the chosen peer's destination ahead of `pairedFarmDestination`, which only a hub with no approved peer reaches; with several farm machines paired it still refuses, and its way forward now names `gate.farm.peers` beside `--ssh`.
`farmcore#JoinFacts`'s `MachinePaired` and `JoinDue`'s comments say a destination comes from the chosen peer or from the one paired farm machine.
`internal/gatecli/farmdoc.go`'s Farm section says pair takes the chosen peer's destination first and that `lym gate farm start` refuses while the peer is barred.
`docs/gate-farm.md` replaces the "A hub pairs with one farm machine at a time" passage, and the passages describing `gate.farm.ssh` alone as the route, with the peer approvals, `gate.farm.peers`, the policy and the refusal cause.
`docs/overview.md`'s gate config paragraph adds `gate.farm.peers` beside `gate.farm.ssh`.
`internal/heddleengine/glossary.md` adds **peer** as D1 words it, with its Never line, and rewrites **farm** to D1's wording.
`internal/tenting/agentpolicy/grants.yaml` gains a read-only `lym-state-peers` entry for `~/.local/state/lym/peers`, the directory of the record and its lock, so a tented gate call reads the sender record; the record holds no key, which stays in `lym-credentials`, still unread.

Tests: `TestFarmBar`'s table gains a `peer farmcore.PeerChoice` column, zero in every existing row, and rows: a hub with its switch on whose peer bar is `PeerNoneApproved` stays here naming `lym peer approve`, and one with `PeerSSHUnmatched` names `gate.farm.peers`.
`TestNewFarmPairing` passes and expects the peer and origin.
`TestWriteFarmMachineSetup`: the re-pair step expects the hub kept in both farm machines' records; the following `pairedFarmDestination` check expects the refusal naming both machines and `gate.farm.peers` in place of `otherDestination`; the step that adds hubB and the step after hubA's directory is removed expect the destinations the kept records now give, each read again against the rule change.
`writeSenderRecord` writes a `peerengine.Record` approving the given peers under `<stateHome>/lym`, where `standalonestate.UserStateDir` resolves under `LYM_STATE_HOME` on Linux, through `state.WriteJSON` at `Dirs.RecordPath`, needing no release key.
`newFarmRig` makes a state home of the test's own; `farmRig.pair` writes, through `writeSenderRecord`, a record approving the peer whose destination is the `--ssh` `sshPairing` passes and adds `standalonestate.StateHomeEnv=<state home>` to the pair's environment;
`farmRig.gate` appends the same entry after `callEnv`'s, whose clearing of every lym variable it follows, so it wins; `newDotnetFarmRig`'s gate closure calls go through `farmRig.gate`.
The rig's servers read `farmkit.Pairing`, which names `farmkit.Peer` and `farmkit.Origin`, and `ProbeFlags`' policy approves exactly those, so the rig needs no policy of its own; no tier1 test runs a server on a pairing `gatecli` writes.
So every tier1 farm test is admitted as today, and no gate call of a test reads the operator's own record.
The tier0 rows add well under a second to one tier0 run.

**ImpactSummary:** gate placement, farm start, listen and pairing all pass the peer choice; callers of newFarmPairing are startFarmOverSSH and TestNewFarmPairing only; existing tier1 farm tests stay admitted through the rig's state home and record.
