---
round: 1
focus:
  - "Scope against the Sketch: it lists narrowedSteps, farmattempt, the tierSite slot label, the test-files line, the budget line and the no-targets refusal. Check each call site of renderTargetList in internal/gatecli against that list, and check whether another stderr line or slot label that joins every target is left whole, such as the `tierrun.go` line that builds `project` from `inv.targets` and the `only.go` narrowed line that joins `names`."
  - "internal/gatecli/run.go tierSite: the label also feeds the slot holder record and wait label. Settle whether any reader compares, parses or keys on the label's target text, so that a summarized label breaks a match, a dedupe or a holder lookup."
  - "internal/gatecli/budget.go budgetRerun: the Sketch says logs and run records change nothing. Check that the log line keeps every target and that the stderr line and the log line stay one format string, and that `result.causes` reaching a record or a log now carries a summary."
  - "internal/gatecli/targetlist.go renderTargetList: settle correctness on edge cases. Targets that are `./...`, a bare `.`, an absolute path, an import path with no shared prefix, duplicate targets, and a common directory that equals a target itself (the `min(len(common)+1, len(elements))` grouping). Check the summary's stated shape against what the code prints, and that the count and noun are right when a target is shorter than the common prefix."
  - "Scope of the range: `internal/fslink/linkcalls_enforcement_test.go` and `internal/lymcwd/enforcement_test.go` change in a commit unrelated to target lists. Settle whether the Sketch licenses them, and whether they loosen a check that exists at the review base."
  - "Edited tests: internal/gatecli/tiers_test.go changes an exact refusal string, and the refusal wording in internal/gatecli/tiers.go changed beyond the renderer (`the targets X` became `its targets, X,`). Settle whether that rewording is licensed and whether other tests or docs quote the old wording."
  - "Test economy for internal/gatecli/targetlist_test.go: check for duplicated coverage, tautological expected values and per-case tests that one table test could hold. Check whether any call site's behavior, beyond the renderer, lacks a test where a break would lose data."
  - "Doc and comment compliance: the new `doc.go` paragraph and the `targetlist.go` doc comments against the repository's constraints document, including any perishable tally such as the limit's value, and any tooling name in repository text."
---

Seed focus for round 1, set from the decision record and the review-range diff.
