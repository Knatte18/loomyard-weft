# Fold host merge and tented smoke subtests that repeat a confined run

`internal/fabricengine`, `internal/creelcli` and `internal/gatecli` are among the heaviest test packages.
The host git tests run each git call confined, so each repeated merge or read costs seconds.
This test-only change cuts repeated runs in `internal/fabricengine` and `internal/creelcli`.

## Changes

- `TestHostMerge_StepsActOnTheOwnBranchOnly` (`internal/fabricengine/broadhostmerge_linux_test.go`)
  folds the repeated merges into other subtests:
  - the fast-forward and the parent commit only origin holds are one merge;
  - the planted records `FETCH_HEAD` link is in place during the detached-head merge;
  - the conflict subtest runs with HEAD on another pair's branch,
    and checks the refused continue with a source off the parent before its valid continue;
  - the merge-gone refusal writes the aborted merge's record back instead of making a new merge to reset.
- `TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts` reads each stage form's facts once and checks both nested repositories.
  Before, its two pathspec-free forms read the same facts twice.
- The tented broker smoke (`internal/creelcli/smoke_broker_hostruns_test.go`) drops its clean-merge call.
  It keeps the continue refused over an unresolved conflict,
  and now also checks that the committed result of its other continue crosses the broker.

## Design decisions

- The host git tests still run serially.
  They set `HOME`, `XDG_STATE_HOME` and `PATH`, and one calls `gitexec.StopReflogs`, all process-wide,
  so running them in parallel was judged too fragile.
- Making one host step reuse a single confinement is a production change and is left out.
- Pruning `internal/gatecli` is left to a later change.

## To check

- `internal/gatecli` is unchanged and over the 60 s budget: 70.6 s in a single-package run on Neve.
- The target for `internal/fabricengine` was 30 s on Neve; its single-package run ended just over, at 30.4 s.
  No whole-tree time for it was taken after the change.
- The tented smoke's assertions on a merge step's answer across the broker
  (`internal/creelcli/smoke_broker_hostruns_test.go`, `checkGatedKindsRunOnTheHost`):
  check that the `unresolved` paths of a refused continue and the `committed` result of a finished one
  cover what the dropped clean-merge call leaves out.

## Merge danger

**Door:** two-way
**Blast radius:** tests
