---
round: 1
ledger:
  - key: loosened-farm-host-check-no-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised one finding.
In both .NET farm fixture tests, the verdict record no longer has to come from the farm host after a farm attempt with `RunnerCrash` set.
The decision record's "No test seam" entry asks for that widening, but no commit in the range carried a `Loosened-Check:` trailer naming it with its measured cause: the `Internal CLR error. (0x80131506)` SIGABRT in the gate logs.
The fix is a new commit carrying that trailer, so it is mechanical.
The finding is consistency-class, so it does not gate convergence.
