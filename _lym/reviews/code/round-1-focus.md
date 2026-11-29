---
round: 1
focus:
  - "internal/batcher/dag.go: can any grouping run a card in an earlier batch than a card it depends on, or order it before that card inside a batch? Check the batch order across non-adjacent groups, transitive paths that merging two groups would turn into a batch cycle, every edge source (DependencyEdge, rename and delete covers, C# re-signs), the never-together pairs, and determinism of the result."
  - "internal/batcher/dag.go, registry.go, boundary.go, template.yaml: do cards sharing files or packages go together as the entry asks, does the budget bound every multi-card batch with the same estimate the cost kind uses, and do profile validation and an existing hub config without the dag profile behave correctly?"
  - "Consumers of batch order and batch identity (weaverengine run.go, resume.go, record.go, strand.go, journal.go and shared batcher callers): does anything still assume contiguous or ascending card numbers, or the last batch being the highest, including on resume, re-entry and a batchification recomputed after the plan or config changes?"
  - "internal/weaverengine/render.go and weaver-template-batch.md: does the rendered slice carry everything the entry lists, including the pointer to the whole record, for a batch of several cards? Check Uses resolution, missing or uncited decisions, empty sections, and whether any rule the old stencil held that the entry did not ask to change is dropped or contradicted."
  - "internal/discussionparser/decisionids.go: does DecisionTexts take the right span for each D<n> (nested headings, fenced blocks, adjacent decisions, duplicates, added-after-Discussion entries), and does it leave existing id readers' behaviour unchanged?"
  - "Batch gate and re-entry check (weaverengine strand.go, resume.go, the batch stencil): does one card gate over all the batch's cards run both the changed packages and the tests the cards name, and does the plan-level verify cover what was removed (dependents, guard step, main packages, wider tiers)?"
  - "internal/runplan/report.go and weaverengine/journal.go: is the optional reads list parsed, validated and journaled correctly, what happens to Webster and to older reports or records, and can its content corrupt the journal's structure?"
  - "Tests existing at the review base (render_test, run_test, reentry_test, config_test files, export_test.go removal): is any assertion removed or widened without a Loosened-Check trailer or an equally strict replacement?"
  - "Docs and claims: do docs/overview.md, implementer-spec.md, the batcher and weaverengine package docs, template comments and _lym/landing/summary.md match the code? Check the Merge danger door and one-word blast radius against changes to report format and config meaning, and how the summary's omission of the entry's before-and-after measurements stands under the rubric, given the record holds no added entry for it."
---

Seed focus for round 1, drawn from the board entry under `## Goal`, the diff stat and the change description.
The answer key is a decision record alone, with no `Added after Discussion` entry.
