---
round: 2
ledger:
  - key: file-length-ratchet-not-targeted
    rounds: [1]
    status: resolved
  - key: intake-owed-line-never-clears
    rounds: [1]
    status: resolved
  - key: level-branch-scan-misses-forms
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: dobby-loop-go-line-cap-headroom
    rounds: [1]
    status: resolved
  - key: beammodes-failed-read-literal-missing-triage-cells
    rounds: [1]
    status: resolved
  - key: slack-hook-help-says-autonomy-on
    rounds: [1]
    status: resolved
  - key: severe-go-header-says-autonomy-on
    rounds: [1]
    status: resolved
  - key: intake-test-subtests-misdescribed
    rounds: [1]
    status: resolved
  - key: unknown-level-fallback-unreachable
    rounds: [1]
    status: resolved
---

Round 1 raised nine findings; round 2 resolves eight of them.
The ninth, `level-branch-scan-misses-forms` (F3), narrowed from MEDIUM to LOW:
card 9's widened match rules close most of it, and what remains is the bound the background file states,
which omits two forms the rules pass.
The fix is a rewording of that bound in card 9's Intent, with no rule or target change.
