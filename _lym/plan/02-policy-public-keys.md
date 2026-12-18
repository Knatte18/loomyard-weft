# Card 2 — policy-public-keys

**Create:**
- `plan:lymnet/peerengine#SyncPolicy` -> `func SyncPolicy(dirs Dirs, farmUser bool) (PolicyWrite, error)`
- `plan:lymnet/peerengine#KeyLines` -> `func KeyLines(policy Policy) (string, error)`
- `plan:lymnet/peerengine#HasFarmUser` -> `func HasFarmUser() bool`
- `plan:lymnet/peerengine_test#TestKeyLinesHoldEachApprovedPeerToItsForcedCommandAndPorts` -> `func TestKeyLinesHoldEachApprovedPeerToItsForcedCommandAndPorts(t *testing.T)`

**Edit:**
- `lymnet/peerengine#PolicyPeer`
- `lymnet/peerengine#policyOf`
- `lymnet/peerengine_test#TestPolicyFileFollowsEveryChange`
- `lymnet/peerengine/doc.go`

**Uses:**
- `lymnet/peerengine#authorizedKey`
- `lymnet/peerengine#loginPath`
- `lymnet/peerengine#peerKeyCommentPrefix`
- `lymnet/peerengine#validateMachineName`
- `lymnet/peerengine#writePolicy`

**After:**
- `1-parked-ports-by-boot`

**Intent:** D8: the policy is the one source the keys mode reads, so each policy peer carries its public key, and the record reaches the policy whenever the two differ.

`PolicyPeer` gains `PublicKey` (`json:"public_key"`), and `policyOf` copies the record peer's key.
An own-user machine reads the record itself as its policy, whose peers already carry `public_key`, so it reads the key alike.

`KeyLines` returns the farm user's authorized-key lines for a policy, one per approved peer, in the shape the peer setup script writes today:
`restrict`, then `port-forwarding` and one `permitlisten="localhost:<port>"` per accepted hub when the peer has hubs, then `command="<login path> <peer>"`, the key's type and data as `authorizedKey` parses and marshals them, and the comment `lym-peer-<peer>`.
It refuses a policy peer with no public key, as a policy an earlier build wrote has, naming the peer and the way forward: `lym peer start` on this machine, which writes the policy anew.
It refuses a peer whose name or key does not parse, as `authorizedKeysText` does.

`SyncPolicy` brings the policy in step with the record: it reads the record and, through `writePolicy`, writes the policy file when the machine is a farm-user one with a policy directory and the file's content differs from the record's.
It reports how the policy stands, as the verbs' `PolicyWrite` does; an unchanged file reports `PolicyWritten` and writes nothing.
So a change recorded before the policy directory existed reaches the policy once it does, from the peer service or `lym peer start`.

`HasFarmUser` reports whether the account `netdirs.FarmUserName` exists, by `os/user` lookup, the check peercli makes today, so the peer service and `lym peer start` ask one function.

Tests, tier0:
`TestPolicyFileFollowsEveryChange` wants `PublicKey` in each expected `PolicyPeer`, taken from the offer token the test approves (`ReadOffer` of the same token).
Its subtest of a missing policy directory now makes the directory and calls `SyncPolicy`, wanting `PolicyWritten` and the earlier approval in the file, then calls it again and wants the file's modification untouched; this is D8's criterion that a change recorded before the directory exists reaches the policy once it does.
`TestKeyLinesHoldEachApprovedPeerToItsForcedCommandAndPorts` approves through `Approve` and reads the policy, then asserts the exact lines: a peer with two hubs (two `permitlisten` options and `port-forwarding`), a peer with none (`restrict` and the command alone), and a key whose offer carried a trailing option, a command and a second line, of which no byte reaches the line.
A row with a policy peer whose `public_key` is empty, decoded from literal JSON in the earlier build's format, wants the refusal naming `lym peer start`.
About 0.3 s on one tier0 run.

`doc.go` says that the policy carries each peer's key and that `SyncPolicy` keeps it in step.

**ImpactSummary:** The policy file gains one key per peer that every reader decodes and ignores until the keys mode reads it; two new exported functions, no caller changed.
