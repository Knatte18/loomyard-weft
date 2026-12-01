---
round: 2
focus:
  - "internal/envconfig/config.go and internal/gatecli/farmrun_integration_linux_test.go: does the \"LYM_\" prefix remain declared by exactly one named constant, and does the farm test reference it rather than declare its own?"
  - "internal/dobbyengine/passes.go listRuns and mergeListing: when a narrowed RunsOf read leaves out a named run that still exists, does the next non-probe tick list it again, and does recordOwed keep its state entry meanwhile?"
  - "internal/dobbyengine/passes_test.go TestDrivePasses_ReadsAgainOnlyTheRunsThatChanged: do tests pin each condition under which listRuns reads every run (owesAll set, a tick after held scheduling, a nil changed function, a failed full Runs listing), and the mergeListing append of a run the kept listing lacks?"
  - "internal/dobbyengine/loop.go daemon.run: does a test pass a non-nil changed function through Deps.Watch and observe that a non-probe tick reads only the named runs?"
  - "internal/beamcli/dobbywatch_test.go and internal/pairteardown/runread_integration_test.go: do the assertions fail when take stops forgetting what it returned, and does the listing comparison use an expected value independent of runReader.read, with a board entry present?"
  - "internal/dobbyengine/loop.go WatchChanges.All doc and doc.go: does the list of changes that touch every run match the directories dobbyWatchDirs gives no slug?"
---

Each entry restates its sites; none depends on an earlier round's text.
