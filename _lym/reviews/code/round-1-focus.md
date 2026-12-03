---
round: 1
focus:
  - "internal/gatecli/farmdotnetumask_integration_linux_test.go, the added comment lines: check each claim against the farm's root-mode code and lymbin.StartFarm. Does root mode create its run user with useradd, hand the run's files to it, and write system directories? Does a test farm's user namespace map one uid alone?"
  - "The same comment's closing claim that the fault stays covered by the toolchain store's and the install directory's mode tests: do tier0 TestStoreToolchainOpensTheDistributionToEveryUserUnderAnyUmask and tier1 TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary exist and pin the modes the comment says they cover?"
  - "Scope against the decision record's added entry: the diff must add no root-mode farm test and no lymbin or PATTERN change; only the written finding lands. Is the comment the finding, and does it say what the entry says, that no tier can run a root-mode farm on the gate host?"
  - "_lym/landing/summary.md: does every claim, and the Merge danger door and blast radius, match a diff that changes one test file's comment alone? Does any repository text the diff adds name the tooling (board, Sketch, decision record, gate tier)?"
---

The diff is a comment-only change to one test file, so correctness risk sits in the comment's factual claims.
The comment's line breaks are the comment lint's subject and not a finding.
