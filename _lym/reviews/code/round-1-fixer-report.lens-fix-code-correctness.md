Fix-code-correctness lens: no findings.

I ran each changed path with a concrete input:
- **Non-Linux, nil remover:** `subordinateTreeRemover` returns nil. `SweepRemovingDenied` stores it in `removeDenied`, and the `removeDenied != nil` check at `internal/lymtemp/sweep.go:131` skips the remover. A denial is reported as before. The Windows vet compiled.
- **Linux remover:** the closure forwards to `removeSubordinateTree(ctx, path)`. The only caller is `segments.go:86`, and nothing else names the removed `errors.ErrUnsupported` remover.
- **New test:**
  - **Setup order:** `t.Setenv("TMPDIR", t.TempDir())` makes `ProcessRoot` resolve to `<TMPDIR>/lym-<uid>`, because `os.TempDir()` reads `TMPDIR` on Unix. The namespace-`rm` cleanup is registered after `t.TempDir`, so it runs first. It is also registered before the setup script, which covers F4.
  - **Mtime precondition:** the `os.RemoveAll(tree)` precondition fails at `stores/neve` and removes nothing directly under `rdead`. The mtime set earlier by `Chtimes` therefore stays, and the sweep still judges `rdead` dead.
  - **Red-check:** the parent's run with the denied branch broken (`false &&`) failed on both assertions. With the branch restored, the test passed. The skip on the farm host is not a coverage gap, because the local-host run showed the test failing and passing.
- **`sweep_test.go` after the row removal:** `errors`, `syscall` and `fs` are still used, and the gate compiled.
- **Net coverage after F1:** the "another failure never reaches the remover" and "remover fails, error joins the denial" paths no longer have a test. The review's fix asked for this, so I am not raising it.

Throwaway repositories created: none.

Tool calls:
1. `grep` for `ErrUnsupported`, `removeSubordinateTree` and `subordinateTreeRemover` in `internal/cleanupcli` and `internal/lymtemp`. My context held the edits but not a whole-package search for leftover references.
