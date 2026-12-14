```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the Goal points of the decision record.

**Decisions.** The record is a decision record alone. Its `## Decisions` section is empty and it has no `Added after Discussion` entries. The answer key is the Goal's Idea, split into three points:
- **G1:** log one Info line when a placement ends.
- **G2:** the line names the desktop, output and tile the window stands in after the move, as KWin reports it.
- **G3:** the line also names the planned desktop, output and tile.

**Per change:**
- **C1** — `apply.js` reports `output` on each window line, and `AppliedWindow.Output` is added (`internal/kwinplace/apply.js:134`, `internal/kwinplace/snapshot.go:136,143`). Traces to G2: KWin's report did not carry the output before.
- **C2** — `logPlaced` is added and called from `placeLocked` after a successful apply, before the record (`internal/kwinplace/flow.go:113,117-134`). Traces to G1, G2 and G3.
- **C3** — a new line in the package doc describes the new log line (`internal/kwinplace/doc.go:76`). Forced by C2, since the package doc lists what a placement logs.
- **C4** — `flow_test.go` gives the moved rows a `wantLog`, adds the untiled row, and extends the `appliedReport` fake with output, zone and tiled (`internal/kwinplace/flow_test.go:35-50,70-72,283-299`). Forced by C1 and C2, as their tests.
- **C5** — `contract_test.go` also checks that each moved window reports the tiling output (`internal/kwinplace/contract_test.go:304-305`). Forced by C1, as the live contract for the new field.

**Per decision:**
- **G1:** built by C2. The placements that move nothing (mode off, or no parent orch window) already log why the window stays (`flow.go:57-59,72-74`), so none of them ends without a line saying where the window is.
- **G2:** built by C1 and C2.
- **G3:** built by C2, through `planned_desktop`, `planned_output` and `planned_tile` (`flow.go:133`).

**Findings:** none. Every change traces to a Goal point or is forced by one that does, and every Goal point has a change that builds it.

Tool calls: none, and no throwaway repository created.
