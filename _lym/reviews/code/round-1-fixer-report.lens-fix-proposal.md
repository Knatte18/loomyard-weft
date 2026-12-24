```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (fix-proposal lens). I read the code; nothing was run.

1. **LOW**: `internal/peercli/localnetwork.go`, `addLocalNetwork` state text (F8). A lone machine claiming a linked peer's name under another host key is now listed with "the operator ... runs `lym peer join <name>`".
   - `loginTo` has no check for an existing peer of that name. So with the real peer away, the list steers the operator into an SSH login, possibly with a password, to whoever announced the name.
   - If that machine holds another peer key, `AdmitPeer` then refuses it, because a name stays with its key. The step works only when the same peer's sshd host key changed.
   - The list did not suggest this before.

2. **LOW**: `lymnet/peerservice/localnetwork.go`, `hear` and `makeRoomFor` (F2 eviction, compounded by F7).
   - Before, a full table dropped unknown packets, so forged announcements caused at most `heardCap` writes and kicks per `heardFor`.
   - Now a sender spoofing more than 16 source addresses makes every packet unknown: each evicts one, calls `recordHeard()` (a file write) and, with a peer's public fingerprint, `Kick()`.
   - With F7, a kick during an SSH round queues another round, so rounds run back to back for as long as the flood lasts. Each kick also redials the tailnet peers.
   - D17 allows a forged announcement a line in the list and an SSH dial.

3. **LOW**: the new sentence in `docs/gate-farm.md` under Finding machines (F2), "forges announcements from many addresses, or copies a machine's announcement".
   - Under the new `heardPerAddress = 4`, four forged announcements that spoof one machine's own source address make `makeRoomFor` drop that machine's real announcement if it is not yet held.
   - That takes one address and four packets, where it took 64 entries before, and the sentence does not cover it.

The proposals behind F1, F3 to F7 and F9 to F13 gave me no concrete breaking case. I did not re-check the F10 wording against `drain.go`, which is not in my context.

Extra tool calls:
- `grep` over `internal/peercli/localnetwork.go` and `join.go` for the join-by-name path: my context held only the list half of `localnetwork.go`.
- `sed -n` spans of the same two files (`loginTo` and the admit step): needed to see whether a join by a linked peer's name is checked first.

No throwaway repositories created.
