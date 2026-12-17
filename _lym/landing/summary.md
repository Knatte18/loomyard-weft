# State the test-economy rule once, in a shipped stencil fragment

The rule on which tests a change adds, keeps or merges was written in several places, each in its own wording:
`pattern/PATTERN-test-speed.md`, `loom-block-plan-cards.md`, `loom-rubric-plan-review.md`, `loom-rubric-code-review.md` and `loom-rubric-discussion-review.md`.
The darn writer only saw it through the one-line PATTERN index, and the bug-entry passage asked for a new failing test with no word on extending an existing one.
The rule holds for every repository, so it now ships as one stencil, and every reader includes it or points at it.

## What changed

- **New fragment `contracts/stencils/loom/loom-fragment-test-economy.md`**, registered in `contracts/stencils/stencils.go` and marker-free.
  It holds the whole rule: broad tests over the public surface, one test per behaviour, a new test function only for uncovered behaviour, otherwise a row or an assertion in the existing test, a test of its own only for a case that broke before or guards something critical, no tests of static prose, independent expected values, review-fix tests only for coverage gaps.
  It also lists what a review raises: redundant and narrow tests, each naming the covering or broad test, and that a missing single-case test is never BLOCKING.
- **Writers include it by name** with `{{template "loom-fragment-test-economy"}}`:
  the darn writer (`darn-template-write.md`), the burler fixer (`burler-step-fix.md`), and the three plan writers that include the plan-cards block (`loom-template-plan.md`, `loom-template-part-writer.md`, `loom-template-parts-chair.md`).
- **The plan-cards block points at the `## Test economy` heading** instead of restating the rule.
  Includes resolve one level deep, so a block cannot include the fragment itself; its including stencils do.
- **The bug-entry passage** (`darn-fragment-bug-entry.md`) puts the failing case into an existing test of the broken behaviour, as a row or an assertion, where one exists, and otherwise defers to `## Test economy`.
- **Rubrics point at the fragment's deployed path** through `{{.stencils_dir}}`, keeping only their own grounding and severity on top:
  the plan review keeps the per-symbol and wording-criterion bullets; the code review keeps the per-helper, review-fix, tautology and MEDIUM-at-most uncovered-behaviour bullets; the discussion review keeps its two bullets as pointers.
  Rubrics are filled through `ReadRubric` with no include map, and the plan and discussion rubrics are also read raw by the twill writer, so a path reference reaches every reader where an include would not.
- **`pattern/PATTERN-test-speed.md`'s Test economy section** names the fragment and keeps only this repository's own parts: the lowest-tier rule, what a stencil test may pin, and the `cmd/testtiming -redundancy` report.
  The `PATTERN.md` index line points at the shipped rule instead of summarising it.
- **Tests**: `TestStencils_TopLevelMarkers` gains a row pinning the fragment as marker-free, and the burler fix-step test's include map supplies the new fragment.

## Design decisions

- A stencil fragment, not a spec printed by its own verb: the rule is part of every writer's brief, so it is inlined where tests are written, the way the Loosened-Check and tooling-names rules already are.
  Reviewers, who judge rather than write, read it through its path.
- Includes cannot nest, so the plan-cards block refers to the heading and each stencil that includes the block also includes the fragment.
- The review lens texts in `internal/lenses/template.yaml` still restate parts of the rule.
  That file is hub config and changes through the config layers, so it is left for a follow-up.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
