---
round: 1
ledger:
  - key: creel-post-help-names-operator-machine
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: dropped-unnamed-peer-assertion-no-trailer
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: texts-still-speak-of-listed-peers
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reconcile-warning-removes-kept-retired-keys
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hubview-farm-credited-to-wrong-machine
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farm-dir-move-fails-run-waiting-on-throttle
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: guide-omits-own-user-farm-takes-no-throttle
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: env-marker-farm-enabled-hides-reinterpret-notice
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round. The review finds that the change does what D12 asks and that no finding blocks.

The open items are local corrections:

- a missed neutral machine name in the creel help;
- stale "listed peer" wording;
- four edge cases, in the reconcile warning, the hub view farm row, the farm directory move and the reinterpretation notice;
- a missing sentence in the gate farm guide.

`dropped-unnamed-peer-assertion-no-trailer` leaves the test as it is and waits for the run's parent to decide whether the removal stands without a trailer.
