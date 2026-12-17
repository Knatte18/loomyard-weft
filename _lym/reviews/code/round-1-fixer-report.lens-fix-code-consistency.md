```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set. I found two gaps.

**Sets left unchecked:** none. I reran the F1 and F4 searches. F1's search also covered the F3 readers, and F2 was checked from context.

1. **MEDIUM**: the F4 claim "Every brief that writes or plans tests includes it" in `loom-fragment-test-economy.md`, `stencils.go` (`LoomFragmentTestEconomy`) and `PATTERN-test-speed.md` still does not hold.
   - The arbiter in fix mode writes tests: `loom/loom-fragment-arbiter-fix.md:9` reads "Fix only what the stop needs ... in the task's code, tests and docs."
   - Neither that fragment nor `loom-template-arbiter.md` includes `loom-fragment-test-economy`.
   - Either give the arbiter brief the rule, after checking how `internal/shedarbiter/prompt.go` resolves includes, or narrow the claim at all three sites.

2. **LOW**: F1's lens-text set has one restatement left, in the `row-validity` lens of `internal/lenses/template.yaml`.
   - It still says "report a new top-level test that should be a row of an existing test and a row that repeats a behavior an existing test already reaches."
   - That repeats the fragment's new-test-function and redundant-test bullets in its own words. The sibling lenses `test-gaps`, `coverage` and `code-tests` were reduced to pointers.
   - The lens does go on to apply the rubric's "Test economy", so the sentence can be replaced by that pointer. `config_test.go` pins only the "zero-value or nil seam" sentence for this lens.

Throwaway repositories: none created.

Tool calls:
- `grep` for restatement phrases across the repo: my context held only the fixer's search of `contracts/` and `internal/`, made before the edits.
- `grep` for briefs that mention writing or fixing tests but lack the include, and for references to the rule: my context lacked the full list of includers after the edits.
- `grep` of the fix-review, arbiter, retro and raddle briefs, harden marker claims and "Reaching tests" references: none of these texts or references were in my context.
