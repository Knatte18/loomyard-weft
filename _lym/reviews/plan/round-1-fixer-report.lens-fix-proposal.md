```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed, as the fix-proposal lens.

**Fixed-as-proposed findings:** F1, F3, F4, F5, F6, F7, F8, F10, F11, F12, F13, F14, F15, F16, F17, F18, F19, F20, F21, F22, F23, F24.
F2 followed the parent's ruling, so I did not challenge it.

**Findings**

1. **MEDIUM — F3, `02-peer-setup-script.md` step 3.** The text can't be carried out as written, because the lock can't span the install.
   - The text says "Every other step inside that directory runs as the farm user, through `runuser -u`". It also says "the script first takes `lymdirs.FarmServerLockName` with `flock -n`", and that the new `lym` is "written ... to a temporary file beside the target and renamed onto it".
   - If the lock, the SIGTERM wait, the write and the rename are separate `runuser` calls, each call's `flock` is released when that process exits. A server could then start between the lock check and the rename.
   - The plan needs the whole sequence in one `runuser … sh -c` that reads the piped `lym` on stdin, and the card should say so.
   - The `cmp -s` "run so over the piped file" also needs that stdin, and a single stdin stream can't feed both `cmp` and the later write.
   - The card should say the piped bytes are first saved to a farm-user temporary file inside that one process, then compared, then renamed.

2. **LOW — F4, `02-peer-setup-script.md` `dropAppliedRevokes` paragraph.** A narrowed peer's own dropped port blocks its own re-approval.
   - `pinHubs` (`internal/peerengine/record.go:237-241`) marks every `Revoked` port as used and skips only the peer's own `Peers` hubs (line 230).
   - If a peer is narrowed to fewer hubs and then re-approved for the dropped hub before the script runs, the dropped hub's old port is in the peer's own `Revoked` entry. The peer gets a new port while its old key line still names the old one.
   - This is harmless to safety, since both ports are held. It makes the key line churn and strands the old port until the script runs.
   - The card should say that `pinHubs` skips the approved peer's own `Revoked` entry when it reuses ports, or accept the churn in a sentence.

3. **LOW — F8, `11-relay-key-line.md` `Dirs.Path`.** The `PATH` is frozen into the key line at approve time.
   - A later toolchain change on the operator's `PATH` doesn't reach the line, because `SyncLinkLine` only touches the line of the peer it runs for and "touches no file when the content already matches". A later `approve` from a shell with a different `PATH` rewrites that peer's line.
   - The card should name this: the line holds the `PATH` of the last approve, and re-approving a peer refreshes it.

4. **LOW — F23, `01-farm-entry.md` `start` subtest.** The `/proc` read by pid-file pid assumes the server shares the test's PID namespace.
   - `lymbin.StartFarm` gives the server user and mount namespaces. I found no `unshare`, `--pid` or `--fork` string in `internal/testkit/lymbin/farm_linux.go`, so the namespaces are probably built elsewhere and I could not confirm what they are.
   - If a PID namespace is used, the pid file holds a pid that is invalid on the host. The fix should name that the pid is read in the test's own namespace, or read the command line another way.

**No finding:** F1, F5, F6, F7, F10 to F22 and F24.
- F6: the proposed "no link is redialing or awaiting its first dial" conditions are bounded by `RedialGrace` (30 seconds) and `FirstDialGrace`, so a given-up forward still drains.

**Throwaway repositories:** none created.

**Tool calls**
1. One Bash call that read `internal/farmlisten/state.go` (`Redialing`), `internal/testkit/lymbin/farm_linux.go` (namespace flags) and `internal/peerengine/record.go` (`pinHubs`). My context did not hold these code files.
