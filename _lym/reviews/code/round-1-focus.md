---
round: 1
focus:
  - "Cut pull-request tests (finalize_pr_test.go, prreview_test.go, prreview_wait_test.go, prreview_session_test.go) against D2 and D3: for each removed row and each removed assertion in a kept row (head, push, lock, mark, record or halt-kind checks), is there a W, G, P or U risk that no remaining row or other kept test guards?"
  - "The rows and fakes that remain in those files: does each still reach the branch its name claims and fail if that guard broke, after assertions, seams and fixtures were stripped, rows were merged, and t.Parallel was added to the wait tests?"
  - "TestFinalize_PullRequest: does it still hold what the pattern background that names it says it holds?"
  - "Description and config cuts (beamdescribe_test.go, config_test.go, the deleted describe_test.go and describereview_test.go, TestFinalize_ConfigChangeNotice): does any removed case alone guard W, G, P or U, including lost or overwritten description text, the review-record reset, local config overrides and an unreadable or unparsable config file at landing?"
  - "D10: compare namedConfigKeys in confignotice.go with the inline choice removed from finalize.go for the same behavior, and check TestNamedConfigKeys against each outcome D10 names, with one row per outcome."
  - "Comments after the change: the rewritten doc comment on configChangeNotice, the header and doc comment in confignotice.go, the test functions in the touched test files that now have or lack doc comments, and file headers that describe what a test file covers. Do they meet the repository's comment convention and match the code?"
  - "Leftovers of the deletions: helpers, fixtures, fakes, production functions or testdata whose last user was a deleted test, including the recorded terminal scenario the change description says is left in place (PATTERN-test-only-code); and any doc, pattern background, guard list or comment that still names a deleted test, file or function."
  - "Edited research docs (README.md, no-fake-other-modules.md, loom-landing.md, test-cut-fault-study.md): does each statement about removed and still-standing stand-ins, and about the keep rule these cuts were made under, match the tree and the decision record?"
  - "The change description and commit messages: check the figures against D12 (which git-call measure and which test-count it states), the stated production growth against D10's estimate and its reason, the claims of what stays and what is removed, and the Loosened-Check trailers against the deleted tests and rows."
---

Seed focus for round 1, from the decision record, the commit messages, the change description and part of the diff.
