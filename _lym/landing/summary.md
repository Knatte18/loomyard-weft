# Share one scratch repo across verifytree's table rows

`internal/verifytree`'s integration tests built a fresh scratch repository, six git calls, for every row of two tables.
The pause-hold table built one per row, and so did the table of runner crash, timeout and budget lines.
Each table now builds one repository and runs its rows over it in order.

- `TestVerify_ReadsTheRunnerCrashAndTimeoutLines` runs every row over one repository and verify directory.
  Each row's command fails, so it writes no record and leaves the tree clean, and the next row starts from the same state.
- `TestVerify_PauseHold` becomes `TestVerify_CommandEnvAndPauseHold`.
  Its rows share the worktree, but each row keeps its own verify directory, pause record and command files,
  so record, marker and log numbering stay per row.
  The two rows that dirty the tree remove their stray file when they end, and a failed row ends the test.
- `TestVerify_DropsStrandName` becomes that table's first row.
  It needed `t.Setenv`, which rules out parallel runs, and the pause-hold table already ran outside them.

Every rule the old tests checked stays as a row with its assertions unchanged.
No production code changes.

## Figures

Counts for the package's test run on the same farm machine:

| | processes | git calls | top-level tests |
|---|---|---|---|
| before (baseline) | 291 | 291 | 8 |
| after (branch tip) | 206 | 206 | 7 |

## Design decisions

- The rows of both tables now run in sequence rather than in parallel.
  Concurrent `Verify` calls on one worktree would race on its index refresh and on the dirty check.
  The rows are short, so the package's wall time barely moves: the after run took 5.1 s.
- `TestVerify_PerCommandRecord` and `TestVerify_Scenario` already built one repository each and are unchanged.
  The record, marker and porcelain parser tests spawn no git and are unchanged.

## Merge danger

**Door:** two-way
**Blast radius:** tests
