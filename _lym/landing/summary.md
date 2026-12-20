# Fold forkaudit's tests onto shared fixtures to start fewer processes

`tools/forkaudit` is among the costliest Go test packages by the processes and git calls its tests start.
`TestForkauditReport` and `TestForkauditTraceCrossCheck` built their fixtures once per subtest.
Each now builds them once and checks many outcomes on them.
Only `forkaudit_integration_test.go` changes.

| `tools/forkaudit` tests | before | after |
| --- | --- | --- |
| processes | 317 | 174 |
| git calls | 268 | 138 |
| top-level tests | 4 | 4 |

Design decisions:

- `TestForkauditTraceCrossCheck` builds one hub and one records repository holding every case's fork, and runs the script once over them.
  Each case's fork is in its own run, so its per-fork row still depends on that run's records and trace file alone.
  A second script run over one of those forks covers the missing records directory.
- The cross-checked counts are asserted once, as totals per arm over every case, instead of per case group.
  The checks that no card pack disagreement is reported now name the one fork concerned, since the report is shared.
- `TestForkauditReport` runs its cases as ordered steps over one set of directories, and a failed step ends the test.
- The records repository is built with `git init` and one `git fast-import` stream, so its git process count no longer grows with the number of runs.

## Merge danger

**Door:** two-way
**Blast radius:** forkaudit
