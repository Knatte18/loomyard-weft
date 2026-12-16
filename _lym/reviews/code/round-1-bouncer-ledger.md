---
round: 1
ledger:
    - key: at-work-chased-overrun-rechased-and-posted
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: chased-stall-silent-after-pause-lift
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: wake-hold-pause-carries-no-lym-reason
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: lym-pause-stall-keeps-heldat-after-other-pause
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: plain-pause-leaves-lym-reason-on-live-entry
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: paused-batten-run-child-unread
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: template-halt-chase-min-text-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: chase-stencils-know-no-repeat-or-wait
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: gate-stall-key-pipe-unquoted-in-wait-command
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: wait-silences-other-stalls-at-same-place
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: loosened-chase-count-tests-hide-repeats
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: wait-end-posts-knockoff-same-tick-undocumented
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: pause-chase-of-batten-stop-names-no-batten-verb
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: question-post-asks-about-batten-run
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: desktop-launcher-doc-section-deleted
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: chasewait-geometry-errors-skipped-silently
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: pause-reason-cut-drops-way-forward
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: study-outcome-names-no-slug
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: idle-pause-post-mixes-two-clocks
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: beam-group-help-omits-chase-wait
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 (first round, no prior ledger): 20 findings, 2 BLOCKING (F1 and F2, both design), 9 MEDIUM, 7 LOW, 2 NIT.
Gating design findings: F1, F2, F4, F5, F9, F10.
The two BLOCKING findings are the core defects: a chased row-overrun stall is chased and posted again while the run is at work, and a chased stall goes silent for good once a pause lifts.
F4 depends on F2's change to `liftStall`.
F11 asks for exact count assertions in the chase tests, so it should be redone after F1 and F2 are fixed.
No relabels.
