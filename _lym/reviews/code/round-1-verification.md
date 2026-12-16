---
round: 1
entries:
  - key: farm-script-state-path-and-hub-path-literals
    status: closed
    finding: F1
    reason: "Commit 536218952 adds standalonestate.HomeStateSubdir and LymDirName (used in stateRootFor and stateHomeFor) and hubregistry.HubPathKey with a reflection tier0 test of the HubPath JSON tag; farmHubRecords is built from the constants and step 9 takes the key through {hubkey}, which renderFarmSetupScript fills."
  - key: farm-watch-window-no-backoff
    status: closed
    finding: F2
    reason: "Commit 536218952 changes the step 9 PowerShell loop in farmssh.go to start at $wait=5, double after each non-zero exit up to 60, and end on exit 0; the render test asserts it, and PATTERN-daemon-wakeups.md lists the wait; daemonwakeups_test.go scans Go ASTs only, so no list entry is needed."
---
