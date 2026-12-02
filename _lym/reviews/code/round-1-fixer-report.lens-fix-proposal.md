```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals the fixer carried out as proposed (F1, F2, F3, F4, F5).

**Findings**

1. LOW. `_lym/landing/summary.md`, "## Tests", the line "`TestParkedRuns`: a resume takes a slot under `beam.hub_max_runs` and waits once the hub is full."
   - F3's merge renamed the subtest, so that line now describes a subtest that no longer exists. The merged subtest is "with more parked runs ready than free slots under either cap only as many as are free resume", and its `beam.hub_max_runs` row is what pins the hub-cap behaviour.
   - Evidence: the fixer's `parked_test.go` edit removed the subtest "a resume takes a slot under beam.hub_max_runs and waits once the hub is full". The description line quotes that title almost verbatim.
   - Suggested change: reword the line to say the merged subtest covers a resume under `beam.hub_max_runs` as a row beside the `beam.max_runs` row.
   - `validate-description` cannot catch this, because it checks form rather than test names.

**Checked, no finding**
- F1, F2, F5: the doc rewordings match `resumeParkedRuns` (`parked.go:152-164`). It reads `Deps.HubSlots` lazily and at most once, shares `d.hubRead` and `d.hubCapHeld`, and calls `hubCapHolds`. The F2 wording "at most once in its resume ... and once in its start step" holds.
- F3: each table row depends on one cap only. The `beam.max_runs` row has no `HubSlots` seam. The `beam.hub_max_runs` row's two runs sit under the harness's default `maxRuns`. The fixer's red-check broke both caps together and both rows failed. The rows are independent, so a break in either cap alone still fails its own row.
- F4: "hub" fits the diff, which also changes `lym tender resume` (`runintents.go`) and `lym loom goto` (`gotoresume.go`), and the validator accepted it.

**Tool calls:** none. My context already held everything this lens needed. Throwaway repositories: none.
