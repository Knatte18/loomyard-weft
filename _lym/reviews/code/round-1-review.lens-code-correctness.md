```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's new and changed functions and error paths.

I read the code and ran nothing.

## Cases run

**Correct for the case run**
- `DialPeer`, `AcceptPeer`: asking hello, random-read failure, `answer` error.
- `Prove` and both proof sides: short key, bad signature.
- `signedText`, `encrypted`, `Conn.read`/`write`: tampered or out-of-sequence frame.
- `provePeer`, `answerPeer`, `keyToward`: renamed dialler; hello naming this machine.
- `agreeOverSSH`: no entry, blocked key, unadmitted entry.
- `learnAndAgree`: proxy-hidden caller, blocked key.
- `LearnPeer`/`learn`: each rule, the 65th peer, a name held by another entry. The rename failure path is F3.
- `admit`/`Admitting`: rename, new key under a known name, full record.
- `RecordBlockedBy`; `RecordPeerWord`: dropped hub.
- `Joining`, `addFound`, `checkHeld`, `Join`: record not joined, found key already held.
- `Leave`, `BlockPeer`, `UnblockPeer`, `ForgetPeer`, `removeEntry`: no entry, zero `Dropped`.
- `SyncLinkLine`, `withLinkLine`: empty file, no trailing newline.
- `Start`, `LackingRootSteps`: WSL send-only, nil setup record.
- `ChoosePeer`, `Admit`: not joined, no entries, all blocking.
- `WriteFeed`, `ReadFeed`, `Reader`: over the limit, missing file, stale file.
- `AskRound`, `foundOf`: self name, bad key.
- `link`: tailnet link against SSH link, both-dialled tie.
- `Run`, `refresh`: not joined, stale feed.
- `dialSSHPeer`, `refused`.
- `runJoin`, `namedFound`, `releaseKeyOf`: two keys, a name answered twice.
- `runJoinOverSSH`, `recordSSHJoin`: failure at each step.
- `runAdmit`, `recordAdmitted`.
- `runLeave`, `runBlock`, `runForget`, `reportDropped`.
- `runLink`, `relayPeerSession`.
- `runSlots`, `runKeepOff`, `readyMachine`, `keepAndStart`.
- `RecordMeeting`: 65th unlinked cause.
- `UnitStarts.RestartPeerService`.

**Not correct:** `takeFrame` over SSH (F1), `endLink` with `sshConn.Close` (F2), the rename path (F3), `ReadOffer` (F4), the farm refusal texts (F5), `runList` link kind (F6).

## Findings

**F1. MEDIUM, design. `lymnet/peerservice/link.go:279`**
- **Summary:** On an SSH link this side dialled, a later word from the peer records its destination as `ssh://<user>@invalid IP:<port>`.
- **Evidence:** `takeFrame` passes `open.dialled` to `readPeerOffer`. That is true for an SSH-dialled link, and `open.remote` is the zero `netip.Addr`, so `WithHost("invalid IP")` runs (`exchange.go:370-371`).
- **Trigger:** The peer sends `SSHUser`/`SSHPort` over SSH because `sendRound` sets `host=""` (`link.go:434-437`).
- **Effect:** `RecordPeerWord` stores the bad value on the first wake round.
- **Contrast:** The opening exchange guards this with `way.address.IsValid()` (`exchange.go:128`).

**F2. MEDIUM, design. `lymnet/peerservice/sshlink.go:198-205`, `link.go:415-421`**
- **Summary:** A blocked peer this machine logs in to over SSH is likely never told of the block, which D8 requires.
- **Evidence:** `endLink` writes the blocked verdict into the pipe to `ssh` and calls `Close` at once. `sshConn.Close` closes stdin and then runs `Process.Kill()`, so `ssh` can die before it forwards the frame.
- **Test gap:** A test that replaces `DialSSH` with a socket would not show this.

**F3. MEDIUM, design. `lymnet/peerengine/learn.go:153` with `:96`, and `:278-288`**
- **Summary:** A failed rename leaves the entry without its key, and the link then breaks until the peer is forgotten.
- **Evidence:** `renamePeerKey` moves the key files inside the record update, before `writePolicy` (and, in `AdmitPeer`, `ensurePeerKey`).
- **Failure path:** If a later step fails, the record keeps the old name and `lym_peer_<old>` is gone.
- **Effect:** The next connection has `DiscoveryKey` make a new key for the old name (`exchange.go:323-330`). The other side refuses it as "name held by another key".
- **Partial rename:** `pending.go` renames the private and public files one at a time, so it can also stop halfway.

**F4. MEDIUM, design. `lymnet/peerengine/offer.go:217-265`**
- **Summary:** A peer's `SSH`, `SSHUser`, `SSHPort` and `Mode` are accepted unchecked and recorded with no operator yes.
- **Evidence:** `ReadOffer` checks the machine name, keys, hub origins and packages only. `RecordPeerWord` stores `word.SSH` and `word.Mode` as given (`learn.go:363`).
- **Not verified:** I did not read the code that hands `entry.SSH` to `ssh`, including own-user sender logins. Check whether a value such as a leading `-` or a non-farm login is refused there.

**F5. LOW, design. `lymnet/farmserve/peers.go`, `blockedRefusal` and `uncoveredRefusal`**
- **Summary:** On a `--farm-for all` machine, the named way forward narrows the role to an explicit list.
- **Evidence:** Both build `FarmForCommand(<policy peer names>, peer)`, and `--farm-for` replaces the recorded value. `join.go:105` then sets `FarmAll=false`.
- **Reach:** A block reached on an open connection, or a pairing of a forgotten peer.

**F6. LOW, design. `internal/peercli/list.go:656-662`**
- **Summary:** An open SSH link to a peer whose entry holds a node is listed as `tailnet`, with runs "possible".
- **Evidence:** The link kind comes from `peer.SSHOnly()` (`record.go:84-86`), not from how the open link runs. `Meeting` records no such thing.

## Tool calls
1. Read `peerengine/record.go`: record types and `pinHubs` were not in context.
2. Read `peerengine/linkline.go`: the body of `SyncLinkLine` was not in context.
3. Read `peerengine/start.go`: `Start` and `LackingRootSteps` were not in context.
4. Read `farmserve/unitstarts.go`: `RestartPeerService` is called by join and leave.
5. Read `peerengine/offer.go`: `ReadOffer` and `WithHost` take peer data.
6. Bash: `farmcore/peers.go`, `tailnet/feed.go` and the start of the `farmserve/peers.go` diff, none of them in context.
