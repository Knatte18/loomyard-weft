```yaml
lens: code-tests
outcome: reported
```

**Critical behaviours → test that pins them**

1. Terminal record keeps when its fixer ended (`Result.EndedAt` set on every terminal wait, zero while running) → `TestAwait` (`internal/gatefixer/await_test.go:254-260`).
2. `markTerminal` writes end time and verdict, keeps a prior end time when a later mark carries none → `TestRowStore` (`internal/gatefixer/rowstore_test.go:377-395`).
3. Verdict `passed` on a passing re-run, `handed-back` on a failing re-run (done and dead) → `TestWrapRowGate` (`internal/gatefixer/rowgate_test.go:236`, `:271`).
4. Report tally per run and row (done, dead, timeouts, interrupted, running, passed, handed back, summed time), window filter, total, `Selection.Runs`, findings for undecodable files and bad visit names → `TestComputeFixers` (`internal/reportengine/fixers_test.go:274-335`).
5. Records written by a newer binary decode (unknown key accepted, PATTERN-tolerant-records) → `TestRowStore/ParseRecordsAcceptsAnUnknownKeyAndRefusesBrokenJSON` (`rowstore_test.go:425-431`).
6. Records live in the kept directory so they reach the archive and survive the worktree (the task's data-loss guard) → **none**. `wiring.go:1014` wires `shedrun.KeptGateFixerDirRel()`, but `TestRowVisitDir` takes `fixerRecordsDir` as a test input (`gatefixer_test.go:50`); nothing asserts the wired value, the `keptRecordPaths` addition (`landingindexrow.go:91`), or that the lock leaves the tracked tree.
7. Loosened checks: none — the `rowgate_test.go`/`rowstore_test.go` edits replace status-only checks with full-record checks (stricter).

**Findings**

- MEDIUM · design · `internal/loomcli/wiring.go:1014` — No test fails if the row gate fixer records go back to the scratch directory; that move is what keeps fixer episodes past the worktree, and reverting it silently loses every record. Evidence: `internal/loomcli/gatefixer_test.go:50,93` build the path from a test-supplied `fixerRecordsDir`; grep of `internal/loomcli/*_test.go` finds no test of `keptRecordPaths` or `KeptGateFixer`. Fix: assert the wired gate fixer inputs place the visit directory under `shedrun.KeptGateFixerDirRel()` (a row in an existing wiring test).
- LOW · consistency · `internal/gatefixer/rowstore_test.go:403-405` — The `VisitDirName("Darn-Write", 3, 1)` assertion duplicates `TestRowVisitDir`, which already pins the visit directory name through the public path (`internal/loomcli/gatefixer_test.go:93`, `Darn-Write-1-0`). Fix: drop the assertion.
- LOW · consistency · `internal/gatefixer/rowstore_test.go:401-423` — The `VisitRow` table's valid rows (`Darn-Write-3-1`, `Plan-Write-12-0`) and bad-name rejection duplicate `TestComputeFixers`, which reads rows back from `Darn-Write-3-0`, `Darn-Write-5-0`, `Plan-Write-2-0` and turns `loose` into a finding (`internal/reportengine/fixers_test.go:288-296,328-331`) at the same cheap tier 0. Fix: move the remaining corner names (`Darn-Write-x-0`, `Darn-Write--0`, `3-0`, `-3-0`) into `TestComputeFixers` as directories that must become findings, and drop the helper table.
- LOW · consistency · `internal/gatefixer/rowstore_test.go:432-434` — The "refuses broken JSON" half of the `ParseRecords` subtest duplicates `TestComputeFixers`, which already asserts the decode failure as a finding (`internal/reportengine/fixers_test.go:329`). Fix: keep the unknown-key half, drop the broken-JSON assertion.
- LOW · consistency · `internal/reportcli/cli_test.go:44-45` — The two `fixers` refusal rows exercise the same `parseCostOptions` (`internal/reportcli/fixers.go:50`) the `cost` rows at `cli_test.go:41-42` already cover; they add only the verb's wiring of an already-tested parser. Low confidence — a row per verb may be the table's intent.

No throwaway repositories created.

Tool calls:
1. grep over `rowgate_test.go`, `loomcli/*_test.go`, lock tests and reportcli tests — to find whether verdict, end time, kept path, lock path and the flag parser have tests; the manifest held only the diff hunks.
2. Read `internal/gatefixer/rowgate_test.go:425-534` — to see whether the interrupted-replacement tests assert the new fields; the manifest held only the changed hunks.
