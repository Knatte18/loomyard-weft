```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix changed.

no findings

- **`teardown.go`, failed sandbox clear:** with a recorded anchor `sub`, the way forward names `<hub>/<slug>/sub`. With no record, `NamedWorktree` answers `.`, so it names the worktree root, which the existing `/hub/slug` assertion in `teardown_test.go` expects. If `NamedWorktree` fails, it also falls back to the worktree root and keeps the original clear error. No signature or caller changed.
- **`sandboxclear_integration_test.go`, new row:** the record lands where `NamedWorktree` reads it, and `cmd.Dir` exists. With `AnchorPath()` swapped for `WorktreePath()`, the parent's rerun of the final test failed that row.
- **Other edits:** the `geometry.go`, `plancontext.go` and `doc.go` changes are comments only. The stencil edits are fixed text that adds no marker, and the gate run over `contracts/stencils` and `internal/pattern` passed.

No further tool calls, and no throwaway repositories created.
