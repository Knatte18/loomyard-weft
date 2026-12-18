---
round: 1
ledger:
  - key: dotnet-build-only-step-dropped
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: file-waits-left-on-eventually-sleep
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: sleep-figure-uncounted-waits
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: status-wait-backstop-process-per-second
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: failed-watch-silent-backstop
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings, none gating: the dotnet build-only step was dropped without repeat coverage, three file waits remain on the sleep loop, the sleep figure does not say what it stops counting, the status wait still runs a process each second, and a failed watch silently drops to a 1 s wake. Each fix is spelled out in the review, so all are mechanical.
