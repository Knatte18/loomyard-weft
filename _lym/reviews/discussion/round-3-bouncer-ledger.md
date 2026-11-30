---
round: 3
ledger:
    - key: d5-handback-park-vs-declared-wait
      rounds:
        - 1
      status: resolved
    - key: d9-precedence-silences-severe-stalls
      rounds:
        - 1
      status: resolved
    - key: d13-comment-author-bypasses-trust-check
      rounds:
        - 1
      status: resolved
    - key: d9-covered-marker-not-persisted
      rounds:
        - 1
      status: resolved
    - key: new-stall-chase-clock-vs-sleep
      rounds:
        - 1
      status: resolved
    - key: d8-row-time-bound-phase-sum
      rounds:
        - 1
      status: resolved
    - key: declared-waits-miss-running-wait-rows
      rounds:
        - 1
      status: resolved
    - key: d13-triage-ignores-sub-beam-autonomy
      rounds:
        - 1
      status: resolved
    - key: intake-agent-powers-unbounded
      rounds:
        - 1
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d13-token-login-unpinned
      rounds:
        - 1
      status: resolved
    - key: d12-concludes-on-report-existence
      rounds:
        - 1
      status: resolved
    - key: intake-verb-no-machine-or-orch-bound
      rounds:
        - 1
      status: resolved
    - key: d4-no-grace-across-driver-death
      rounds:
        - 1
        - 2
      status: resolved
    - key: d11-respawn-on-permanently-failing-issue
      rounds:
        - 1
      status: resolved
    - key: d13-bug-notes-can-be-lost
      rounds:
        - 1
      status: resolved
    - key: intake-role-parent-directives-parity
      rounds:
        - 1
      status: resolved
    - key: d4-attempt-number-key-vs-precedence
      rounds:
        - 1
      status: resolved
    - key: d7-two-lines-rationale
      rounds:
        - 1
        - 2
      status: resolved
    - key: d7-verify-marker-bound-input
      rounds:
        - 1
      status: resolved
    - key: d6-two-bounds-combination
      rounds:
        - 1
      status: resolved
    - key: d3-repeat-bound-settle-read
      rounds:
        - 1
      status: resolved
    - key: d12-no-report-issues-stay-open
      rounds:
        - 1
      status: resolved
    - key: d15-release-refusal-way-forward
      rounds:
        - 1
      status: resolved
    - key: d11-interval-floor-behaviour
      rounds:
        - 1
      status: resolved
    - key: d5-unstamped-escalations-never-chased
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d9-severe-cover-outlives-covering-stall
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d15-intake-fold-carries-outsider-text
      rounds:
        - 2
      status: resolved
    - key: d13-watermark-mails-older-bug-notes
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: batten-run-halt-outside-every-chase
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d3-tackler-attempt-recorded-before-render
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d13-provenance-rebuilt-from-issue-numbers
      rounds:
        - 3
      status: open
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d9-ended-chase-mutes-slow-stalls
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d9-pause-held-stall-keeps-covering
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 3 resolved every key open after round 2 and raised six BLOCKING design findings.
One reopens a round 1 key:

- `intake-agent-powers-unbounded`: the guard is described by the verbs it refuses,
  so other board writes stay open to the intake strand, and so does a fold into a project.

The other five are new keys:

- `batten-run-halt-outside-every-chase`: a halt at a batten row gets no chase and no severe post.
- `d3-tackler-attempt-recorded-before-render`: a failed render leaves an empty attempt that the successor driver reads as spent.
- `d13-provenance-rebuilt-from-issue-numbers`: outsider text can reach a note that triage reads as the token's own.
- `d9-ended-chase-mutes-slow-stalls` and `d9-pause-held-stall-keeps-covering`: the cover rule can still silence a stall.

Two areas keep producing new defects from one round's fix to the next:
D9's one-chase cover, and the path from outsider issue text to a started task or an unattended board write.
Both are described case by case in the record.

The review also lists points below its incremental bar under `## Rejected`; they are not findings and have no key.
