---
round: 1
ledger:
  - key: removed-dir-drop-also-drops-written-dir
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: emptied-dir-with-nongo-files-still-reaches-go-test
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1: F1 says the drop in CardPackages must not apply to a directory that the cards also write a Create, Edit, Extends or Rename-new target into. F2 says the drop should test for a missing Go file via holdsGoFile and not for an absent directory via isDir.
