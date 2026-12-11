```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens: what the diff's changes force outside the lines it touches. It found four affected sites the diff leaves wrong, all LOW apart from one MEDIUM decision finding.

**Per change: the set I found, and whether the diff covers it**

- **Registry moved from `loomcli.formatters` to `sourceformat.formatters`, three formatter kinds added.**
  - Covered: `PATTERN-language-table.md` registry line, `docs/languages.md` row and table, the registry coverage test moved to `internal/sourceformat/registry_test.go`, the `langtable_test` plan facts, `languages.yaml`, and the literal-scan exemption for `nodepackage.go`.
  - `PATTERN.md`'s one-line entry needs no change.
  - The directive declares no PATTERN change, so no declared-entry check applies.
- **`lym loom fmt` wording ("no in-process formatter").**
  - Covered: `fmtverb.go` refusal and help text, the `fmtverb_test` row and way-forward suffix, and `loomcli/doc.go`.
  - `PATTERN-cwd-resolution.md:9` still holds.
  - Not covered: `docs/overview.md:1620` (finding 2).
- **Edit-directive line removed.** Covered: the claude and codex stencils and `editdirective/doc.go`. No test or other engine stencil asserts the line (grep found none).
- **`gofmt_test.go` deleted.**
  - Covered: `testkit/doc.go`. No other source or doc reference remains; what grep finds is in research reports and unrelated tests.
  - The commit trailer gets finding 1.
- **New `shedrecipe.Env.FormatStep` seam.**
  - Covered: wiring sets it, and the `entries_gate.go` doc is updated.
  - Not covered: `envkit` `FullEnv` and `nilLegal` (finding 4), and the `loomshed` package doc (finding 3).
- **Green carry in `openGreen`.** Covered: `gatecli/doc.go` and `green_test`.
- **New `formatted.json` record.**
  - Covered: written through `internal/state`, which meets PATTERN-tolerant-records, and placed under `.lym/gate` via `gateslot.WaitDir`.
  - The `docs/overview.md` package tree has the new entry.
- **Formatter process spawn.** Logged via `logger.Info` and waited on synchronously, which meets PATTERN-child-processes. Like the verify command, it is a short-lived child and needs no `runproc` record.

**Findings**

1. **MEDIUM · decision** · commit `62283f4813bcd537ed347d881819f6a37047e646`
   - Summary: the `Loosened-Check:` trailer for the removed `TestGofmt_ModuleFilesAreFormatted` gives a reasoned cause, not a measured one. The trailer argues the step now formats every changed Go file, but no figure backs that.
   - The removal is what the answer key asks for ("the gate never checks formatting"), so per the rubric this is filed as `decision`. Fix: leave the removal in place and defer the finding to the run's parent.
   - Evidence: the `git log` message of that commit; `_lym/discussion/decision-record.md:14`.
2. **LOW · consistency** · `docs/overview.md:1620`
   - Summary: the `fmt` verb passage still lists "of a row with no formatter" as a refusal cause. The Python, C# and TypeScript rows now have formatters, yet the verb refuses them as having "no in-process formatter".
   - The diff updated the same text in `internal/loomcli/doc.go:192` and `docs/languages.md` but not here.
   - Evidence: `docs/overview.md:1617-1620`.
3. **LOW · consistency** · `internal/loomshed/doc.go:56-63`
   - Summary: the package doc's verify-gate paragraph says both forms lint and then run the told command. It does not mention the new exported `WithFormatStep`, which runs the format step first and commits before the gate.
   - Evidence: `internal/loomshed/doc.go:56-63`; `internal/loomshed/formatgate.go:18`.
4. **LOW · consistency** · `internal/testkit/envkit/envkit.go:67` (`nilLegal`) and `FullEnv` at line 458
   - Summary: the new `Env.FormatStep` func seam is not set in `FullEnv` and is not in `nilLegal`. `walkNil` reports a nil func field (`envkit.go:966-969`), so `TestFullEnv_FillsEverySeam` (`envkit_test.go:67-71`) will fail.
   - `FormatStep`'s nil is a documented default (`shedrecipe/recipe.go:138`), like `VerifyMergeBase`, which `nilLegal` lists.
   - The verify gate will also catch this. The handler may reject it under the rubric's do-not-flag rule for failing tests, but the summary says no test was run.

**Tool calls**

1. grep for stale `gofmt`, `loom fmt` and "ships … formatter" references, plus sole-parsers, child-processes rules, the `wiring.go` length and `PATTERN.md`/overview mentions: the context held only part of this.
2. `docs/overview.md:1608-1625`, formatter-kind docs and the `runproc` rule text: the overview passage and the rule body were not in context.
3. The `languages.yaml` tool paths, envkit's `NilSeams` callers, the loomshed and shedrecipe doc passages, and the overview's verify-gate mentions: the affected-set members were not in context.
4. `envkit` `walkNil`, `TestFullEnv_FillsEverySeam` and `loomshed/doc.go:40-70`: needed to confirm that a nil func field is flagged, and to read the package doc text.

I created no throwaway repositories.
