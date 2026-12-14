```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1–F5 change set.

**Sets I left unchecked:** none from a review finding. For F1, the routing of `aheadOfSetter` through `writeThroughDeferredPush` is still pinned by no test, which F1's own fallback allows, so the fixer-report should say so.

**Findings**

1. **LOW.** Changed text: the F3 comment on `writeThroughDeferredPush` (`internal/loomcli/aheadwiring.go`). Its twin in `_lym/landing/summary.md:3` was left as it was.
   - Line 3 still says the row halted "while another board push held the board lock".
   - F3 established, and the new comment says, that the deferring lock is the board write lock, held by any board write or pull.
   - The quoted error names only "a held board lock", so the holder being a push is unsupported.

2. **LOW.** Changed text: the new `HasUnpushed` assertion in `internal/loomcli/readsfamily_ahead_test.go` (F1). The `## Tests` section of `_lym/landing/summary.md` was not updated.
   - That section lists only the `TestClassAndMark` row and `TestWriteThroughDeferredPush`.
   - It omits the added pin that an unchanged `SetAheadOf` pushes a standing board commit.

The other siblings I checked agree with the change: `internal/shedtransient/doc.go`, the `TransientBoardPush` first line, and the `aheadwiring.go` constant and setter comments.

**Tool calls**
- Grep for deferral and lock-holder wording: my context lacked the sibling statements across the repo.
- Read `internal/shedtransient/doc.go:1-30`: the file was not in context.
- Grep for callers of the pushed board writes (F5's set): the caller list was not in context. Finalize's done mark and the plan-ahead rows are covered by the new summary bullet.

No throwaway repositories created.
