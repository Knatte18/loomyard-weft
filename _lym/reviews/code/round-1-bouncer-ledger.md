---
round: 1
ledger:
  - key: commit-pass-reads-own-park-as-lifted
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1: one LOW finding (F1). The commit pass in `releaseReplayedRaddleParts` treats a park the commit itself added as a standing park, so a refused or lost park can release a part. The review's fix text spells out the correction, so it is mechanical. It does not gate.
