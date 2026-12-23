# Card 6 — Leaving, blocking and forgetting replace the revoke

**Create:**
- `lymnet/peerengine/block.go`
- `internal/peercli/block.go`
- `plan:lymnet/peerengine#BlockedPeer` -> `type BlockedPeer struct`
- `plan:lymnet/peerengine#Dropped` -> `type Dropped struct`
- `plan:lymnet/peerengine#Leave` -> `func Leave(dirs Dirs, farmUser bool) (Record, PolicyWrite, error)`
- `plan:lymnet/peerengine#BlockPeer` -> `func BlockPeer(dirs Dirs, peer string, farmUser bool) (Dropped, PolicyWrite, error)`
- `plan:lymnet/peerengine#UnblockPeer` -> `func UnblockPeer(dirs Dirs, peer string, farmUser bool) (PolicyWrite, error)`
- `plan:lymnet/peerengine#ForgetPeer` -> `func ForgetPeer(dirs Dirs, peer string, farmUser bool) (Dropped, PolicyWrite, error)`
- `plan:lymnet/farmcore#AdmitPeerBlocked` -> `const AdmitPeerBlocked Admission = 6`
- `plan:internal/peercli#runLeave` -> `func runLeave(ctx context.Context, out io.Writer, d deps) int`
- `plan:internal/peercli#runBlock` -> `func runBlock(ctx context.Context, out io.Writer, d deps, peer string, remove bool) int`
- `plan:internal/peercli#runForget` -> `func runForget(ctx context.Context, out io.Writer, d deps, peer string) int`

**Edit:**
- `lymnet/peerengine#Record`
- `lymnet/peerengine#Policy`
- `lymnet/peerengine#policyOf`
- `lymnet/peerengine#lowestFreePort`
- `lymnet/peerengine/doc.go`
- `lymnet/peerengine_test#TestPolicyFileFollowsEveryChange`
- `lymnet/farmcore#AdmitFacts`
- `lymnet/farmcore#Admit`
- `lymnet/farmcore/doc.go`
- `lymnet/farmcore_test#TestAdmit`
- `lymnet/farmserve#connection.admit`
- `lymnet/farmserve#SubordinateIDs.identityOfPeer`
- `lymnet/farmserve/doc.go`
- `lymnet/farmserve#TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads`
- `lymnet/farmserve_test#TestARevokedKeysHeldForwardKeepsItsPortsParked`
- `lymnet/peerservice_test#TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`
- `lymnet/testkit/farmkit#setPeers`
- `internal/peercli#newCommand`
- `internal/peercli#runList`
- `internal/peercli/doc.go`
- `internal/peercli#TestPeerVerbs`
- `internal/gatecli#TestPeerLinkFlows`
- `internal/shellguard#steerPeerGrantDeny`
- `internal/shellguard#peerGrantCommandPattern`
- `internal/shellguard#rowsAfterRawGo`
- `internal/shellguard/doc.go`
- `internal/shellguard#TestRows_PatternsDenyAndAllow`
- `internal/shuttleengine/claudeengine/testdata/settings-golden.json`
- `docs/gate-farm.md`
- `docs/overview.md`

**Delete:**
- `lymnet/peerengine#Revoke`
- `internal/peercli#runRevoke`
- `internal/peercli#revokedRelayNote`

**Uses:**
- `plan:lymnet/farmserve#UserUnits.Disable`
- `plan:lymnet/peerengine#FarmForCommand`

**After:**
- `4-join-with-a-role`
- `5-role-decides-runs`

**Intent:** D8, and `lym peer leave` of D1.

`Record` gains `Blocked`, a list of `BlockedPeer` with name, public key and node id, the last filled from card 7 on.
Each of the three verbs that drops an entry parks a farm-user machine's ports as the revoke does today, writes the policy,
removes the machine's key line through `SyncLinkLine`, and keeps this machine's own key for the other one.
None deletes a key file.

