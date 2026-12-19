# fabriccli: fold the tier1 tests into broad flows

`internal/fabriccli`'s tier1 tests already ran as ordered scenarios over shared hubforge templates.
Their cost was the fabric verbs they ran, not their fixtures.
This change folds the overlapping scenarios into fewer flows.
It drops the CLI re-tests of rules that `internal/fabriccore` rows or the `internal/fabricengine` and `internal/pairteardown` tests already pin.
Each verb keeps its CLI contract: envelope keys, exit codes, flag and environment mapping, and cwd resolution.

Git processes for a whole tier1 run of the package fall from 4,997 to 3,502.
The before figure is the package's last whole run on the base tree; the after figure is a whole run of the branch, with every test passing.
That is a fall of 30 percent, under the half the work aimed for:
about 3,700 of the 4,997 were verb runs, and copying a hub costs about two git calls, so sharing fixtures had little left to save.

## What changes

- `TestCommand_CloneFlow` in `cli_test.go` is one serial flow over one pair of bares.
  It runs the engine's refusal of a one-URL clone of an unbound weft, then the CLI clone.
  Under a worktree seam that fails on the new prime, the clone asserts `seam_warning`, the seam firing before the hub walk,
  every reinterpretation marker committed and no orch mail.
  Next come the second clone whose hub walk fails, the three reconciles, and the pull under the failing seam.
  `clonereinterpret_integration_test.go` and `worktreeseam_integration_test.go` are folded into it and deleted.
- `TestCommand_PushAndSyncFlow` in `pushsyncstatus_integration_test.go` takes over the steps of the hub-mutation and skip-push scenarios:
  the bypass push, the prime's push, a task pair's push and unwire, and, with `FABRIC_SKIP_PUSH` set, push, sync and add.
  One bypass push now asserts both upstreams and the trace sink.
  One added pair serves both the teardown-lock step and the task-pair sync.
  `hubmutation_integration_test.go` and `weftskippush_integration_test.go` are deleted.
- `TestCommand_AddAndReconcileOverOneHub` gains the pre-flight envelope check, that a refused add carries neither `mutations` nor `partial`.
  It builds the leftover warp with two git calls, replacing the add, land and remove cycle the hub-mutation scenario ran.
- `TestCommand_RemoveScenario` lands its pair on a copy of the one-pair template and runs on two copies instead of five.
  The owed refusal, the lost ledger and the dropped landing run in sequence on one copy.
  The `landedPairHub` registration is deleted.

## Dropped, with where the rule is held

- Adopt-remote: the archive-tag rows of checkout and reconcile, and the two no-origin rows.
  The weft adoption rules are `fabriccore` rows, and `fabricengine`'s reconcile test covers `weft_recreated`.
- Cleanup: the squash-merged and never-merged branches and the dry run of the open-PR step.
  Also the no-board-file run, the set-aside tags and the unlisted names of the origin-only sweep.
  Those candidate and sweep rules are `fabriccore` rows and `fabricengine` cleanup tests.
  The step keeps one open-PR branch kept and one landed branch deleted, and one origin-only branch swept and one kept for a standing run.
- Remove: the `--force` and `--remote` rows of the owed-landing refusal, the plain-flag dropped-landing row, and the pushes-still-off teardown row.
  One row of each remains, and the refusal and teardown run the same path whatever the flag.
- Anchor: the killed-move resume and the child forked before its parent's move.
  The move record's resume is a set of `fabriccore` rows, and the child's anchor follows from the per-worktree marker that the pair move step asserts.

## To check

- The pushes-off teardown and the owed-landing refusal are `pairteardown` rules with no test in that package.
  The one remaining row of each is all that pins them.
- The clone flow now clones from a warp whose `backend/` holds a directory where the Claude instructions file renders.
  Its reconciles therefore run with that seam failing on the prime, and they pass as before.

## Merge danger

**Door:** two-way
**Blast radius:** tests
