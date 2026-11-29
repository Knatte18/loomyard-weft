---
round: 2
focus:
  - "In internal/loomcli/smoke_recordseedresume_test.go, TestRecordSeedStuck_ResumeRunsDiscussion: for each row, does some assertion fail if the `lym loom resume` call is removed or does nothing but exit 0? In the ReseededJacquard row the driver that `lym loom start` spawns can already have the run at Discussion-Write, and internal/loomcli/resume.go writes a different success message for an already-running run than for a spawned driver."
  - "In internal/loomcli/smoke_recordseedresume_test.go: do the test's doc comment and row comments state what each row's start and resume do, and what each assertion observes?"
  - "In internal/loomcli, around readRunStatus, waitForCurrentProducer and the header of smoke_helpers_test.go: do each helper's file placement, doc comment and failure message, and the file header, fit all current callers, and do _lym/landing/summary.md and the commit messages of the range describe the helper move as the code shows it?"
---
