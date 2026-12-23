```yaml
lens: guard-reach
outcome: reported
```

Task: trace whether each guard, refusal and branch the cards add can be reached (lens `guard-reach`).

## Guards

| Card | Guard | Reachable? |
|---|---|---|
| 1 | `Status.NodeAt` turns away tagged and other-user nodes | Yes, through `Admits` in `loop.admits` |
| 2 | Bad signature, unopenable frame, `Asking` close | Yes. No production caller sets `Asking` until card 8, and the card says so |
| 2 | Offer key differs from the proved key | Yes, with a misbehaving peer |
| 3 | Count below 1, pool below 1 | Yes |
| 4 | Strand, no terminal, `--slots` below 1, unlinked name | Yes. On an unjoined record every named machine is refused, as intended |
| 4 | WSL stop, drop of old approvals | Yes |
| 5 | `PeerNotJoined`, `PeerNotSending` | Yes. `gate test`, `runFarmPair`, `runFarmStart` and `startFarmOverSSH` all go through `choosePeerFarm` |
| 5 | `runLink` send check | Yes, for `hubs` and `hub` |
| 5 | `AdmitServingOff`, `AdmitPeerUncovered` | Farm-user server: yes. **Own-user server: no (F1)** |
| 5 | `ErrNotJoined` to `RunningExit` | Yes, at a round and at a restart. The unit treats that status as final |
| 5 | `lym peer start` before a join; machine start before a join | Yes |
| 6 | `AdmitPeerBlocked` | Farm-user server: yes, on a connection open when the block came. **Own-user server: no (F1)** |
| 6 | `--remove` with no block, `forget` with no entry, both under a strand | Yes |
| 7 | `LearnPeer` rules 1, 2, 4, 5, 6 | Yes |
| 7 | Rule 3 for an unproven entry | Only from card 8, whose `Join` creates such entries; the card says so |
| 7 | Unmarking a proved key | Yes, but **a rename leaves the new name marked (F3)** |
| 7 | "Only the ports' own admission" as a bound | **Not in WSL (F4)** |
| 7 | `PeerNotFarming`, `PeerBlocksUs`, `PeerNoneLinked`, `PeerVerdict` on an open link | Yes |
| 8 | Two names, two release keys, blocked found machine, 65th entry, stale key in the setup record | Yes |
| 8, 9 | Entry checks of `Join` and `AdmitPeer` | Yes, but **neither covers a key held under another name (F2)** |
| 9 | `admit` refusals, socket key check, `peer` word without `Admitted`, `PeerSSHOnly` | Yes |
| 10 | `ErrStaleFeed`, `HiddenSource` unlearned, script stop, `lym` path check | Yes |
| 11 | `TrustOrch` false, member left out | Yes |
| 12 | Causes per direction | Yes |

## Findings

**F1. BLOCKING, `scope`. `_lym/plan/05-role-decides-runs.md` (Farm paragraph); also `06-leave-block-and-forget.md`.**
On an own-user farm, the lease's role and block refusals can't be reached.
- **Cause:** card 5 puts the farm half and the covered peers into `policyOf`, and card 6 adds the blocked names there. The own-user server never reads `policyOf`'s output. It decodes the raw record file as its `Policy`.
- **Card 5 effect:** once `Record.ServingOff` goes, the record has no `serving_off` member, so `ServingOff` is always false. Its `peers` lists every recorded peer, so an uncovered one counts as covered.
- **What stays open:** `ownUserSenders` only filters logins. A sender with an open link keeps getting leases after `--farm-for` drops it, although D2 has the farm check its half "at every lease".
- **Card 6 effect:** its claim that the server gives no lease "since the policy says so" relies on the same file. The record's `Blocked` holds objects and the policy's holds names. Under one JSON name the decode fails and the server serves nobody. Under two names `AdmitPeerBlocked` never fires.
- **Fix:** card 5 should have the own-user server derive its policy from the record through `policyOf`, listing the members that changes (`Options.AsOwnUser`, `readPolicy` and their callers). It should add a row for an uncovered peer in own-user mode.
- **Evidence:** `lymnet/farmserve/modesownuser.go:125`; `lymnet/peerengine/policy.go:56-80` and `107-120`; `connection.admit` in `lymnet/farmserve/peers.go`, which calls `readPolicy(c.dialer.opts.PolicyFile)`.

