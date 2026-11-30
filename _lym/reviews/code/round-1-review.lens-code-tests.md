```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, I looked for a test row that would fail if it broke.

**Per behaviour, the test that pins it:**
- In `burler-review-format.md`, a `fix` that moves, widens or drops an assertion names the test's still-red property as unverified. This is static stencil prose, so it is exempt. No test pins it.
- In `burler-review-format.md`, a `fix` never asks for a message or a record. A finding that needs a parent record is class `decision`, and a separate finding carries the target change. This is static stencil prose, so it is exempt. No test pins it.
  - The routing it relies on, decision-class findings kept out of the fixer's work, is existing code. The diff does not change it.
- In `burler-step-fix.md`, a `fix` key that asks for a message is deferred for that part, and the fixer makes the rest. This is static stencil prose, so it is exempt. No test pins it.
- In `burler-step-fix.md`, the new red-check rule section is static stencil prose, so it is exempt. No test pins it.
- The leading comment of `burler-step-fix.md` is changed. A comment does not change rendering. Existing tests read the stencil (`internal/burlerengine/template_test.go`, `prompt_test.go`, `engine_test.go`), but none asserts the changed wording; the grep for the new phrases found nothing. That is consistent with the rule against prose assertions.

The diff adds no test. The decision record's `No test seam` entry covers that, and no behaviour outside stencil prose changes.

**Findings:** none.

**Tool calls:**
1. Grep for tests that read `burler-step-fix` or `burler-review-format`, or assert the new phrases. My context did not show which tests read these stencils.
