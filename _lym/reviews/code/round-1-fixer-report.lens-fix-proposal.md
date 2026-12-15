```yaml
lens: fix-proposal
outcome: reported
```

No findings.

Task: challenge the reviewer's proposals for F2, F3 and F4, which the fixer fixed as proposed. F1 is a decision finding and out of scope.

- **F2.** The fixer added a commit-subject assertion (`boardWriteCommitMessage` in `seedHead..HEAD`) beside the proposed uncommitted-files check. The subject check also covers the review's unverified worry. `spawnSync` is called directly at `board.go:344`, so a real pusher could start in the test binary. It starts only after `commitBoardFiles`, though, so it cannot commit first and mask a broken commit. The red-check confirms this. With `commitBoardFiles` disabled, the `AfterARunStatusWrite` row fails on both assertions. The other row passes, as it should.
- **F3.** The new doc text matches `internal/fabriccore/boltpull.go`. The leftover step is `FieldBoltLeftover`, read under the lock (`boltpull.go:145-155`). It commits as `ActionCommit` with `StoreBolt`. The dirty skip comes from `BoltSkipDirty` (`boltpull.go:224,234`), on a failed move or a dirty replay. This is the dirty case that remains, so "a board dirty with a file no replayer claims" is accurate. The sentences "reads under the push and board write locks" and "Under the locks it first commits" agree.
- **F4.** The `runCommit` doc is consistent with the `StoreBolt` case, which calls `CommitPathsHeld`. That call is the variant for a caller holding the lock, so "The verb holds its board write lock" is accurate. The comment lint passes.

Calls made (1 of 6):
1. `grep` on `internal/fabriccore/boltpull.go` for the dirty and leftover handling. My context did not show how the Bolt pull treats leftovers, which the F3 wording rests on.

No throwaway repositories were created.