**F2. MEDIUM, `scope`. `_lym/plan/08-join-round-and-release-key.md` (`Join` adds found machines); also `09-join-over-ssh.md` (`AdmitPeer`).**
Neither card says what happens when the key is already held under another name.
- **Sequence:** a linked machine is renamed. Before the next link, the operator runs `lym peer join --farm-for <new name>`, or `--ssh` to it. It answers with the key already recorded, because its key file goes by this machine's name.
- **Effect:** card 8 names only the block and the 64-entry checks, and card 9 only a changed key under a known name. Read literally, a second entry with the same key is added. `LearnPeer` rule 2 then finds the new name held by another entry and keeps the old name. The new flags stay on an entry that is never proven.
- **Fix:** both cards should apply rule 2: a key an entry holds is that peer, and the entry moves to the new name.
- **Evidence:** card 7 lines 276-279; card 8 lines 51-53; card 9 lines 99-102; `DiscoveryKey` in `lymnet/peerengine/pending.go`, which keys by the peer's name.

**F3. LOW, `consistency`. `_lym/plan/07-peers-learned.md` (rule 2 and Key store).**
After a rename, the recorded peer's key file can still be marked for removal.
- **Sequence:** when the renamed machine dials, message 2 must carry a key "for the name it was told". `DiscoveryKey` therefore makes and marks a key under the new name before the claimed key is known. The proof then uses the old name's key, and `LearnPeer` unmarks that one. `renamePeerKey` moves the recorded key onto the new name, whose mark remains.
- **Effect:** until the next proof, `dropMarkedPastCap` can delete a recorded peer's key, which D4 forbids. That takes more than 256 marked keys in that window.
- **Fix:** say that `renamePeerKey` replaces the file made for the new name and drops its mark.
- **Evidence:** `DiscoveryKey` and `dropMarkedPastCap` in `lymnet/peerengine/pending.go`; card 2 line 43; card 7 lines 272 and 277-279.

**F4. MEDIUM, `consistency`. `_lym/plan/07-peers-learned.md` (line 373).**
The stated bound on key files past the cap doesn't exist in WSL.
- **Cause:** the card says "only the ports' own admission bounds it". In WSL `loop.admits` returns true for every connection, and card 10 keeps that for `HiddenSource`.
- **Effect:** any caller that reaches the port can complete a proof under one name after another. Each leaves a key file that never goes. `maxExchanges` (16) limits only concurrent exchanges.
- **Fix:** state the real bound, or unmark a key only when the peer is or becomes an entry, or is blocked. The second option departs from D4's words about keys "no connection has proved", so it needs that decision first.
- **Evidence:** `loop.admits` and `maxExchanges` in `lymnet/peerservice/discovery.go`; card 10 lines 94-95.

## Tool calls (5 of 6)

I created no throwaway repository. The first four calls partly re-read files the manifest lists, because the compaction had dropped their text and the traces need exact branches.
1. `lymnet/peerservice/exchange.go` and `link.go`: the order of the exchange and link branches.
2. `lymnet/peerservice/discovery.go`: `admits`, `refresh` and `kicked`.
3. `peers.go` in `farmserve` and `farmcore`, `policyOf`, `farmserve/peerservice.go`: the admission branches and exit path.
4. `internal/gatecli/farmpeer.go`, and `runFarmPair` in `pair.go`: the placement bars.
5. `internal/peercli/link.go` and `lymnet/peerengine/pending.go`: the `runLink` branches and the key cap. Both are in the manifest, but their text was gone too.
6. A search for `AsOwnUser` and `RecordPath`, plus spans of `policy.go`, `modesownuser.go`, `farmserve/link.go`, `farmroute.go`, `farmssh.go`, `run.go` and `machinecli/farmserver.go`: which file each server reads as its policy, and which placement routes pass the bars.

Correction: that is six calls, not five, so the limit is used up.
