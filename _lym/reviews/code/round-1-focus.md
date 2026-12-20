---
round: 1
focus:
  - "Behaviour of the burlerengine move: compare internal/burlerengine/conclude.go and its callers in review.go and fix.go with the base code, branch by branch and in order (run-error precedence, ErrRequirementsUnmet only under a fix fan, keepAssistReports and accept reads, fork audit against failed gate, when Forks and Warnings are set). Does anything differ from D2, and does TestConcludeHalf hold each branch that broke before or guards a run's state?"
  - "Behaviour of the planglyph move: does internal/planglyph/gitquery.go, as called by Delta and EncloseAt, keep the base precedence and error wrapping, and does its table hold the two rows the acceptance criteria name?"
  - "Lost coverage: for deleted tests in each of the six packages, does a named kept row or flow assert the same rule? Check the ledger's 'Removed tests' lists in .scratch/test-cut-loom-plan-ledger.md against the deletion and fold commits, above all for rules that guard records or run state, and for names missing from the lists."
  - "Loosened checks: compare each Loosened-Check trailer's stated reason with the code (does the kept row really run the same branch, is the check really a lower package's answer), and look for weakened or dropped assertions in any fold commit that carries no trailer for them, including the loomcli and planglyph commits."
  - "Flows against D4: in the planglyph real-git flow and hostile-git test, the two new steps of TestLoomVerbsOverABadReedPair, the pair-hub family steps and the three loomrecipe shed flows, is every listed leg and case still asserted, and can each new assertion fail? Do the flows enter only through the surfaces D4 and PATTERN-loom-core allow?"
  - "D3 rigs: in each package, do two test files still declare helpers doing the same job, does any helper, export-for-test or fixture (testdata/glyphchain subdirectories included) go unread, and does any new kind of stand-in appear?"
  - "D8 names: does any comment, doc.go, //testtiming:keep reason, pattern background, inventory row or guard allowlist in any package still name a test, test file, helper, fake type or fixture the diff moved or removed, or describe the replacement wrongly (for example the rewritten comments in cmd/lym/pathrules_test.go and docs/research/no-fake-other-modules/)?"
  - "Test conventions in new and reshaped test files: tiergate.Require first, one tier per file, t.Parallel where no process-global state is touched, no process started from a tier0 file, and table rows built from the package's own facts."
  - "Figures and record: are the figures recorded in the decision record consistent with the tree (test lines, top-level test counts, builderCallCap against the call sites left) and with D1 and D4's criteria?"
---

Seed pass for round 1. The entries follow the decision record's acceptance criteria and the shape of the diff:
production changes are confined to the two rule moves in `burlerengine` and `planglyph`, and nearly all the rest is test folding and deletion, where the main risk is a rule that no kept test holds any longer.
No round has been judged, so no entry states a verdict.
