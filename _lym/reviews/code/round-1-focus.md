---
round: 1
focus:
  - "internal/helplint against TestCLIForm_EveryCommand in cmd/lym/clitree_test.go: settle which help texts the test measures that the source reading does not see or measures differently. Look at the ways a command's Long gets set in the tree other than a composite literal field, Long fields filled through parameters, method values, struct fields, loops or appends, and texts with a part known only at run time. Running lym loom lint-limits on this tree shows what lands in partly_read."
  - "internal/helplint/eval.go and lint.go: settle whether a text within the cap can be reported over it, or an over-cap one passed with no mention in partly_read. Look at longest() over several assignments and +=, shadowed names and closures, resolution of same-named functions, methods and literals in calls(), and format verbs in formatted()."
  - "internal/helplint/source.go and lint.go on repositories other than this one: settle what happens with several source extensions (the Go parser over non-Go files that hold the marker or `Long:`), a file that does not parse, nested worktrees, vendored or generated directories, and a cap constant written in a form helpCap rejects. The decision record asks that a repository lacking a limit passes and says nothing of it."
  - "gatecli.TestCountRises against checkTestCounts: settle whether the two can disagree on the same tree. Look at which packages each judges (tier run package times against every changed package), the config and root each passes to readTestCounts, errors that one logs and the other returns, and whether errNoGoModule also silences a misconfigured hub that should be reported."
  - "Tests of the new behaviour: settle whether the lint-limits verb's findings, pass and fail envelopes, and working-tree reading are held by a test, and whether the assertions added to existing tests (cmd/lym, internal/gatecli budget_integration_test.go, internal/loomcli) check what they claim and have been run in their tiers."
  - "The words describing the check (darn-fragment-docs-and-commits.md item 6, the lint-limits Long text, docs/overview.md, internal/helplint/doc.go, the three PATTERN files): settle whether each matches the code, including when the verb passes a part and what 'fix what either reports' asks of a writer when a finding cannot be fixed by editing."
---

Seed pass: no round has been judged.
The entries follow from the decision record's requirement that the check and the gate cannot disagree.
The test count logic is shared by both, while the help text reading is a separate source evaluator, so the first three entries weigh that side.
