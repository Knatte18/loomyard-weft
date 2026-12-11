```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1–F6), looking for cases where the proposal itself is wrong.

**Findings**

1. **MEDIUM** — `internal/shuttleengine/tenter.go`, `checkStart`, the new socket-probe branch. The way forward it names cannot be carried out.
   - The text says to run `` `lym reed tent-socket-probe` `` from `dir` and "fix what it names".
   - The verb takes its `--connect` and `--bind` flags from the check, which builds them in `CheckSockets` (`sockets.go:96-102`). Its own `Long` text says "it is not a verb to run by hand."
   - Run bare, it connects and binds nothing and prints nothing.
   - So an operator cannot reproduce the failure, and the message gives no probe output to read.
   - The error does wrap the tenter output (`%w` of err, with `checkOf`'s "the start's program exited N: …"). The way forward should point at that wrapped output instead.
   - The proposal also drops `refusedStart`'s "approve the config" hint for every `ErrRefused` from the second start. A layer or config that went stale between the two starts now gets no approve hint.

2. **LOW** — `internal/tenting/sockets.go`, `SocketProbeReport`, with `isClosedDirectory`. Erroring on any other bind failure can now block every start with no remedy.
   - `bindDirs` always holds the identity and broker run directories under the user state directory, plus the creel directory.
   - A user state path long enough to pass the roughly 107-byte `sun_path` limit now makes every tenter check start fail inside the probe.
   - The error's way forward is "fix what the error names", and the policy cannot be narrowed to fix a path length.
   - Before the change, such a start passed, silently unchecked. The reviewer chose the loud failure, but nothing in the proposal gives that operator a way out. The Go-side `net.Listen` errno for an over-long path was only unverified in the review. The red-check showed the new test row fails on the old behavior, but not that EINVAL is what Linux returns.

3. **LOW** — `internal/shuttleengine/doc.go`, the new check-start sentences. They understate what the probe covers.
   - The doc says the probe makes a canary in "each tmux socket directory" and lists sockets "there".
   - `tentGuards` (`tenterreach.go:50`) gives `Canaries` and `Listed` both the tmux directories and reed's socket directory (`socketDirs` includes `filepath.Dir(serverSocket)`).
   - The doc omits reed's directory from the canary and listing part, though its own earlier sentence names reed's directory as guarded.

**Checked, no finding**
- **F1:** the build constraint is sound. `TestTentReach` is the only symbol the file defines, so other files cannot lose a dependency. It uses `shell.Posix()`, so the removed Windows skip was not needed.
- **F5:** the save-ordering conditions hold.
  - `RemoveStrand` deletes records after `reconcileApplyPersistLocked` returns nil, because that function ends in `SaveState`. It also deletes them after the emptied-session save.
  - `ReplaceStrand`'s `addErr == nil || applyErr == nil` is correct. `addErr == nil` implies the post-add save succeeded, and the non-save add failures are persisted by the tail save.
  - If `addStrandLocked` fails after a reclaim, nothing is saved and the holder's record stays, which matches the on-disk state.
  - The only non-test callers of `removeStrandLocked` are the three the review named. Existing tests call it directly with an unchanged signature.
- **F6:** `lym loom validate-description` returned ok with `tenting`.

**Tool calls:** none. My context already held every file I judged.

No throwaway repositories created.
