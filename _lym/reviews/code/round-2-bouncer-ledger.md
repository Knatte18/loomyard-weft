---
round: 2
ledger:
  - key: intake-timer-replaces-unconcluded-record
    rounds: [1, 2]
    status: resolved
  - key: triage-lines-routed-to-ancestor-orch
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: worktree-level-refusal-quotes-release-ask
    rounds: [1, 2]
    status: resolved
  - key: intake-role-text-names-only-dobby-line
    rounds: [1, 2]
    status: resolved
  - key: beamcli-doc-dobby-starts-triage-agent
    rounds: [1, 2]
    status: resolved
  - key: waiting-issues-unnamed-on-failed-intake-start
    rounds: [1, 2]
    status: resolved
  - key: rehanded-tidy-report-mailed-as-skipped
    rounds: [1, 2]
    status: resolved
  - key: intake-template-header-names-dobby-starter
    rounds: [1, 2]
    status: resolved
---

Round 1 opened eight keys. Round 2 found seven fixed (F1, F3 to F8). The key `triage-lines-routed-to-ancestor-orch` (F2, carried as F9) stays open. The arbiter ruled for own-orch routing with a `LineOrch` seam, and the review's fix text spells out each edit, so the fix is mechanical. The code does not carry it yet.
