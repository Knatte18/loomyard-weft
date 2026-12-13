```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the amended board entry's goal points (code-scope lens).

**Per decision (amended board entry, `_lym/discussion/decision-record.md`)**

- **G1: split the window's spend by role, by model, and by role and model together.** Built by C1 (`costSplit` with the three maps, `sessionParts`, `addRun`) and C2 (the three `CostReport` fields).
- **G2: per group, the runs it appears in, total cost, share of the window's cost and mean cost per run.** Built by C1: `CostShare.Runs`, `CostUSD`, `Share` and `MeanUSD`, filled in `shares`.
- **G3: the split reads the same runs and window as the cells, `--since` included.** Built by C2: `split.addRun(usage.Sessions)` sits in the same tag loop right after `groups[key] = append(...)`. It therefore passes every skip the cells pass: before `since`, unnamed tag, finding, not landed (`internal/reportengine/cost.go:139-176`).
- **G4: the split appears in the JSON and the markdown output.** Built by C4, the envelope keys `by_role`, `by_model` and `by_role_model` (`internal/reportcli/cost.go` diff lines 87-95), and by C7, three markdown tables (`internal/reportengine/costmarkdown.go` diff lines 180-185).
- **G5: a fork counts under its own role.** Dropped by the record's entry `Added after Discussion (parent, 2026-12-13): Split by session role only`. Correctly, no change builds it: the diff touches no file under `internal/shedadapters` or `internal/shedrun`.
- **Out of scope: no change to how the cells are computed.** Held. The diff changes nothing in `priceRun`, `costCell` or the cell sort. `HeadingCostCells` moves into a const block with the same value.
- **A1 (Added after Discussion): split by the session record's role and model as `RecordSessionUsage` writes them; forks under the parent's role; the usage writer is unchanged.** Built by C1:
  - `addRun` keys groups on `session.Role`.
  - `sessionParts` uses the record's `Model`, or its `Models` list when that is set. Both are fields the writer already writes.

  The usage writer is unchanged.

**Per change**

- **C1** `internal/reportengine/costsplit.go` (new): the split computation → G1, G2, A1.
- **C2** `internal/reportengine/cost.go`: the `CostReport` fields and the `split` in the tag loop → G1, G3, and G4 (the JSON shape).
- **C3** `internal/reportengine/cost.go`: the `ComputeCost` doc comment lines → forced by C1/C2 (doc).
- **C4** `internal/reportcli/cost.go`: the JSON envelope keys → G4.
- **C5** `internal/reportcli/cost.go`: the help paragraph → forced by C1/C2 (doc).
- **C6** `internal/reportcli/doc.go`: the `cost` envelope key list → forced by C4 (doc).
- **C7** `internal/reportengine/costmarkdown.go`: the heading constants, the three tables, `shareRows`, `nameOrNoData` and the file header → G4.
- **C8** `internal/reportengine/doc.go`: the split paragraph → forced by C1 (doc).
- **C9** `internal/reportengine/cost_test.go`: `roleSessionText` and `TestComputeCostSplitsSpendByRoleAndModel` → forced by C1/C2 (test).
- **C10** `internal/reportengine/costsplit.go` and `costmarkdown.go`: the per-group `UnpricedSessions` count (`unpriced_sessions` in JSON, the "Unpriced sessions" column in markdown) → no goal point names it. G2 lists four figures per group. This field is a fifth; see finding 1.

**Findings**

1. **LOW · scope** · `internal/reportengine/costsplit.go:243-251` (`CostShare.UnpricedSessions`) and `internal/reportengine/costmarkdown.go` (the "Unpriced sessions" column, diff lines 181-185).
   - The split adds a per-group unpriced-session count to the JSON and the markdown. The board entry's Aim asks for only "the runs it appears in, its total cost, its share of the window's cost and its mean cost per run" (`_lym/discussion/decision-record.md`, `## Goal`).
   - It can be read as forced: it qualifies a total that leaves out unknown costs.
   - No commit trailer or `## Rulings` entry records it. The commit message (`9dc204f5`) and `_lym/landing/summary.md` present it as part of the change.
   - Fix: keep it, and have the parent rule it in scope; or drop the field and the column.

No decision is left unbuilt. No other change lacks a trace.

Tool calls: none. Context already held the diff pieces, the decision record, the commit log and the summary. No throwaway repository was created.
