```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed (F1, F3–F8) and report only a case that breaks them.

**MEDIUM — `internal/hubreconcile/walk.go#recordConfigWriter` (F1 proposal)**
- **Summary:** the writer file records the running build unconditionally, so an older build's walk overwrites a newer build's identity and the build-skew class is lost again.
- **Evidence:**
  - `ensure` re-walks whenever the stamp's `BuildKey` differs from the running build's key. That is the case when a newer build N reconciled the hub and an older binary O is still running.
  - O's walk reaches `reconcileHubWide`. When `res.Skipped == ""`, even with nothing to commit, it calls `recordConfigWriter(boardDir)`, which writes `buildvcs.Running()` (O).
  - A later refusal by O of N's value then meets `RefusalOfNewerBuild` with `stamped.Revision == running.Revision`, so it returns the plain refusal and the halt classes as `producer-hard-failure` again.
  - This is the F1 failure with a different trigger. The old stamp had the same overwrite flaw, so it is not a regression, but the proposal's claim that the writer file names the newer build is false once O walks.
- **Suggested change:** write the file only when the existing file does not name a newer build (revision differs and commit time later). Alternatively, record the newer of the two identities.
- **Test gap:** no row covers an older build running after a newer one.

**LOW — `_lym/landing/summary.md`, Design decisions (F1/F8 consistency)**
- **Summary:** the bullet still says "The stamp is per machine and names the build that last reconciled on this machine", though the fix moved the source to the config writer file. The Tests line "missing or malformed stamp" is stale the same way.
- **Evidence:** the F1 edit changed only the "A refusal on a hub a newer build reconciled" paragraph (lines 21–22) of `_lym/landing/summary.md`.

**No findings** for F3, F4, F5, F6, F7 and F8.
- **F3:** `classRefusal` keeps the guided-error path unchanged.
- **F4:** the warning flag resets only on a successful read, which is the intended once-per-run behaviour.
- **F5, F6, F7:** the edits are doc-only.
- **F8:** the validator accepted the new text.

Tool calls: none; the context already held every file the lens needed. No throwaway repositories created.
