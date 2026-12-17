---
round: 1
ledger:
    - key: runner-answer-line-forgeable
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: freeze-start-refusal-loses-host-git-refusal
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: fabricengine-30s-after-figure-unmeasured
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: freeze-hold-spans-webster-reset-lease-wait
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: runner-start-unbounded
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: runner-start-error-names-wrong-git-command
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: runner-bad-cwd-reads-as-git-exit-126
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: runner-freeze-decided-once
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: gitexec-doc-overstates-env-filter
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: gitrepo-wrapped-comment-claims-whole-contract
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: grantssections-doc-agent-start-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened 11 findings, all still open.

Most follow from one change: host git steps now run through one long-lived confined runner shell in place of one wrapper start per git.
That affects who can write the answer line, how a refused start surfaces, how long the freeze is held, and the start's bound and errors.

The answer-line finding and the 30 s measurement finding need a ruling from the run's parent.
