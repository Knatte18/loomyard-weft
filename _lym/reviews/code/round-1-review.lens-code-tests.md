```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each behaviour the diff adds or changes, find the test that would fail if it broke.

Per behaviour, the test that pins it:

- **Rubric change-description bullet.** The diff adds two sentences, and one of them puts a second use of the `{{.specs_dir}}` marker in the bullet (`contracts/stencils/loom/loom-rubric-code-review.md:107-108`). The added text is static prose, which the lens exempts. The diff adds no new render behaviour: the base rubric already filled `{{.specs_dir}}` as a required marker (base lines 20 and 76, filled by `internal/shedadapters/rubric.go` `ReadRubric`). The marker's fill is pinned by `internal/shedadapters/rubric_test.go:133-170` and by `contracts/stencils/rubric_test.go`, which names this rubric. That test was in the tier0 run of `./contracts/stencils`, which passed 126 of 126.
- **Rubric merge-danger bullet.** One sentence is added (`loom-rubric-code-review.md:117-118`). It is static prose, which is exempt, and it adds no marker or behaviour.
- **Fix step: new `## Change description rule` section and header-comment edit.** These are `contracts/stencils/burler/burler-step-fix.md:2-3` and `:55-58`. Both are static prose, which is exempt. The section adds no marker, so the `composeFixPrompt` fill contract does not change. The fix step's rendering is pinned by `internal/burlerengine/prompt_test.go`, `internal/burlerengine/template_test.go` and `internal/burlerengine/engine_test.go`, which name `burler-step-fix`, and by `internal/shuttleparity/producers_test.go`.
- **Validator behaviour that the prose names.** The prose names the one-word blast radius and the `one-way`/`two-way` door. The diff does not change the validator; `internal/summaryparser/description_test.go` covers it already.

Findings: none. The diff adds no Go behaviour, and its only changes are stencil prose, which this lens exempts. No new test asserts static prose, so no test-economy finding arises. The parent's added `No test seam` entry in `_lym/discussion/decision-record.md` records that no test was added.

Tool calls:
1. A grep of `_test.go` files for `loom-rubric-code-review` and `burler-step-fix`. My context had no list of the tests that render the two changed stencils.