- `lym peer leave` clears `Joined`, `Send`, `FarmAll` and every peer; blocks, kept-off rows, pool, mode and SSH port stay.
  It then stops and disables the units of the peer service and the farm server through `UserUnits.Disable`.
  For a process outside its unit it names the command that ends it.
  On a farm-user machine the farm server runs as the farm user, so the leave cannot stop it:
  it says that the server gives no lease from now on, and names the root command that ends it,
  `sudo pkill -u <farm user> -f '^<install dir>/'`, with `netdirs.FarmUserName` and `netdirs.FarmInstallDir`.
  A peer service outside its unit also ends by itself at its next round, since the record has no join.
  It says that `lym peer join` opts the machine in again.
  On a machine that has not joined it does the same steps for what is left: an earlier build's approvals and key lines, and units still enabled.
  So a leave whose stop or disable failed names that failure and is finished by running it again.
- `lym peer block <machine>` drops the entry and records the block; a machine with no entry is blocked by its name alone.
  `--remove` lifts it and says the machine is learned anew. With no such block it refuses, naming `lym peer list`.
- `lym peer forget <machine>` drops the entry and records nothing. With no such entry it refuses, naming `lym peer list`.

`Dropped` says which of `Farmed` and `TrustOrch` the entry held, and whether it was the last machine the farm half named.
The farm half then drops, as with `--farm-for none`.
The farm server's unit is disabled and not stopped, through `UserUnits.Disable` without `stop`, so a run granted before finishes;
the server gives no lease meanwhile, since the policy says so, and no boot or `lym machine start` brings it back.
Both verbs print what they dropped and name the step that serves the machine again, in the words of `FarmForCommand` with every machine still covered.
After a block that text names `lym peer block <machine> --remove` first.
With `FarmAll` set no farm coverage drops, so the text names no `--farm-for`:
after a block it names `--remove` alone, and after a forget it says that the machine is served again once it is learned.
A `forget` lets an online machine be learned again within a minute, so the refusals of `lowestFreePort` and `identityOfPeer`
name `lym peer block <machine>`, or `lym peer leave` on the machine no longer used.

The policy carries the blocked names, so `Admit` tells a blocked peer from an uncovered one.
Its refusal says that this machine blocks the sender, and names `lym peer block <sender> --remove` here and then the join.
`AdmitPeerBlocked` comes first of all, before the farm half: a block of the last covered machine also drops that half.
On a farm-user machine a blocked peer's key is gone from sshd, so this branch is reached on a connection that was open when the block came.

`block --remove` and `forget` let a machine in again, so both refuse under a strand, and the guard's peer grant row matches both.
The row matches `--remove` before and after the machine's name. `leave` and a plain `block` only close, so a strand may run them.
Texts that named the revoke are found with ``grep -rn 'peer revoke' internal lymnet docs``.

Tests, `tier0` unless a listed one is a tier1 flow, under 0.4 seconds together, all rows of existing tests:

- `TestPeerVerbs`: a leave after which the record has no join, both units are disabled, a block stays and the authorized keys hold only the foreign line;
  a block of the last farmed machine that drops the farm half and says so; `--remove` and `forget` under a strand refused;
  the revoke rows go.
- `TestStart_StartsTheFarmServerOnlyWhileItServesAPeerAsThisUser` already holds that a machine with no join starts nothing.
- `TestAdmit`: a blocked peer while the farm half is off too. `TestPolicyFileFollowsEveryChange`: a block, its removal and a forget, with the own key file still there.
- `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads`: a row with `OwnUser` set whose record blocks the peer.
- `TestRows_PatternsDenyAndAllow`: `forget`, `block septim --remove` and `block --remove septim` denied; `block septim` and `leave` allowed.
- `TestPeerLinkFlows` runs `lym peer block` where it ran the revoke.

What it lets through: `--remove` and `forget` let one machine be learned again, bounded by the strand refusal and the guard row.

**ImpactSummary:** `lym peer revoke` goes for three verbs; the policy gains blocked names and the lease table one refusal.

**Commit:** 6: leave, block and forget in place of revoke
