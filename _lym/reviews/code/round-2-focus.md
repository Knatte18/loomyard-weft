---
round: 2
focus:
  - "The halt of the No-Change-Check row and the real changed-path reader `taskChangedPaths` (wired in internal/loomcli/darnwiring.go): is the row's Done and Stuck verdict exercised over real git, for example in internal/loomcli/historyfamily_pairhub_test.go, with the parent's merged commits left out of the set, and would the assertions fail if the halt or the base were wrong?"
  - "Test stand-ins around the changed-path seam `TaskChangedPaths`, including internal/loomrecipe/darnrecipe_test.go: does any test the diff adds or changes assert behaviour against a fake that PATTERN-test-stand-ins forbids, and do the remaining tests and their comments still check what they say?"
  - "The evaluation run profile in internal/runprofile/template.yaml against a hub that sets `darn.report_dir` (see `reportPassage` in internal/darnengine/spec.go): can the writer of an evaluation run still be told to commit a file that the No-Change-Check row then halts on, and do internal/runprofile/runprofile_test.go and internal/runprofile/doc.go agree with what the profile sets?"
---

Round 1 changes are expected in the tests of the new halt and in the evaluation profile's darn settings, so these entries point the next review at those sites.
