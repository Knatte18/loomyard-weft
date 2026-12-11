```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the change set committed in `877bcc1de` plus the `summary.md` edits.

Findings whose set I left unchecked: none.

1. **MEDIUM** — "where a row ends" claims in `_lym/landing/summary.md` (opening line and the "webster Master's verify gate and the landing gate" bullet), `docs/overview.md:458`, `recipe.go:136` and `fmtverb.go:2`.
   - **Summary:** the claim is wider than the code, and F1's set (rows that end with code and no format step) has members left.
   - **Evidence:** the Parent-Align merge fixer (`internal/landingshed/doc.go:33`), the Finalize merge fixer (`doc.go:80`, `:173`) and the PR-Review session ("fixes the pull request's findings in place", recipe headers) all change code. None goes through `WithFormatStep` or `WithFormatStepOnDone`; the only call sites are `entries_gate.go:310` and `formatWhenDone`, used by the Implementer and SamplerSession entries.
   - **Consequence:** Parent-Align runs right after Weave's format step, so its fixer's code stays unformatted when the review approves at once.
   - **Summary bullet:** the edit left "the landing gate do not run the step" with no reason, since the one remaining sentence covers only webster.

2. **LOW** — `docs/languages.md`, new sentence "A Go file under a `testdata` directory is left as it is."
   - **Summary:** it sits directly before "`lym loom fmt` runs an in-process kind over named files", but `fmt` does rewrite a named testdata file.
   - **Evidence:** `planFormat` uses `sourceformat.InProcess`, which returns only `source` and never consults `skip`.

3. **LOW** — `contracts/specs/implementer-spec.md`, "Out" section (not touched by the fix, but reached by it).
   - **Summary:** the contract lists what a Done implementer row delivers and does not mention the format commit the row now adds before `on_done`.
   - **Evidence:** the section names "Commits on the task branch that build the plan" and "Go commits the directory once the row reports Done". `entries_implementer.go` now wraps the producer in `formatWhenDone`.

Throwaway repositories created: none.

Tool calls:
- Grep for format-step, ruff-path and "no formatter" mentions across `internal`, `docs`, `contracts` and `cmd`: my context held only the files the fixer opened.
- Grep of the darn recipe rows, the harden and PR-Review entries and the implementer spec: those rows and the spec were not in context.
- Read of the implementer spec's "Out" section and the landing fixer lines in `internal/landingshed/doc.go`: neither was in context.
