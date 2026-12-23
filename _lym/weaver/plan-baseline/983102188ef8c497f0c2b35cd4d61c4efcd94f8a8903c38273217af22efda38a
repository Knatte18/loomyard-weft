# Card 10 — `lym peer join --ssh` links two machines over the operator's login

**Create:**
- `internal/peercli/admit.go`
- `lymnet/peerservice/sshlink.go`
- `plan:internal/peercli#runAdmit` -> `func runAdmit(ctx context.Context, in io.Reader, out io.Writer, d deps, machine string) int`
- `plan:internal/peercli#sshAdmission` -> `type sshAdmission interface`
- `plan:internal/peercli#openAdmission` -> `func openAdmission(ctx context.Context, dirs peerengine.Dirs, destination, machine string) (sshAdmission, error)`
- `plan:lymnet/farmcore#PeerSSHOnly` -> `const PeerSSHOnly PeerBar = 9`
- `plan:lymnet/peerengine#AdmitPeer` -> `func AdmitPeer(dirs Dirs, word Offer, link SSHLink, farmUser bool) (Learned, error)`
- `plan:lymnet/peerengine#SSHLink` -> `type SSHLink struct`
- `plan:lymnet/peerengine#Dirs.HostKeyPath` -> `func (d Dirs) HostKeyPath(peer string) string`
- `plan:lymnet/peerengine#LinkPeer` -> `const LinkPeer = "peer"`
- `plan:lymnet/peerservice#LinkSocketPath` -> `func LinkSocketPath(dirs peerengine.Dirs) string`
- `plan:lymnet/peerservice#dialSSH` -> `func dialSSH(ctx context.Context, dirs peerengine.Dirs, peer peerengine.Peer) (net.Conn, error)`
- `plan:lymnet/peerservice#loop.acceptSocket` -> `func (l *loop) acceptSocket(listener net.Listener)`
- `plan:lymnet/peerservice#loop.dialSSHPeers` -> `func (l *loop) dialSSHPeers()`

**Edit:**
- `lymnet/peerengine#Peer`
- `plan:lymnet/peerengine#Leave`
- `plan:lymnet/peerengine#BlockPeer`
- `plan:lymnet/peerengine#ForgetPeer`
- `lymnet/peerengine#SyncLinkLine`
- `lymnet/peerengine#linkLine`
- `plan:lymnet/peerengine#renamePeerKey`
- `pattern/PATTERN-lym-files.md`
- `lymnet/peerengine/doc.go`
- `plan:lymnet/peerengine_test#TestLearningAPeerFollowsItsProvenKey`
- `lymnet/farmcore#PeerEntry`
- `lymnet/farmcore#ChoosePeer`
- `lymnet/farmcore/doc.go`
- `lymnet/farmcore_test#TestChoosePeer`
- `lymnet/farmserve#ownUserSenders`
- `lymnet/farmserve/doc.go`
- `internal/gatecli#resolvePeer`
- `internal/gatecli#peerCause`
- `internal/gatecli/doc.go`
- `internal/gatecli#TestFarmBar`
- `internal/peercli#noFarmCause`
- `plan:internal/peercli#runBlock`
- `lymnet/farmserve#connection.admit`
- `cmd/lym#unboundedWaitFiles`
- `lymnet/peerservice#Discovery`
- `lymnet/peerservice#Discovery.Run`
- `lymnet/peerservice#Discovery.exchange`
- `lymnet/peerservice#Discovery.closeLinksNotAdmitted`
- `lymnet/peerservice#Discovery.dropLink`
- `lymnet/peerservice#heldLink`
- `lymnet/peerservice#loop.refresh`
- `lymnet/peerservice/doc.go`
- `plan:lymnet/peerservice_test#TestJoinedMachinesLinkAndNoOtherDoes`
- `lymnet/netdirs#PeerServiceStateName`
- `internal/peercli#newCommand`
- `internal/peercli#deps`
- `internal/peercli#productionDeps`
- `internal/peercli#runJoin`
- `internal/peercli#runLink`
- `internal/peercli#runList`
- `internal/peercli/doc.go`
- `internal/peercli#newHarness`
- `internal/peercli#TestPeerJoin`
- `internal/peercli#TestPeerVerbs`
- `plan:internal/peercli#TestPeerLinkServesOnlyALinkedSendersHub`
- `internal/shellguard#steerPeerGrantDeny`
- `internal/shellguard#peerGrantCommandPattern`
- `internal/shellguard#rowsAfterRawGo`
- `internal/shellguard/doc.go`
- `internal/shellguard#TestRows_PatternsDenyAndAllow`
- `internal/shuttleengine/claudeengine/testdata/settings-golden.json`
- `docs/gate-farm.md`
- `docs/overview.md`
- `PATTERN.md`
- `pattern/PATTERN-peer-join.md`

