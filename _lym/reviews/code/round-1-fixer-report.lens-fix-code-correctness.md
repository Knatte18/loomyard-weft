```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness lens).

I found one LOW issue.

**LOW: markers left by a clone that fails before its commit are never committed**

- **Changed text:** `internal/hubreconcile/reinterpret.go`, `MarkReinterpretationsOnFirstWrite` (the `fileExists(marker)` skip), with its calls in `internal/fabriccli/clone.go` and `internal/hubreconcile/walk.go` (`written := … marked...`).
- **Summary:** when the clone writes markers and then fails before `b.Commit`, no later walk commits them.
- **Trace:**
  1. A new two-repository clone writes the markers.
  2. `configsync.ReconcileHubWideAt` or `b.Commit` then fails. A partial failure inside the marking loop leaves its earlier markers the same way.
  3. `AbandonSeededClone` is a no-op without a seed, so the markers stay untracked on the board.
  4. The next walk skips existing markers in `MarkReinterpretationsOnFirstWrite`, and also in `applyReinterpretations`. They never enter `written`, so `PullThenCommitWritten` never commits them, while it can commit config files it changes.
  5. A second machine that joins then sees config files with no marker for those changes. Its walk judges the new hub's files and can raise the loom and orch flags again.
- **Bound:** this needs a failed clone first. A `--single-repo` clone removes the hub and is not affected. I traced this from the code and did not run it.

The rest holds:

- **Signature change:** `applyReinterpretations` is back to its earlier signature, and both callers in view (`walk.go` and `reinterpret_test.go`) match it.
- **Walk restore:** a failed board write still restores the markers the walk wrote, because `snapshotConfig` covers them.
- **Clone test:** `TestCloneAndWire_NewHubMarksEveryReinterpretationAndMailsNothing` was seen failing on the mailed flags before the fix.
- **Walk test:** dropping `marked...` from `written` would leave the markers untracked, which its tracked-marker assertion catches.

No further tool calls, and no throwaway repositories.
