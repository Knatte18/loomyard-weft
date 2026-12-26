---
round: 1
entries:
  - key: no-change-halt-tested-only-against-stand-in
    status: closed
    finding: F1
    reason: "a3a23dc4b (header 889e86310) drops the scripted path list from TestNewDarn_Routing and asserts Stuck/Halt then Done in DarnDepsBranchWork over loomshed.NewNoChangeCheck with the real taskChangedPaths(location); tier1 run of both tests and the builder cap test passed"
---
