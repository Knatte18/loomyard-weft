---
round: 1
ledger:
  - key: server-lock-held-across-pane-reap-wait
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: change-description-misstates-lock-span
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: endsessionbyname-doc-touches-nothing
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: acquireserverlock-doc-lists-two-holders
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, all open.
The gating one is the lock span in `internal/reedengine/overlay.go#endSessionByNameVia`, which covers the pane-children and socket-file waits, while `Down` releases the lock before its pane reap.
Its proposed fix splits `reapSessionVia` and moves the release, so the new structure needs a fresh review.
The other three are wording corrections to the change description and two doc comments.
