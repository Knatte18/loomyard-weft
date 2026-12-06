---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/machineusage.go `recordedHubAccountDirs`: the inside-area test is now `areaConfigDir(defaultAreaAccount)`'s `inside`, where the old code read `records.Inside`. Do the two agree in every session that used to see `records.Inside` true, including one where `c.areaDir` is nil or errors? Settle whether an area session can still reach the other-hub read and take the lock."
  - "Same function, outside an area: the old code skipped `IsAreaHub` when `records.Inside` was true and ran it otherwise. Settle that the outside-area result and error text are unchanged, as the board entry's 'keep the outside-area behaviour' asks."
  - "`knownHubAccountDirs` and `accountUsage`: inside an area the own `c.worktree.AccountDir` is still appended and read. Settle that this read opens no `.lock` file the area contract refuses, and that `takeHubReading` and the per-hub block merge behave when the list is only the own dir."
  - "Scope against the board entry: it asks that no new grant enter the area contract, and that usage is read from the machine-wide and own account directories only. Check the diff adds no grant and that no other read path of another hub's usage records inside an area remains."
  - "doc.go and the comments in machineusage.go: check each new sentence says what the code does (`told worktree's own` hub, 'inside an area it returns none'), and names no tooling."
  - "machineusage_test.go `InsideAnAreaOnlyTheOwnHubsPerHubRecordIsRead`: check it fails on the old code and holds the own-hub and other-hub cases with literal expectations. Judge it under test economy against the existing subtests of `TestClaude_UsageIsMachineWide`."
  - "Commit message `Root-Cause:` trailer: check it names the defect the diff removes."
---

Single commit touching `claudeengine` only. The change description at `_lym/landing/summary.md` was not read for this seed.
