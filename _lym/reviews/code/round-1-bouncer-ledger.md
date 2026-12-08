---
round: 1
ledger:
  - key: accept-records-any-text-as-path
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: accept-writes-snapshot-before-commit
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: reconcile-exemption-seams-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: time-dropped-change-reported-restored
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: goto-mismatched-records-keeps-snapshot-silently
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: goto-hook-skips-reopen-on-park-error
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: accepted-untracked-keeps-old-copy
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: reconcile-exemption-trusts-subject
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: drift-verify-seam-checks-miss-new-seams
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: goto-hook-reopen-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-flow-test-idle-ask-span
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: amend-subtest-named-three-flags
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: records-commit-sha-unused
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so every key opens here.
The gating keys are the accept path (any text recorded as an accepted path; the snapshot written before the amendment commits) and the untested real fabric seams the reconcile exemption rests on.
The LOW keys cluster around the same three areas: the accept form of `lym drift amend`, the goto hook's reopen of the judge window, and the reconcile exemption's trust in a commit subject.
