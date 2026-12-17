# Fold host merge and tented smoke subtests that repeat a confined run

The heaviest test packages are `internal/creelcli`, `internal/fabricengine` and `internal/gatecli`.
In `internal/fabricengine`, most of the time goes to three host git tests that cannot run in parallel.
Each of their git calls runs confined, so each merge step costs seconds.
This change cuts the confined runs that repeat what another subtest already runs, and keeps every assertion.

## Changes

- `TestHostMerge_StepsActOnTheOwnBranchOnly` (`internal/fabricengine/broadhostmerge_linux_test.go`) makes six merges instead of ten:
  - the fast-forward and the parent commit only origin holds are now one merge;
  - the planted records `FETCH_HEAD` link is checked during the detached-head merge;
  - the conflict subtest runs with HEAD on another pair's branch, and checks the refused continue with a source off the parent before its valid continue;
  - the merge-gone refusal writes the aborted merge's record back, instead of making a new merge only to reset it.
- `TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts` reads each stage form's facts once and checks both nested repositories.
  Before, its two pathspec-free forms read the same facts twice.
- The tented broker smoke in `internal/creelcli/smoke_broker_hostruns_test.go` drops its clean-merge call and its refused continue over an unresolved conflict.
  The flow still makes one call per merge step, which proves the step crosses the broker.
  The host merge test pins the in-run conclusion, and the merge core's tests pin the unresolved refusal.

## Design decisions

- The host git tests set `HOME`, `XDG_STATE_HOME` and `PATH`, and one calls `gitexec.StopReflogs`, all process-wide, so they still run serially.
  Running them in parallel was judged too fragile, and making a host step reuse one confinement is a production change.
  Both are left out of this change, so `internal/fabricengine` within 30 s in a whole-tree run is not its bar.
- `internal/gatecli` is unchanged, because its farm tests are being moved in a concurrent change.

## Measurements

The single-package runs below ran on Neve, one package per call, covering the tiers through tmux tests.
The earlier figures come from whole-tree runs on the same machine, which ran other packages at the same time.
So the two columns are not a like-for-like comparison.

| Package | Whole-tree runs before | Single-package run after |
|---|---|---|
| `internal/fabricengine` | 81–95 s | 30.4 s |
| `internal/creelcli` | ~140 s | 54.3 s |
| `internal/gatecli` (unchanged) | ~40 s | 70.6 s |

In the single-package run, `TestHostMerge_StepsActOnTheOwnBranchOnly` took 12.4 s and `TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts` took 10.4 s.

## Merge danger

**Door:** two-way
**Blast radius:** tests
