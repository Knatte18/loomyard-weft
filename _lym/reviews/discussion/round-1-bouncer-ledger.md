---
round: 1
ledger:
  - key: d5-handback-park-vs-declared-wait
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d9-precedence-silences-severe-stalls
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d13-comment-author-bypasses-trust-check
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d9-covered-marker-not-persisted
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: new-stall-chase-clock-vs-sleep
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d8-row-time-bound-phase-sum
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: declared-waits-miss-running-wait-rows
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d13-triage-ignores-sub-beam-autonomy
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: intake-agent-powers-unbounded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d13-token-login-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d12-concludes-on-report-existence
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: intake-verb-no-machine-or-orch-bound
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d4-no-grace-across-driver-death
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d11-respawn-on-permanently-failing-issue
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d13-bug-notes-can-be-lost
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: intake-role-parent-directives-parity
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d4-attempt-number-key-vs-precedence
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d7-two-lines-rationale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d7-verify-marker-bound-input
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d6-two-bounds-combination
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d3-repeat-bound-settle-read
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d12-no-report-issues-stay-open
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d15-release-refusal-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d11-interval-floor-behaviour
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round: every key is new and open.

The findings fall into these groups:

- Stall detection and chasing: which halts and running rows are waits by design, what one-chase precedence covers
  and how long it is remembered, the clock the intervals run on, and the bounds of the individual stall kinds.
- The intake agent: its powers, its spawn and conclusion conditions, where its verb may run, and its role wiring.
- Bug-note triage: whose text it trusts, which beams it covers, how it reads the token login, and how a note is not lost.
