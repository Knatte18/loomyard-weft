# landingshed tests: run a real gate in the hub flow, cut narrow tests

`TestFinalize_OverRealHub` now drives `Finalize` with a real shell command as its gate, run by the real verify code.
The one rig that lands over real pairs can therefore check what reaches the parent,
and narrow tests over fakes and separate hubs are removed.
Only tests and research docs change.

Besides the landings it already made, the flow now checks on one hub that:

- a failing gate, and a gate that leaves the task worktree dirty, land nothing;
- a parent holding an unpushed commit that is no owed landing, or diverged from its upstream, is not merged into;
- a parent that moves twice, the second time with a commit that conflicts with the task, is merged and gated again,
  and the tree that lands is the one the last gate passed;
- with squash and pushes off, a failed read of the landed paths still records the landing,
  and a second `Finalize` makes a done mark that failed;
- ignored leftovers of a directory the parent deleted are removed on a landing and on a resume,
  while a file no rule ignores and a nested repository stay.

The leftovers step replaces `TestFinalize_RemovesIgnoredLeftoversOfADeletedDirectory`, which built a hub per case.

## What is removed

Among the `Finalize`, pre-merge and commit-status tests this change cuts, a narrow test or row stays
only when it alone guards against lost work, an ungated landing, a wrong push, removal of a pair in use,
or a record or run state written wrong.
Cheap rule tables, report parsers, config tests and repository guards are exempt and stay.
Changes to wording, call order, log lines or flag defaults can now pass the tests unseen.
The removed assertions on merge, mark and push order, message composition and commit status have no replacement.

The shared fixtures of the landing tests move to `internal/landingshed/landing_fixture_test.go`.
The research docs under `docs/research` record the cut and the stand-ins that remain.

Two tests in `finalize_unlocked_test.go`, of the steps before the parent-side merge, stay with fewer cases,
each only for the risk named here:

- `TestFinalize_LockFreePassMergesTheUpstreamTipOfAnAheadParent` guards against a parent's unpushed commit being merged;
- `TestFinalize_LockFreePassStops` guards against landing a run origin has ended, or past a failed read of the parent,
  and against merging the wrong parent tip when the landing needs GitHub.

## Figures for `internal/landingshed`

| | before | after |
|---|---|---|
| production lines | 13695 | 13695 |
| test lines | 16744 | 15169 |
| top-level `Test` functions, `TestMain` included | 137 | 120 |
| git processes started by the package's integration tests | 1073 | 812 |

## To check by hand

- The test of a failed read of the landed paths, in `stepLandsUnsquashedWithPushesOff`
  in `finalize_integration_test.go`.
- The test of a failed done mark with pushes off, in the same step.
- The rows of `TestFinalize_OwnerChecks` in `finalize_owner_test.go` for three refusals:
  a reconcile error, an origin that turns unreachable under the lock, and an unreadable owner after the merge.
- The transient error class `TestFinalize_OwnerChecks` requires, which must be the git-transport class
  and no looser one.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
