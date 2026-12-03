---
round: 3
focus:
  - "internal/fabricengine/broadguards_test.go (TestDestructionGate_RefusesOrActsPerCheck, the row RemoveKeepsATaskBranchHoldingUnlandedWork and the doc-comment line about a removal keeping a task branch whose commit its parent lacks) and internal/fabricengine/broadflows_test.go (TestRemove_ArchivesTheRecordsTipAndTearsThePairDown, the subtest DiscardsAnUnlandedTaskBranchUnderAnArchiveTag): after the latest commits, is the kept task branch and its reported CodeBranchKeptReason still checked, without redundant hub coverage, and do both tests' doc comments match what they check?"
---
