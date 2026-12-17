---
round: 2
ledger:
    - key: runner-answer-line-forgeable
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: freeze-start-refusal-loses-host-git-refusal
      rounds:
        - 1
      status: resolved
    - key: fabricengine-30s-after-figure-unmeasured
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: freeze-hold-spans-webster-reset-lease-wait
      rounds:
        - 1
      status: resolved
    - key: runner-start-unbounded
      rounds:
        - 1
      status: resolved
    - key: runner-start-error-names-wrong-git-command
      rounds:
        - 1
      status: resolved
    - key: runner-bad-cwd-reads-as-git-exit-126
      rounds:
        - 1
      status: resolved
    - key: runner-freeze-decided-once
      rounds:
        - 1
      status: resolved
    - key: gitexec-doc-overstates-env-filter
      rounds:
        - 1
      status: resolved
    - key: gitrepo-wrapped-comment-claims-whole-contract
      rounds:
        - 1
      status: resolved
    - key: grantssections-doc-agent-start-only
      rounds:
        - 1
      status: resolved
---
Round 1 opened 11 findings, most of them from running host git steps through one long-lived confined runner shell.
Round 2 reports nine of them resolved and raises no new one.

Two stay open:

- **Answer line:** still BLOCKING. The parent's and the arbiter's rulings ask for a separate wrapped start for the stage adds and a per-start secret on request and answer lines, and the review reports neither built.
- **30 s after figure:** held by the run's parent, who allows one measurement run on the final head after the review rounds. It should not be run before then.
