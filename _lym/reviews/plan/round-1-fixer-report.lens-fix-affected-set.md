```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each set-premise finding's search and check that the fix covers every member.

List: findings left unchecked
- F2: no new search. My context already holds the full caller grep: `pushclasses:202`, `boltpullfirst:451-464`, `onerepository:486/539/541` and `boltreplayers:139`, and the fix covers each of them.
- F3, F10, F14: no new search. My context already holds the full searches (`onerepository` boardkit/shedrun/boardengine uses, the `worktreeseam` imports, the callers of `UpstreamRunUnfinished`), and the fix covers each.
- F5: no new search. The set is the moved verbs. The plan pins a literal list for the pull (card 7), the Bolt pull seam test and `PullThenCommitWritten` (card 8), the hub pull (8), the fast-forward (9), the reconcile (11), and a set-aside replay (5, 6). That covers the set.

Findings:

1. MEDIUM — card 6, the Weft bullet ("each commits opaque bytes in a notes file under the run directory `RunDirForTest(location, "neve")` names").
   The fix moves the commit of the row "A run's commits are set aside under tags when the entry is done on origin and the rest replays", but it does not move that row's assertion. The assertion still checks the literal `_lym/shed/neve` path. Once the commit sits under `RunDirForTest`'s directory, the check passes even if the replay keeps the run's files, so the row stops pinning that the replayed tip no longer tracks the run directory.
   Evidence: `replay_integration_test.go:393`, `if got := gitkit.LsFiles(t, weft, "_lym/shed/neve"); len(got) != 0`. F9's own search for `_lym/shed` finds it, and card 6 names only `:324` and `:371`.
   The assertion should read the same `RunDirForTest` directory.

2. LOW (outside this fix's reach, noted only): the same `_lym/shed` search also finds literal shed paths in other fabric tests that no card of this part touches. These are `originreads_integration_test.go:59`, `remove_finish_integration_test.go:59`, `remove_localmode_integration_test.go:106-107` and `anchorchange_integration_test.go:779`. None is F9's set, which cites the replay file alone.
   Separately, `landing_integration_test.go` imports boardkit/heddleengine, and no card covers it. These are not findings against this change set.

Tool calls:
- One grep for `_lym/shed` across `internal/fabricengine/*_test.go`, plus a list of the files using `boardkit.`/`heddleengine.`. My context held F9's three cited lines but not the rerun search across the package.
