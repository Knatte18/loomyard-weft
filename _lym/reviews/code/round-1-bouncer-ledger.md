---
round: 1
ledger:
    - key: phrase-rows-missing-jobs-16-17
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: run-post-tmux-tier-rule-lost
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: arbiter-binding-sentence-contradiction
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: spec-arbiter-general-rules-unsaid
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: review-request-overstates-line-contents
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: commit-claims-row-per-spec-section
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: stale-cause-list-comment
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1: seven findings. The gating ones are F1 (no phrase rows for jobs 16 and 17, a PATTERN-one-job-text breach) and F2 (the run-post lost its tmux-tier line). F3 to F7 are consistency findings, each with a local fix the finding text already states. No earlier ledger exists.
