# Cut the processes and git calls verifytree's tests start

`internal/verifytree` is among the costliest Go test packages by processes and git calls
(`docs/benchmarks/test-package-cost-ranking.md`).
Its pause-hold rows and its runner crash and timeout line rows each built a scratch git repository per row.
Each of those two tables now builds one repository and reuses it across its rows.
Only test files change.

| Tier 2, `internal/verifytree` | Before | After |
| --- | --- | --- |
| Processes | 291 | 206 |
| Git calls | 291 | 206 |
| Top-level tests | 8 | 7 |

- The rows now run in order instead of in parallel, and a failed row ends its test, so later rows go unreported.
- Each pause-hold row keeps its own verify directory and pause record,
  and a row that dirties the shared worktree removes its stray file when it ends.
- The crash and timeout line rows share the verify directory too:
  their failing commands write no record and leave the tree clean.
- `TestVerify_DropsStrandName` is now the first row of the pause-hold table,
  and `TestVerify_PauseHold` is renamed to `TestVerify_CommandEnvAndPauseHold` to match.
  The test sets environment variables, so it is not parallel.

## Merge danger

**Door:** two-way
**Blast radius:** verifytree
