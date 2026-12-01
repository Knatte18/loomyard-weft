---
round: 1
entries:
  - key: partial-goroot-send-kept-as-complete
    status: closed
    finding: F1
    reason: "5d876ff0c: provision.go closes the connection and returns on a writeGoRoot error, so no FrameGoEnd follows; by reading, the farm then closes the spool and storeGo keeps nothing; the new test asserts the missing end frame, not the farm's Go directory, and was not run (gate config error)"
---
