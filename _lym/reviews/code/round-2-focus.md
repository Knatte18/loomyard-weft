---
round: 2
focus:
  - "internal/runpusher/parent.go (pushParent, prepareParent, unrecordedBlockers) and its tier0 tests: for the rule that nothing is pushed while the parent is owned elsewhere, and the rule that a dropped run's landing commit is not recorded again, does a test hold each rule and fail when it is broken, and is push behaviour, including the order of the owner check and the no-landing branch, unchanged against base 33f8dbaa321959e67dff83fa103c3e2245d11e8b?"
  - "internal/loomcore/subjectpath.go, internal/planparser, internal/runplan/fingerprint.go and internal/loomcli/subjects.go: is the plan overview file name and the top-level card file pattern each declared once, with planparser as the plan format's parser, and does the plan directory hash cover the same files as at base 33f8dbaa321959e67dff83fa103c3e2245d11e8b?"
  - "internal/loomcore/riskbudget_test.go: do the tests of the unknown risk profile refusal and the caps-below-budget refusal follow the PATTERN.md entry on refusal way forward (refusals tested broadly, never one test per refusal), and do they still assert the exact refusal strings?"
  - "docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md preamble and its entry in docs/research/README.md: does the claim about how many of the four rules moved to internal/loomcore were tested only through a hub agree with the tier0 test TestDocumentSubject in internal/loomcli/subjects_test.go?"
---
