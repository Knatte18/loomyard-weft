---
round: 2
focus:
  - "In waitForFixtureProcessesToExit (internal/loomcli/smoke_helpers_test.go): does every killed process, pusher or plain, killed before, at or after the deadline, get up to fixtureProcessPatience from its own kill to leave /proc before the test fails, however short the caller's patience is?"
  - "In the same function: does a repeatedly appearing pusher or a process still present after its kill change when plain processes are killed, or whether the wait ends at all?"
  - "Do the doc comment of waitForFixtureProcessesToExit, its failure message and the commit messages' statements about the wait after a kill match the code on every kill path?"
---
