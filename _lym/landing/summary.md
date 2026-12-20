# Fold forkaudit's tests onto one fixture per flow

`docs/benchmarks/test-package-cost-ranking.md` ranks `tools/forkaudit` among the costliest Go test packages by the processes and git calls its tests start.
Most of those came from a records repository built per subtest, with four to six git calls per run in it, and a script run per subtest.
The tests now build each fixture once and check many outcomes on it.
Only `tools/forkaudit/forkaudit_integration_test.go` changes.

| `tools/forkaudit` | Before | After |
|---|---|---|
| Processes | 317 | 174 |
| Git calls | 268 | 138 |
| Top-level tests | 4 | 4 |

## What changes

- `TestForkauditTraceCrossCheck` puts every case's fork in its own run of one hub, with one records repository, and runs the script once over all of them.
  Each former row is a subtest that checks its forks' per-fork cells and its report lines on that shared report.
  The per-arm cross-checked counts are checked once on the shared report, as worked totals over every case.
  A second script run, `--runs rb` with no records directory, checks that a fork the first run cross-checked loses its cross-check and that the header says so.
- `TestForkauditReport` runs its rows as ordered steps over one set of directories, placing the transcripts once.
  A failed step ends the test.
  The identical-second-run step compares against the previous step's report instead of making its own first run.
- `recordsRepo` writes every run's commit and ref with one `git fast-import` stream after `git init`.
  Each run's commit still has the initial commit as its only parent, so no run's history holds another run's state.
- `auditReport` is the one place that runs the script, requires exit 0 and the `--out` path on stdout, and reads the report.

## Design decisions

- `TestForkauditRefusals` is unchanged: its rows build no repository and each needs its own directory state.
- Every rule a folded row checked stays as a subtest's assertion.
  Two checks that the report had no `Card pack disagreements:` section now check that the report has no disagreement line for `agent-rt` or `agent-rw`.
  The section itself appears in the shared report, since another case's fork, `agent-rv`, disagrees.
- `git fast-import` runs through `os/exec` because it reads its stream on stdin, which `gitkit.Git` does not take.
  The package's test binary sets the hermetic git environment process-wide, so the import inherits it.

## Merge danger

**Door:** two-way
**Blast radius:** tests
