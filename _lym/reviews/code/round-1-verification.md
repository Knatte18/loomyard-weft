---
round: 1
entries:
  - key: deleted-tests-took-uncovered-engine-behaviour
    status: closed
    finding: F1
    reason: "Commit 5ba1433c1 restores TestTipsOnOrigin, TestHeadContainsAnswersAnUnmovedHeadWithoutWalkingHistory, the NamesHubFileFoldersByTheInstalledNamer subtest before the parallel ones, an ErrNotLive/ErrPairNotLive Add subtest and TestPull_NoSurvivingAnchorAborts, with headers updated, builderCallCap set to 2035 and summary.md updated; go vet of internal/fabricengine passes."
---
