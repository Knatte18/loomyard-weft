```yaml
lens: fix-proposal
outcome: reported
```

Task: check the reviewer proposals that the fixer carried out as proposed (fix-proposal lens).

**MEDIUM: card 10, F5 "A key an entry already holds is that peer: the entry takes the new name as `LearnPeer` rule 2 has it", combined with card 7's F12 sentence.**
On the SSH path, when the caller was renamed, this can leave both machines unable to prove their keys.
- Far machine B holds an entry `A`, and A is now named `A2`.
- `lym peer admit A2` prints B's key for `A2` in step 1, before it has seen A's key, so it makes a new key K2. A records K2.
- A's offer then carries A's unchanged key for B. B finds that key on entry `A` and moves the entry to `A2`.
- "The move carries … the key file through `renamePeerKey`, which replaces a file `DiscoveryKey` made for the new name". K2 is overwritten with B's old key K1.
- At the next tailnet or SSH link B signs with K1 while A expects K2. A's entry is `Proven`, so the changed key under that name is refused.

The join side has the same ordering trap if it builds its offer before `AdmitPeer` renames a renamed far machine. The card needs to say that the key already sent in this session is the one kept.

**MEDIUM: card 8 (the F9 split): the fixtures that link peers are not covered by the new skip.**
- Card 8 makes `ChoosePeer` skip every listed peer whose word does not farm for this machine. `Farms` is a new field, so it is false in every existing `Peer` literal and in any `LinkPeer` word that does not set it.
- Before the split, the fixtures and the skip changed in one card. Now card 7 moves the fixtures and nothing there says their words must farm.
- Card 8 lists only `TestChoosePeer`, `TestFarmBar` and `TestChoosePeerFarm`.
- The other flows that place a run on a peer then answer `PeerNotFarming`: `TestPeerLinkFlows`, `TestFarmPair`, the `writeSenderRecord` and `farmPeer` fixtures, and the `internal/peercli` rows over `noFarmCause`.
- Either card 7 must say that linked fixtures carry `Farms`, or card 8 must list those targets.

**MEDIUM: card 6, F10 "With `FarmAll` set nothing bound to the machine drops".**
This is false.
- The overview's shared decision says the flags bind `Farmed` and `TrustOrch` to the entry.
- Card 6 itself says `Dropped` reports "which of `Farmed` and `TrustOrch` the entry held".
- With `--farm-for all`, a block or forget of a machine with `--trust-orch` still drops its orch trust.

The sentence should say only that no farming binding drops, so no `--farm-for` is named.

**LOW: card 6, the F17 text "ends it and its runs".**
The "and its runs" part is not in the reviewer's proposal and nothing supports it.
`pkill -f '^<install dir>/'` matches only processes started from the install directory. A run's `go`, compiler and test processes are not, and I found no parent-death signal or group kill in `lymnet/farmserve`, `lymnet/farmjob` or `lymnet/spawn`.

**LOW: card 11, F7 "or a `tailscale` of its own in place of the feed".**
The same card sets `HiddenSource` "once at its start", so installing `tailscale` changes nothing until the peer service restarts. The way forward does not name that restart.

No finding on F1, F3, F4, F6, F11, F13, F14, F15, F16 or F18. One note outside my lens: several current sources that name the four removed verbs, such as `internal/gatecli/farmchoice.go:579` and `farmssh.go:377`, may not be among card 7's targets. The affected-set lens should check this.

Calls made:
- One grep for test callers of `writtenPolicy`, `readPolicy` and `pruneRevokedPeers` and for process-group or parent-death cleanup: neither was in the context.
