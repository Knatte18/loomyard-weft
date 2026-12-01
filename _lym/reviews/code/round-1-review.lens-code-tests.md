```yaml
lens: code-tests
outcome: reported
```

I checked the tests for every behaviour this diff adds or changes.

Per behaviour, the test that pins it:

- **Red-check restore order** (`contracts/stencils/burler/burler-step-fix.md`, steps 3–4 and the restore-point rule): none. This is stencil prose, so it is exempt.
- **Hardener sabotage order** (`contracts/recipes/hardener-recipe.yaml`): none. Prose, exempt.
- **Read-only git on `_lym`** (`burler-step-fix.md`, "Never push, never change `_lym`"): none. Prose, exempt. No code path changed and no shellguard row was added.
- **Merge-base figure rules** (`burler-review-format.md`, `burler-step-fix.md`): none. Prose, exempt.
- **Reading a state's writer** (`burler-review-format.md`): none. Prose, exempt.
- **Throwaway repository under `.scratch` and its removal by `rm -r`** (`burler-fix-self-check.md`, `burler-cluster-fan.md`, both engines' `edit-directive.md`): none. Prose, exempt.
  - The fork audit's behaviour is unchanged. `forkViolation` counts write and edit tool calls and git-mutating commands, so a Bash `rm` is not checked.
  - The diff has no audit code change that would need a row.
- **Keeping a parent-made checkout until code review ends** (`orch-role.md`, `webster-body-implementer.md`): none. Prose, exempt.
- **`internal/burlerengine/doc.go` comment wording** (scratchpad changed to `.scratch`): none. It is a doc comment and changes no behaviour.

No test pins the old wording either: grepping the `_test.go` files for the replaced phrases found only unrelated matches. The diff adds no test and no prose assertion, which fits the record's "No test seam" entry.

Findings: none.

Tool calls:
1. Grepped the `_test.go` files across the repo for the replaced or added phrases, to see whether any test asserts this stencil text. My context had no list of tests.
2. Grepped `internal` for the matching lines to rule out false positives. The first grep listed files only.
