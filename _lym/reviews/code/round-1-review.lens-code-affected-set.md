```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens, covering the callers, readers, docs and rules that the changed outputs reach.

**Per change, the set I found:**

- **`CostReport` gains `ByRole`, `ByModel` and `ByRoleModel`** (`internal/reportengine/cost.go`). The only readers in Go are `internal/reportcli/cost.go` and `RenderCostMarkdown`, and both are updated. `internal/raddleparser/proposal.go:150-160` reads only `cells` and has no stake in the new keys. Covered.
- **The JSON envelope gains `by_role`, `by_model` and `by_role_model`** (`internal/reportcli/cost.go`). The doc that describes it, `internal/reportcli/doc.go:73`, is updated. `docs/research/speed/task-runtime-before-after-2026-11-06/extract.sh:26` consumes `cost.json`, but it is a dated measurement script and adding keys breaks nothing. No test asserts the envelope keys (`internal/reportcli/cli_test.go:42-43` covers only refusals). Covered.
- **The markdown output adds three tables and the `HeadingCostBy*` constants** (`costmarkdown.go`). No other reader of the headings exists in Go, and the file header is updated. Covered.
- **The behaviour of the `report cost` verb gains the split.**
  - The `Long` help is updated.
  - The `Short` help is not; see the finding below.
  - The package docs `internal/reportengine/doc.go` and `internal/reportcli/doc.go` are updated.
  - `docs/overview.md:337,1072` names only the verb and its flags, with no output detail, so it is still correct.
  - `internal/reportconfig/doc.go:5` and `template.yaml:1` describe `report.cost_min_runs` as applying to cells, and the split ignores the minimum, so both are still correct.
- **New file `internal/reportengine/costsplit.go`.**
  - `PATTERN-file-length`: every touched file is under 1000 lines (`cost.go` is 390, `costsplit.go` 152, `costmarkdown.go` 103, `doc.go` 285).
  - `PATTERN-code-conventions`: `doc.go` documents only its own package.
  - `PATTERN-config-key-names`: the new help text names no config key.
  - Covered.
- **Tests.** The new test calls `tiergate.Require(t, 0)` as `PATTERN-test-speed` asks.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.
- **Commit messages and departures.** The single commit, `9dc204f5`, carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: no check is loosened and this is not a bug fix.
- **Stencil wording.** No stencil is changed, so this does not apply.

**Findings:**

1. **LOW, consistency.** `internal/reportcli/cost.go:23`: the `Short` help of `report cost` still describes only the per-recipe, profile and stored-record cells. The diff makes the verb also split spend by role and model, so the one-line summary shown in the `lym report` command listing now leaves out half of what the verb reports.
   - Evidence: `internal/reportcli/cost.go:23` (`Short: "report what landed runs cost in dollars and hours, per recipe, profile and stored record, with a fixed cost and a cost per 100 changed lines"`) against the new `Long` paragraph at `internal/reportcli/cost.go:32-35`.
   - Fix: add the role and model split to `Short`.

No throwaway repositories were created.

Tool calls:
1. A grep across the repo for readers of `CostReport`, `ComputeCost`, `RenderCostMarkdown`, the heading constants and docs naming `report cost`, because the manifest held no search for readers outside the diff.
2. A grep of `internal`, `cmd` and `stencils` for `report cost` and `"cells"` readers, plus the `reportcli` file list and the line counts of the touched files, to check other consumers and `PATTERN-file-length`.
3. The matching lines in each candidate reader, plus `reportcli/cost.go:15-35` and the cost cases in `cli_test.go`, because the `Short` help and the CLI test cases were not in context.
