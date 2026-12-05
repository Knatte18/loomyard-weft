```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Critical behaviours and the tests that pin them**

- **The `lym-glossary` shipped entry carries the core glossary to the orch prompt.** Pinned by `TestRender` at `internal/heddleengine/render_test.go:785-788` (Passages(claude, orch)) and `:806` and `:826-828` (Show(orch-prompt)). Both now expect `glossaryCoreText`, so either fails if the entry embeds the full glossary again. `internal/heddleengine/store_test.go:195` also pins the entry's slug, target and `## ` heading. Covered.
- **The Discussion prompt keeps the full glossary.** Pinned by `internal/loomengine/discussiontable_test.go:213`, which wants `strings.TrimSpace(heddleengine.Glossary())` in the chair prompt. `Glossary()` still returns `glossaryText` (`internal/heddleengine/shipped.go:73-74`). Covered.
- **`lym heddle glossary` runs with no hub and prints the full glossary.** Pinned by the new assertion inside the existing hub-resolution subtest of `TestHeddleCLI` (`internal/heddlecli/cli_integration_test.go:578-580`). It fails if the pre-run's skip by name breaks, so the verb tries to resolve a hub, or if the verb prints the core. Adding the assertion to the broad test, not a new test, fits the repository's test economy. This is not a critical behaviour (no wrong code lands, no data is lost), but it is covered.
- **Every core term exists in the full glossary.** Pinned by the new `TestCoreGlossaryTermsAreInTheFullGlossary` (`internal/heddleengine/shipped_test.go:163-178`). See finding 1: this asserts on static prose and guards no critical behaviour.

No critical behaviour the diff adds is left without a test.

**Findings**

1. **MEDIUM · design** · `internal/heddleengine/shipped_test.go:149-178`
   - **Summary:** `TestCoreGlossaryTermsAreInTheFullGlossary` and its `glossaryTerms` helper are a new test asserting on the static prose of two embedded markdown files. The rubric's test-economy rule says a new assertion on the static prose of a doc or other text is a finding.
   - **Why it is not critical:** if a core term were missing from the full glossary, no wrong code would land, no data would be lost and no record or run state would be corrupted. The only effect is a wording gap that a reader would notice in the text.
   - **Fix:** drop the test and the helper, along with the matching file-header wording "and holds the core glossary to the full one" at `shipped_test.go:1`.
   - **Evidence:** `internal/heddleengine/shipped_test.go:163-178`; `glossary-core.md` and `glossary.md` are static text embedded at `internal/heddleengine/shipped.go:37-44`.

**Rejected**

- **The `cli_integration_test.go:578` assertion as tautological** (it compares against `heddleengine.Glossary()`, the verb's own data source): not tautological. The expected value is the embedded source text, not a formula the verb computes. The assertion tells the full glossary apart from the core, which is the point of the check.
- **The `render_test.go:785` and `:806` use of `glossaryCoreText` as tautological:** same reasoning. The test distinguishes the core from the full text, and it was already written this way against `Glossary()` before the diff.

Tool calls: none, and I created no throwaway repository.
