---
round: 1
focus:
  - "internal/fabricengine/snapshotread.go and executor.go: does the reader read each field once a phase, read again only on an answer's `Reread` or under a later phase's lock, and is every field marked a cursor one the rule really re-asks within a phase?"
  - "internal/fabricengine/snapshotread.go: does every in-process ref read (`branchTip`, `branchExists`, `localRefs`, worktree list, upstream, `HEAD`) fall back to git when `extensions.refStorage` is not `files`, and is the per-directory probe cached correctly?"
  - "The verbs add, clone, checkout, detach, cleanup and its remote warp, prune, remove and remote teardown, takeover, task-branch discard, reconcile and origin reconcile: does each pass the reader to `runRule` and lose its own read closure, and does the diff leave any of them on a private read?"
  - "internal/gitrepo/remote.go `LocalConfig`: does it read only the repository's own file, match section and key case-insensitively and the subsection exactly, and refuse other keys; do all its callers in the engine pass keys it accepts?"
  - "The hooks-path read: the answer key asks for a new gitrepo typed read of `git rev-parse --git-path hooks`; the diff adds none and reuses `HooksDir`. Does the engine's reader serve the hooks path through it, and does `cmd/lym/gitrepoboundary_test.go` need any change?"
  - "D8 behaviour held: locks taken (remote-refs lock included, origin reconcile's lock callback through the reader's handles), mutation-record entries, error types and sentinels, refusal timing, and the archive tag before teardown of a records branch."
  - "D9 and the acceptance criteria: exported signatures of `internal/fabricengine` unchanged, nothing outside fabric changed, and D7's lock-interleaving test for a field asked before and under a lock actually exercises the value written between the phases."
  - "The takeover lock-wait test seam added in takeoverwrite.go and its test: is the seam wired the way the merge and push locks' seams are, and does the test assert what its name says?"
  - "Test economy and the builder-call cap: new tests against existing coverage, and whether `TestEngineTests_StayWithinTheBuilderCallCap` still holds at the cap the record names."
  - "_lym/landing/summary.md claims (publish step, cursor fields, hooks read, exported API unchanged) against the diff, and its Merge danger door and blast radius against what the diff changes."
---

Seed focus from the decision record, the change description and the diff stat of `fa3bcbd4d..HEAD`.
