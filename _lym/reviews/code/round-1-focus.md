---
round: 1
focus:
  - "Readers of a run record's findings: trace every consumer of `CostFindings` and `BudgetFindings` (reports, budget-only handling, re-run and landing paths, card-verify, red-first) and settle whether each treats `TestCountFindings` as the record requires."
  - "Which runs judge the count in `internal/gatecli/testcounts.go` and `budget.go`: check the ratchet-off, budget-off, narrowed-scope, unmeasured-package, no-parent and unreadable-count paths against the record's Done-when that a diff adding a top-level test past the baseline fails."
  - "What the count matches in `internal/testreach/testcounts.go`: settle whether the any-two-argument `Run` rule, and the test-like declarations it does or does not count, agree with the record's 'top-level test functions and subtests the static scan finds' on this repository's own test files."
  - "Baseline choice and edge trees: settle how the merge-base count behaves for a new, moved or renamed package, a nested module, and a branch that holds landed child work or a merge of the parent, compared with the record's 'read from the parent branch'."
  - "The rise as way out: read how `lym gate baseline raise` records, validates and expires a rise, and settle whether it lifts a count finding wherever the gate later judges that change (another task's rise, another machine, after the task lands), and what else it resets when only the count rose."
  - "Texts against the record's Change list: check that the darn red-first passage, bug-entry fragment, each review rubric that can ask for a test, PATTERN-test-speed and the heddle text the runs read carry the rule once, agree with each other and with the code, and name hubs or language rows where no count is judged correctly."
---

The diff adds a gate check, a static counter and matching text in four commits.
The entries follow where the record's Done-when could be missed: record consumers, skipped runs, counting and baseline semantics, the raise path and the texts.
