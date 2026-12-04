```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens on the F1/F2/F3 change set.

No findings.

- F1: the only other `stencilstore.Read` in the changed area is `internal/dobbyengine/tidy.go:120`, in `tidyUpkeepStep`. It reads the upkeep step stencils, which are not the prompt the change touched, so it matches the summary's claim that `TidyPrompt` (line 91) and `RenderReflectionPrompt` moved to `ReadForEngine`.
- F2: no other file repeats the "Every brief of a session told to file …" wording. The `stencils.go` doc comment and the fragment header now agree. The sibling fragments' "Every brief of a session that commits code" lines are a different claim and out of scope.
- F3: the `summary.md` replacement is consistent with the "Prompts left out" bullets around it.
  - Line 5 says the rule goes "in every prompt and policy that tells an agent to file notes or issues". That is the same overclaim F2 corrected in the doc comment. It is a twin the fixer left untouched, but the review did not raise it, so I rate it below LOW.

Calls made:
1. `grep` over `internal`, `contracts` and `pattern` for "told to file" and `stencilstore.Read`, to find twins of the changed wording. My context did not hold the rest of the repository.
2. `grep` of `tidy.go` for `ReadForEngine` and `stencilstore.Read`, to check the remaining `Read` call at `tidy.go:120`. My context did not hold that file.

I created no throwaway repositories.
