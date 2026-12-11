```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the change set against its callers, tests and docs.

**Findings whose set I left unchecked:** none. I reran the searches for F1 (writers of board config), F2 (references to the study) and F4 (first-write claims); F3 and F5 are single sites.

**1. MEDIUM: the "stopped clone" claim does not hold on the documented recovery path**

- **Changed text:**
  - `internal/hubreconcile/doc.go`: "The walk does the same for such a board, as a clone that stopped before its config write leaves."
  - `internal/hubreconcile/ensure_integration_test.go`, the first-write test's doc: "A clone that stopped before its config write leaves such a board."
  - `_lym/landing/summary.md`: "That covers a clone that stopped before its config write."
  - `pattern/PATTERN-config-layers.md:210-212` names only the clone and the walk as writing first.
- **Summary:** `lym fabric reconcile` writes the hub-wide base files on the board without marking, so the next walk finds config there, judges it and mails the same flags.
- **Evidence:**
  - `internal/fabriccli/fabric.go:699`, in `runReconcile`, calls `configsync.ReconcileHubWideAt(boltDir, ...)` and commits. It does not call `MarkReinterpretationsOnFirstWrite`, and my grep of `fabric.go` found no walk call before it.
  - `CloneAndWire`'s doc names this verb as the way to finish a stopped clone: "the operator completes the wiring with `lym fabric reconcile`".
  - The claim holds only if a verb that runs the walk comes before `fabric reconcile`.
- **Possible change:** call `MarkReinterpretationsOnFirstWrite` in `runReconcile`'s board write, before line 699, and add the marker paths to `written`. Otherwise, narrow the sentences above to a stopped clone whose next writer is the walk.
- **Not traced:** `internal/configcli/hubwide.go:220-248` also calls `ReconcileHubWideAt`. I did not check whether it can run on a board with no config.

I created no throwaway repository.

Tool calls (4 of 6):
1. Grep for first-write names and phrases: my context lacked the repository-wide set for F4.
2. Grep for `ReconcileHubWideAt` callers and reinterpretation docs: my context showed only the clone and walk callers.
3. Grep for the study slug and clone-output docs: my context showed only the two files F2 named.
4. Read `fabric.go:640-730` and grep for walk calls: my context lacked `runReconcile`.