**After:**
- `2-encrypted-peer-link`
- `6-leave-block-and-forget`
- `7-peers-learned`
- `8-peers-placement`
- `9-join-round-and-release-key`

**Intent:** D5 for the link. Farm connections over it come with D6, so a machine linked only over SSH exchanges releases and mail,
and no run goes to it or comes from it.
An entry with an `SSHLink` and no node id is linked over SSH alone, since the first proven tailnet connection fills the id.
`PeerEntry` gains `SSHOnly`; `ChoosePeer` skips such a peer, own-user or not, and answers `PeerSSHOnly` when that leaves none.
`peerCause` and `noFarmCause` say that runs need both machines on one tailnet and name that as the way forward.
`ownUserSenders` leaves such an entry, and any with no destination, out.

**The join.** `lym peer join --ssh <destination>` opens one `ssh` session as the operator, with the operator's own config, agent and password prompt.
It runs `lym peer admit <this machine>` there through the login shell, so the operator's `PATH` finds `lym`.
`ssh` gets `StrictHostKeyChecking=ask` and one fresh known-hosts file of lym's, so it shows the host key even when the operator's own file knows it.
The confirmed key stands in that file, which becomes `HostKeyPath` once the link is recorded.
The session stays open across the yes:

1. The far `admit` prints one JSON line: its name, its key for the caller, its role halves and its release key. It records nothing yet.
2. The join shows them beside the round of card 9, whose release-key rules count this key too, and takes its one yes.
   It says so when the far machine trusts no release key and this machine's key would be pinned there.
   The machine behind `--ssh` counts as found in this join, so `--farm-for` and `--trust-orch` may name it,
   and the flags bind to the entry `AdmitPeer` records.
3. After the yes it sends its own `Offer` as one line, and the far side records and answers `done`.
   An answer of no closes the session, and the far side then records nothing.

Each side records the key the other keeps for it, found as the exchange of card 7 finds it,
so a rename of either machine replaces no key:
the join looks up the key of step 1 and then the far machine's name, for the key its `Offer` carries;
`admit` looks up the key of that `Offer` and then the caller's name,
and its `done` line carries the key it keeps there, which the join records in place of the key of step 1.

`AdmitPeer` records the entry as `Proven` at once, on both sides.
A key an entry already holds is that peer: the entry takes the new name as `LearnPeer` rule 2 has it, and gains the `SSHLink`.
A changed key under a known name is taken here, since the operator's login vouches for it; the entry's join flags then drop, and the text says so.
A blocked machine is refused on the side that blocks it, naming `lym peer block <machine> --remove`.
At 64 entries it is refused, naming `lym peer block <machine>`, or `lym peer leave` on a machine no longer used.
`Peer` gains `SSHLink{Destination, Admitted}`: the joining side holds the destination, and the side logged in to holds `Admitted`.
A destination whose `lym` has not joined is refused, naming `lym peer join` there, and one with no `lym` is refused, naming the install there.
A machine that runs `--ssh` and has not joined joins in the same yes; one that has joined keeps its role and adds the link.

**`lym peer admit <machine>`** refuses under a strand, outside an SSH login, which it knows by `SSH_CONNECTION`,
on a machine that has not joined, and for an offer that names another machine than its argument.
On the far side it pins the caller's release key when it trusts none.
It writes the caller's key line through `SyncLinkLine`, whose condition gains `Admitted`:
`restrict` and the forced command `lym peer link <machine>`, which gives no shell, terminal or forwarding.

