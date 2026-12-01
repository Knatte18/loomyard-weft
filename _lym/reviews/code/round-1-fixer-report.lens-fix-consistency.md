```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 rename (`swapPushRecorder` to `registerPushRecorder`) for stale twins and sibling disagreement.

**Finding 1 — LOW**
- Changed text it concerns: the rename's twin comment at `internal/fabricengine/commit.go:49`, "spawnDetachedPushFn is a package-level test seam; tests swap it for a recorder."
- Summary: the comment is a sibling of the renamed helper and still says tests swap the seam, which is the wording F1 removed elsewhere.
- Evidence: the `init` in `export_test.go:460` now sets the seam once, and tests only call `registerPushRecorderForTest`/`RegisterPushRecorderForTest` to add a root. The one remaining swapper is `coalesce_test.go`, which the review says swaps the seam in two rows of `TestCoalesceFlagged_PendingFlags`. The comment is therefore partly accurate, but a reader meets the stale "swap" idea the review called a source of confusion.
- Weight: this is a judgment call, and F1 named only the three sites the fixer changed.

**Finding 2 — LOW**
- Changed text it concerns: the `TestCommit_InvokesPushRecorder` doc at `commit_integration_test.go:84`, which says the commit "calls spawnDetachedPushFn once".
- Summary: it is still correct under the new routing, so nothing needs changing. I note it only to say I checked it.

No other stale reference to `swapPushRecorder`, `SwapPushRecorderForTest` or "swapped push seam" remains. My grep covers `internal/` for both `.go` and `.md` files. In the same package, the doc comments in `export_test.go` at 425–435 and 512–517 agree with the new names. All six files compile, per the fixer's `go vet`.

Tool calls:
1. Grep for "swap" and "PushRecorder" across `internal/` and `docs`, to find twin comments the fixer's own grep, which covered only the old names, could not show.
