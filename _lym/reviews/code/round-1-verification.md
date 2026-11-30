---
round: 1
entries:
  - key: fabric-test-code-grows
    status: open
    finding: F1
    reason: "Net shrink is met (-6 all, -686 fabric, -54 with ideengine) and duplicates 1, 2, 4 are gone, but 2d734dc97 restored the three UnderivableName flow rows 357410ad6 cut, so TestCloneFlow in internal/fabriccore/cloneflow_test.go still lists each snapshot twice, against duplicate 3; their no-action assertion differs from the Cause rows', yet one listing could hold both"
---
