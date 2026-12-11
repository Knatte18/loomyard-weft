---
round: 1
ledger:
    - key: control-char-in-stored-line-escapes-tenter
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: revival-filter-breaks-wrapped-line-before-unwrap
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unconfined-strands-tented-after-revival
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: no-op-line-still-needs-tenter-start
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: revival-wrap-wiring-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: revive-filter-field-comment-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: sole-parsers-bullet-comma-splice
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 raised seven findings, all open.
The two that gate concern the revival step in `internal/shuttleengine/tenter.go`:
a stored line with a terminal control character can escape tenter when the launch script write fails,
and the orch revival filter runs on the still-wrapped line and breaks its quoting.
The open decision is whether strands that a fresh launch ran outside tenter should run inside it after a revival; the review defers it to the run's parent.
The rest are a no-op line case, a wiring test gap, a stale comment and a comma splice.
