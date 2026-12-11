```yaml
lens: fix-consistency
outcome: reported
```

Task: the fix-consistency lens on the round-1 fixes to `_lym/discussion/decision-record.md` and `support-log.md`.

1. **BLOCKING**: D2's new removal points cut D3 and D4's relaunch off from its own scope check.
   - Changed text: D2 now says reed removes the record "wherever it clears that binding: at a hold, at reconcile, at the repair of a conflicting binding, at a server rebirth, and with the strand."
   - Siblings that still depend on the record:
     - D4: a task "ends or relaunches only strands it started, by the identity record's starter".
     - D3 (rewritten): the broker "resolves the target pane of an `end` or `relaunch` from the target strand's identity record" and refuses when `reed.json`'s `paneId` differs from it.
   - Evidence: reed relaunches only a held strand ("A strand that is not held … is refused", `internal/reedengine/hold.go:91`). A hold clears the pane binding (`hold.go:53`), so under D2 the record is already gone.
   - Effect: every brokered `relaunch` and `replay` of a held, reconciled or reborn strand loses the starter that D4 checks and the pane that D3 resolves. A held strand's `paneId` is also `""`, which D3's comparison cannot use.
   - The tmux-tier `replay` row and the broker table's per-kind `relaunch` rows therefore describe requests the record now refuses.
   - What needs to be stated: either a starter record that survives a cleared binding, separate from the pane-keyed record, or how a relaunch target with no live pane is placed and scoped.

2. **MEDIUM**: D1's Bound claims a bind check over creel's directory that D7 does not clearly make.
   - D1 (new): the launch check "refuses a tent that can write, redirect or bind a socket in creel's hub socket directory".
   - D7's bind probe "binds a socket in each directory above". The nearest list before that sentence is the canary directories (both tmux directories and reed's socket directory), not creel's hub socket directory.
   - The guard over creel's directory comes from `guardedPaths`, and the shell probe tests that with a regular file. D7's own sentence says that file test misses a `socket` grant (`internal/tenting/tenting.go`, `probeScript`).
   - So a socket-only grant on creel's directory, the case F12 raised, is caught only if "above" also covers the guarded-paths paragraph. D7 should name the bind directories explicitly, creel's hub socket directory included.

3. **LOW**: the `PATTERN-strand-broker` line is left stale against the widened D7.
   - It still ends "a tent reaching a tmux socket is refused".
   - D7's title, the Goal and the `docs/overview.md` review criterion now say "the user's tmux sockets or reed's socket", along with the guarded creel and identity directories. The PATTERN twin was not updated.

No throwaway repositories created. No further tool calls made.
