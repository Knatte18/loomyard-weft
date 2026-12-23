# Card 9 — The join finds the machines first and pins the release key they name

**Create:**
- `lymnet/peerservice/ask.go`
- `plan:lymnet/peerservice#Found` -> `type Found struct`
- `plan:lymnet/peerservice#AskRound` -> `func AskRound(ctx context.Context, discovery *Discovery) ([]Found, error)`
- `plan:lymnet/peerengine#PinReleaseKey` -> `func PinReleaseKey(dirs Dirs, machine, key string) error`
- `plan:internal/peercli#releaseKeyOf` -> `func releaseKeyOf(found []peerservice.Found) (machine, key string, differ bool)`
- `plan:internal/peercli#slackMachines` -> `func slackMachines() ([]string, error)`

**Edit:**
- `plan:lymnet/peerengine#JoinRequest`
- `plan:lymnet/peerengine#Join`
- `lymnet/peerengine#SetupRecord`
- `lymnet/peerengine#PeerSetupRevision`
- `lymnet/peerengine#LackingRootSteps`
- `lymnet/peerengine#renderSetupScript`
- `lymnet/peerengine_test#TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps`
- `lymnet/peerengine_test#writeSetupRecordFile`
- `lymnet/peerengine_test#TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`
- `plan:lymnet/peerengine_test#TestLearningAPeerFollowsItsProvenKey`
- `lymnet/peerengine/doc.go`
- `lymnet/peerservice#Discovery.exchange`
- `lymnet/peerservice/doc.go`
- `plan:lymnet/peerservice_test#TestJoinedMachinesLinkAndNoOtherDoes`
- `internal/peercli#deps`
- `internal/peercli#productionDeps`
- `internal/peercli#runJoin`
- `internal/peercli/doc.go`
- `internal/peercli#newHarness`
- `internal/peercli#TestPeerJoin`
- `docs/gate-farm.md`
- `pattern/PATTERN-peer-join.md`
- `pattern/PATTERN-cli-cobra.md`

**After:**
- `4-join-with-a-role`
- `7-peers-learned`

**Intent:** D11, the names of D1 that are found in the same join, and D10's list of machines approved over Slack.

`AskRound` reads the tailnet status once, dials every address of `Status.Dials` at once, sends a `PeerHello` with `Asking`, and closes after the answer.
The whole round ends after ten seconds with what it has.
A `Found` holds the answerer's name, its key for this machine, its release key, and the node id this machine's own status gives for the address dialled.
The answering side sends message 2 and closes; it records nothing but the key it made for the asker's name.
It answers under the same admission as any connection, so only its own user's untagged nodes are told;
behind the WSL port proxy any process that reaches the port is told the same, as D4 accepts.

`runJoin` runs the round before it shows its text, through a `deps` seam `askRound`.
A round that fails or finds no one is shown as such and refuses nothing.
A name in `--farm-for` or `--trust-orch` may now be a linked or a found machine; any other name is refused before the yes, naming both lists.
The way forward is `lym peer join` on that machine with its lym on, then this join again.
`JoinRequest` carries the found machines the flags name, and `Join` adds each as an entry with `Proven` false, bound to the answered key and node.
`Join` checks each as `LearnPeer` does: a name, key or node id a block holds is refused, naming `lym peer block <blocked name> --remove`,
and so is one past 64 entries, with the way forward of `LearnPeer`. The verb runs the same check before its question.
A key an entry already holds is that peer, so the flag binds to that entry,
which keeps its recorded name until a link proves the new one, and no second entry is added.
The other found machines are shown and recorded by the peer service later.
Two answers under one name are shown and neither can be named; the way forward is `lym machine name <name>` on one of the two, then this join again.

The release key, only while this machine trusts none:

- One key among all answers is shown with the machines that name it, and the same yes pins it through `PinReleaseKey`.
- Two different keys pin none, and the text names `lym machine release trust`.
- No key pins none, and the text says that runs work with peers of the same build and that a later join pins one.

After a pin on a farm-user machine the peer setup script is a lacking root step, since the login script holds the key.
`LackingRootSteps` finds it through the trusted key the setup record holds:
`SetupRecord` gains the key's text, which the script writes with its revision, and a record with another key or none is stale while this machine trusts a key.
With no trusted key the member is not read.
`PeerSetupRevision` rises by one, so a script that ran before this build is stale too.
No other code pins a key: card 7 removed the approval's pin.

`slackMachines` reads the machines approved over Slack through `hubgeom.SlackMachine` and `slackengine.ReadPeers`.
The join lists those that are linked or found and not trusted yet, with `--trust-orch` as the flag that names them.
A read error is shown and refuses nothing.

Tests, `tier0` rows of `TestPeerJoin` over the `askRound` seam, under 0.4 seconds together:
a join that pins the one shown key; one that finds two keys and pins none; one answered no, after which no key is pinned and no entry added;
`--farm-for` with a found name that adds an unproven, farmed entry; a found machine under a new name on a blocked node, refused;
a found machine under a new name with a recorded key, after which the record still holds one entry with that key.
`TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot`, `tier0`: its literal `revision=2` becomes the new revision,
and the peer script carries the trusted key's text in its setup record.
`TestStartRecordsTheModeAndPortAndNamesTheLackingRootSteps`, `tier0`: a setup record at the current revision and port with another key,
seeded through `writeSetupRecordFile`, makes the script lacking with the key as its reason, and one with the trusted key does not.
`TestLearningAPeerFollowsItsProvenKey`, `tier0`: its rows of an entry not yet proven take that entry from `Join` in place of a seeded record.
`TestJoinedMachinesLinkAndNoOtherDoes`, tier1, gains one subtest: a round against a running service returns its name, node, key and release key,
and that service's record and meetings are as before.

What it lets through: a caller of the operator's own tailnet user learns a name, a public key and a release key;
behind the WSL port proxy any process that reaches the port is told the same, as D4 accepts.
The pin's bound is the yes at the terminal.

**ImpactSummary:** The join waits up to ten seconds before its question; the setup record gains a member, so one farm-user script run is asked for.

**Commit:** 9: ask the peers before the yes and pin the release key they name
