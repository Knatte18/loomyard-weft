```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fix carried out as proposed (F1–F12).

1. **MEDIUM**: F4, the refused-login way forward in `internal/gatecli/farmssh.go` `sshRefusal`.
   - **Summary:** on a farm machine joined with `--farm-for all`, the new step narrows its role to this one machine, which is the defect F6 fixes.
   - **Evidence:** the message names `peerengine.FarmForCommand(nil, self)`, which is `lym peer join --farm-for <self>`. It only adds "keeping the names it covers already in the list", and a farm-for-all role has no names to keep.
   - **Reachability:** the function's own doc gives the usual cause: "A farm machine that has not run `lym peer start` holds no line for this machine's key". Such a machine can well be farm-for-all.
   - The caller cannot see the far machine's role, so the text has to carry the condition: run `--farm-for` only when the machine does not already run tier runs for every sender.

2. **LOW**: F2, `sshConn.Close` in `lymnet/peerservice/sshlink.go`.
   - **Summary:** `Close` can now block for `sshReap` (5 s) while `d.linkMu` is held.
   - **Evidence:** `link()` calls `_ = held.conn.Close()` under `linkMu` when a tailnet link replaces an SSH one. An ssh whose server no longer answers does not exit when its input closes, so it waits out the 5 s before the kill. During that time `linkedTo`, `linkedAt`, `wakeLinks` (the `Run` loop) and `dropLink` stall. The stall is bounded.

3. **LOW**: F5, removing the old key after the record lock is released (`LearnPeer` and `AdmitPeer` in `lymnet/peerengine/learn.go`).
   - **Summary:** a machine taking the freed name in that gap can lose its key.
   - **Evidence:** after the update returns, a concurrent `LearnPeer` can add a new entry `alpha`. Its `ensurePeerKey` finds the not-yet-removed `peer-alpha` files and reuses them, and `removeRenamedPeerKey(dirs, "alpha")` then deletes them. The old `renamePeerKey` ran wholly inside the record lock.
   - The window is very narrow: it needs a rename and a new machine under the old name at the same moment. This comes from reading the code; I did not run it.

No concrete breakage found for the proposals in F1, F3, F6, F7, F8 and F9–F12.

Tool calls: none.