**Later sessions.** `lym peer link <machine>` serves a third word, `peer`, for an entry with `Admitted`:
it connects to the peer service's unix socket and copies the session both ways.
With no running service it refuses, naming `lym peer start`.
The socket lies in the peers directory, mode 0700, so only the operator's user reaches it.
`Discovery.Run` listens on it, and an exchange that arrives there is served only for a proven key an entry with `Admitted` holds; nothing is learned over it.
`loop.dialSSHPeers` keeps a session to each entry with a destination that has no link, once a round,
with that peer's key, `StrictHostKeyChecking=yes`, `BatchMode=yes` and `HostKeyPath` as the only known-hosts file.
A rename moves the `HostKeyPath` file with the key file, through `renamePeerKey`,
so the next session finds the confirmed host key under the new name.
`Discovery.DialSSH` is the seam for it, and nil means `dialSSH`.
`heldLink` says which way it came, so a tailnet status that no longer lists an address ends no SSH link.
A tailnet link to the same machine wins over an SSH one, which then closes.
A refused login or host key is the meeting's `Cause`: `lym peer list` names a block or a forget there as the likely cause, and the join run again as the way forward.
`lym peer forget`, `block` and `leave` of card 6 remove the key line and here also the `HostKeyPath` file.
A machine linked over SSH is learned anew by no `--remove`, so the texts of `runBlock` and of the blocked refusal in `connection.admit`
name `lym peer join --ssh <destination>` beside the lifted block for a machine with no shared tailnet.
The idle warning of `loop.refresh` names `lym peer join --ssh <destination>` too.
`lymnet/peerservice/sshlink.go` joins `unboundedWaitFiles`, since it holds an accept loop and standing sessions.

The entry of `PATTERN.md` becomes this line, and `pattern/PATTERN-peer-join.md` gains the SSH rule and its tests:

```markdown
- `PATTERN-peer-join` — Joining a peer: only the operator's `lym peer join` at a terminal; keys only from their untagged tailnet nodes, SSH or a linked relay, proven on every connection; a LAN announcement links nothing; release key pinned only in a join; farm keys only via `AuthorizedKeysCommand`. (test) — [background](pattern/PATTERN-peer-join.md)
```

`pattern/PATTERN-lym-files.md` adds the link socket and each peer's host key file to the bullet of the peers directory.

Tests:

- `TestPeerJoin`, `tier0`: two harnesses joined through an in-process `sshAdmission` that runs `runAdmit` over pipes:
  both record each other, the far one holds the key line, and `--trust-orch` with the far machine's name leaves its entry with `TrustOrch`; a no leaves both as they were; a far machine with no join is refused naming the verb;
  a far machine that trusts no release key pins the shown one;
  a second join of a machine with a new key takes the key and leaves neither `Farmed` nor `TrustOrch` set;
  a join after either machine was renamed leaves each side's recorded key the one the other signs with.
- `TestChoosePeer` and `TestFarmBar`, `tier0`: an own-user peer linked over SSH alone, named in `gate.farm.peers`, is barred with that cause.
- `TestPeerVerbs`, `tier0`: `admit` under a strand and outside an SSH login refused.
- `TestPeerLinkServesOnlyALinkedSendersHub`, `tier0`: the word `peer` for an entry without `Admitted` is refused.
- `TestLearningAPeerFollowsItsProvenKey`, `tier0`: its rename row links the machine over SSH with `Dirs.Lym` and `Dirs.AuthorizedKeys` set,
  and asserts the key line and the host key file under the new name alone.
- `TestJoinedMachinesLinkAndNoOtherDoes`, tier1: a service whose `DialSSH` reaches the other's socket links with no tailnet,
  and a proven but unadmitted key on the socket is refused.
- `TestRows_PatternsDenyAndAllow`: `lym peer admit neve` denied.

The `tier0` rows add under 0.5 seconds together.
What it lets through: the holder of the operator's SSH login adds one machine to the group on the far side, which D5 accepts.
The bound is that login, the strand refusal and the guard row, and the key line runs one lym command.

**ImpactSummary:** One new verb, one new flag and one word of the forced command; the peer service gains a unix socket and an outgoing ssh session per such peer.

**Commit:** 10: link two machines over the operator's SSH login
