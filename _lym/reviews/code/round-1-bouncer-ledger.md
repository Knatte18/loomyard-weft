---
round: 1
ledger:
  - key: batten-run-starts-beam-dobby-not-driver
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: dobby-reading-uses-parent-not-driver
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: released-run-settings-groups-by-parent
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: adopt-subject-names-root-driven-beam
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: beam-await-start-dobby-noop-root-driven
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: beam-await-notice-names-refused-start
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: describer-skips-root-driven-beams
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: adopt-standing-move-misses-member-runs
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: settle-owner-write-string-compare
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: adopt-all-help-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-beam-start-all-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: record-lock-refusal-names-beam-orch
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened twelve findings against the root-driven beam change. The core theme is that several sites still resolve the run's parent through `ParentOf`/`ParentBeam` where the decision now requires the driver (`DriverOf`/`DrivingBeam`): batten's dobby bring-up (BLOCKING), the hand pass's dobby reading, the orch's request-mail pointers, and adopt-subject resolution for refusals. Beam-Await's dobby lifecycle for a root-driven beam is half-wired (liveness reads the driver, start is a no-op) and its notices name a start command the diff refuses. The describer step never runs for root-driven beams. Smaller items: adopt's pre-write standing-move check, a string owner comparison in settleOwnerWrite, and three stale help or doc strings.

Fix labels: F1, F4, F5, F6 and F7 change a resolution contract, add a seam or carry unverified assumptions, so they are design-wrong and need fresh review; the rest are local corrections the finding text already pins down.
