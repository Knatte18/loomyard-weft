---
round: 1
ledger:
  - key: foldcpu-count-from-other-measurement
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: confirmed-lone-cpu-marks-not-repeated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: confirmed-loaded-cpu-before-lone-split
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: linux-hold-not-lifted-after-killed-feed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tier-parallel-default-texts-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: daemon-wakeups-feed-spawn-list-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: failed-second-cpu-reading-hides-held-run
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: farmwire-doc-overclaims-fewest-cpus
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the reviewer found every change of the decision record made and none unrequested, and reported tier 0 and tier 1 green over the six changed packages.
The one gating finding is in the stored CPU baseline, where a kept time can take the CPU count of a different, costlier measurement.
The rest are two edge cases in the re-run judgment, one hold left on after a killed feed, one failed CPU reading, and texts that lag the change.
The PowerShell and systemd steps of the hold were read only, not run.
