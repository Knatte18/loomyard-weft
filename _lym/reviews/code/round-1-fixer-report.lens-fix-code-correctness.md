```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's code changes for correctness, which are the `cli.go` pre-run condition and the `shipped_test.go` deletion.

no findings

- `resolvePersistentPreRun` in `internal/heddlecli/cli.go`:
  - `lym heddle glossary` has leaf `glossary`, a parent named `heddle` and `HasParent()` true, so it returns nil with no hub and `c.out` unset. This is the intended path.
  - `lym heddle list` and the other verbs fail the glossary branch and still resolve the hub.
  - The bare group still matches `cmd.Name() == groupName`.
  - A hypothetical nested `heddle x glossary` has parent `x`, so it falls through to `wire`, which is the review's goal.
  - The condition relies on `groupName` being the heddle group's `Name()`. The existing `cmd.Name() == groupName` check already depends on that, and `go vet` and the gate passed.
- `shipped_test.go`:
  - The deletion leaves no dangling reference to `glossaryTerms`: `go vet` was clean and tier0 passed with 142 passed and 0 failed.
  - Every remaining import (`fmt`, `strings`, `testing`, `tiergate`) is still used by `recoverPanic` and `TestDecodeShipped`.
  - The fix adds no test, so no red-check applies.
- The glossary text edits touch no code. The render tests that compare against `glossaryCoreText` read the embedded file, so they follow the new text, and the gate confirms they pass.

I made no further tool calls and created no throwaway repositories.
