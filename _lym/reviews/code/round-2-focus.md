---
round: 2
focus:
  - "In internal/testkit/tmuxkit, do the tests of procStartTicks, and of Main reading the test binary's own start time as runStart, check them against a value independent of procStartTicks itself (proc_test.go, tmuxkit_integration_linux_test.go, tmuxkit.go)?"
  - "In internal/testkit/tmuxkit/tmuxkit.go, leftovers decides which processes belong to an earlier run: how does it treat a child that an earlier run's server, pane shell or watchdog forks after this test binary started, can a process of this run be marked as earlier, and do the afterRun and leftover doc comments state the rule the code follows?"
  - "In internal/testkit/tmuxkit, do tests fail when the start-time comparison in leftovers changes between < and <=, or when the grace-wait loop in afterRun also waits on processes of an earlier run (tmuxkit_integration_linux_test.go#TestAfterRun_ProcessOfAnEarlierRun)?"
  - "Does the account in _lym/landing/summary.md of which run left the reedcli processes claim no more than the diff and the commit messages of the review range bear out?"
---
