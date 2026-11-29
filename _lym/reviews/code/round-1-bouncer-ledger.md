---
round: 1
ledger:
  - key: start-test-returns-before-placement-child-exits
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: handoff-pid-not-pinned-per-window
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: kdekit-opener-spawns-from-kit
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: recording-test-omits-plasma-kwin-versions
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: kdekit-session-absent-key-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: merge-danger-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: prelaunch-header-names-old-input
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened every key above.

- The machinecli start hand-off test has two gaps: it does not wait for the placement child to exit,
  and it does not check that each window's hand-off carries that window's own pid.
- `kdekit` has three: its opener spawns from a kit,
  its recording test does not require the Plasma and KWin versions,
  and no row pins what `kdekit.Session` answers for a key the recording lacks.
- The rest are text: the change description's blast radius and the `prelaunch.go` file header.
