---
round: 1
focus:
  - "internal/loomcli/smoke_helpers_test.go, waitForFixtureProcessesToExit: does every killed process, on every kill path (a pusher killed before the deadline, a pusher killed at or after it, a process killed at the deadline, one that appears after a kill), get its own bound to disappear however short patience is, as the record's Goal asks?"
  - "internal/loomcli/smoke_helpers_test.go: do the doc comments of fixtureProcessPatience and waitForFixtureProcessesToExit, the inline pusher comment and the failure message state what the code does on each of those paths?"
  - "internal/loomcli/fixtureprocesses_integration_linux_test.go and the other callers of waitForFixtureProcessesToExit: with the longer wait after a kill, does each row still check what its name and comments say?"
  - "Commit fc824689a: do its message, including the Root-Cause and Loosened-Check trailers, match the code change and name everything it loosens?"
---

The code change is one test helper in one commit. The first entry comes from the pusher branch, which renews the deadline only for a kill at or past it.
