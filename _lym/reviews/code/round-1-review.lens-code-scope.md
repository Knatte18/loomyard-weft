```yaml
lens: code-scope
outcome: reported
```

**Decisions** (decision record alone; no `Added after Discussion` entries; goal points from the board entry's `## Idea`):
- G1 — Keep each fixer episode's start, end, outcome and reason in the gate run record or the archived run records.
- G2 — So `lym gate report` and `lym report` can show fixer time, hand-backs and timeouts per run and over a period.

**Changes → decision**
- C1 Records move into the kept directory (`lymdirs.KeptGateFixerDirName`, `shedrun.KeptGateFixerDirRel`, `loomcli/wiring.go` `fixerRecordsDir`, `loomcli/gatefixer.go` `rowVisitDir`, `gatefixer/rowstore.go` lock via `lock.TrackedFileLockPath`) → G1 (archived run records option).
- C2 `Record.EndedAt`/`Record.Verdict`, `Result.EndedAt` in `await.go`, `markTerminal`/`verdictOf` in `rowgate.go`/`rowstore.go` → G1 (end and outcome; start = existing `SpawnedAt`, reason = existing `DeadReason`, now archived via C1).
- C3 `lym report fixers` verb (`reportengine/fixers.go`, `fixersmarkdown.go`, `reportcli/fixers.go`, `cli.go`) → G2 (`lym report` half: per run/row, `--since` window, timeouts, hand-backs, summed time).
- C4 `VisitDirName`/`VisitRow`/`ParseRecords` in `gatefixer/rowstore.go` → forced by C3 (reading records back from git trees).
- C5 `keptRecordPaths` in `loomcli/landingindexrow.go` gains the gatefix subdir → forced by C1.
- C6 `seam_enforcement_test.go` allow-list gains `gatefixer` → forced by C3.
- C7 `PATTERN.md`, `pattern/PATTERN-run-records.md`, `README.md`, `docs/overview.md`, `gatefixer/doc.go`, `reportcli/doc.go`, `reportengine/doc.go` → forced by C1/C3 (docs they make stale).
- C8 Tests (`await_test`, `rowgate_test`, `rowstore_test`, `loomcli gatefixer_test`, `reportengine fixers_test`, `reportcli cli_test` rows) → forced by C1–C4.
- C9 Commit e56e53d4 comment re-breaking at sentence boundaries → forced (comment-lint conformance of the comments C1–C7 touch).

**Decision → changes**
- G1 → C1, C2.
- G2 → C3 (the `lym report` half). The `lym gate report` half → none.

Unrequested scope: none found.

**Findings**

1. MEDIUM · scope · `internal/reportcli/fixers.go:1` — The board entry asks that both `lym gate report` and `lym report` show fixer time, hand-backs and timeouts; the diff extends only `lym report` and leaves `lym gate report` unchanged.
   Evidence: `_lym/discussion/decision-record.md:16` ("so `lym gate report` and `lym report` can show fixer time, hand-backs and timeouts per run and over a period"); no diff piece (001–009) touches the gate report; `_lym/landing/summary.md:33-35` states "`lym gate report` is therefore not extended". The narrowing is the writer's own design call; the record carries no `Added after Discussion` entry for it and the change description does not name it as a parent correction.
   Fix: either surface the fixer figures in `lym gate report` (e.g. reading the kept records of this machine's runs), or have the parent rule on the narrowing — that ruling lies outside the fixer's write surface.

Tool calls: none. Throwaway repositories created: none.
