```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, which traces each change in the diff to the board entry's goal points and checks every goal point has a change that builds it.

**Decisions.** The record holds only `## Goal` and has no `Added after Discussion` entries.
- **G1**: "run the comment lint inside the code-burler-fix gate, or make the fixer prompt run `lym loom lint-comments` before the gate". These are two alternatives, and either one meets the point.
- **G2**: "consider telling the writer the line-break rule at the first refusal with every offending line listed". The entry only asks to consider this.

**Per change:**
- **C1** `internal/gateslot/template.yaml:57`, `code-burler-fix` gains `lints: [comments]`: traces to G1. The key's call runs the comments lint through `runKeyLints` (`internal/gatecli/run.go:105`, `:315`).
- **C2** `internal/gateslot/reinterpret.go`, `BurlerFixCommentsLintReinterpretationID`, `burlerFixGateKey` and `AddCommentsLintToBurlerFix`, with their registration at `internal/configreg/configreg.go:180`: forced by C1. A hub that sets its own `lints` list for the key holds that whole list, so the template value never reaches it, and G1 would not hold on such a hub. Traces to G1.
- **C3** `encodeGateDocument`, pulled out of `RetireHardenLiveCopies` and `MoveWriterKeysToOwnScope`: forced by C2. The new rewrite is a third caller of the same encode block, and the code-quality skill allows a helper once two real callers need it. No behaviour change.
- **C4** comment edits: the `doc.go:199-200` sentence, the `reinterpret.go:7` file-header line and the `reinterpret_test.go:1` header. All forced by C1 and C2.
- **C5** tests: `TestAddCommentsLintToBurlerFix` (forced by C2), the `templateDefaults` row in `config_test.go:87` (forced by C1) and the `want` list in `configreg_test.go:67` (forced by C2).

**Per decision:**
- **G1**: built by C1 and C2, with C3, C4 and C5 forced by them.
- **G2**: no change builds it, and none is needed. Once the call runs the comments lint, `runLints` already turns every finding into a report line, `internal/gatecli/failurereport.go:167-170`. It also attaches the line-break rule from `lintWayForward`, `failurereport.go:50`, plus the `lint-comments --base` recheck, `:186-191`, all in the same run. The entry only asks to consider this.

**Findings:** none. No change lacks a trace, and no goal point lacks a change.

Tool calls: none; the inherited context held everything this lens needed. No throwaway repository was created.
