```yaml
lens: fix-claims
outcome: reported
```

Task: check that every factual claim the fix added to D10, D17 and the support log holds against the code at HEAD.

**Findings**

1. **LOW**: `decision-record.md`, D17 Bound, "Where the hub's `gate.unused_imports.remove` is true, the step first removes unused imports from them, and then it formats them."
   - Summary: the sentence states the formatting without its condition. The step formats nothing while `gate.format` is false, so the two halves have separate switches.
   - Evidence: `internal/loomcli/formatstep.go:78` reads `if absent || cfg.Format {`. `internal/loomcli/doc.go` says "The step reads `gate.format` at each run and formats nothing while it is false."
   - The Bound overstates what can change after the pass and never understates it. The review's own `fix` key makes the same omission.

**Claims that hold**

- **Row:** the Sampler-Session row runs the format step. `internal/shedrecipe/entries_format_test.go:49` lists `SamplerSession` among the wrapped rows; I did not read the wrapping line itself.
- **Order and switch:** the removal runs before the formatting, behind `gate.unused_imports.remove` (`formatstep.go:75-82`).
- **Files covered:** both halves work on the files changed since the merge base (`internal/unusedimports/step.go`, `ChangedFilesSince(base)`; `internal/loomcli/doc.go`, "Format step").
- **"checked by one build and no test run":** `internal/unusedimports/doc.go` says "one build of the worktree and no test run", and `Run` calls `s.build` once, only when an import was removed. A failed build puts the files back, so no unchecked removal lands.
- **"Finalize's gate judges the result":** carried over from the old text; I did not check it again.
- **D10, rename block:** the new sentences are design rules, not claims about existing code. Their one stated reason, that a rename tool changes files through a shell command, agrees with `internal/planparser/join.go:45`, which tells the agent to run the hub's rename tool.
- **Support log, round 2:** the verdict and the two carried findings match the review.

**Tool calls**

1. Read `internal/unusedimports/step.go` and `remover.go`, and listed the callers of `formatStepOf`: my context held only the package doc.
2. Searched for format step uses and the `unused_imports` key: my context lacked the key's default and its declared meaning.
3. Read the format step section of `internal/loomcli/doc.go` and searched for `FormatStep`: my context lacked which rows run it.
4. Searched for format step callers and `rename_tools`: my context lacked the wrapper and how rename tools are run.
5. Read `internal/shedrecipe/entries_format.go` and searched for the SamplerSession entry: my context lacked the row's link to the step.

I created no throwaway repository.
