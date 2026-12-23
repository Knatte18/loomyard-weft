---
round: 1
ledger:
    - key: junit-build-failure-closed-as-farm-fault
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: shortage-marker-hides-package-build-failure
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: cache-fault-pattern-misses-cgo1-files
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: no-verdict-then-pressure-stop-judged-as-code
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: halt-of-other-kind-drops-unjudged-line
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: failed-cache-drop-skips-and-is-reported-done
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: early-peer-check-skips-guard-steps
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: timed-host-rule-names-host-local
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: budget-rerun-docs-lack-pinned-exception
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: local-rerun-wording-in-language-guides
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: webster-verify-help-omits-farm-fault
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: unjudged-cause-lists-incomplete
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: tmux-tier-refusal-reason-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: free-space-floor-guide-misstated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: door-called-two-way-over-wire-field
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round. The weight sits in the rule that decides whether a failed farm run is a farm fault or a judged code failure (`faultedOnFarm`): it is too wide for junit build failures and shortage markers, and too narrow for a pressure-stopped rerun. A second theme is the Go build-cache fault detection and drop. The rest is one missed guard-step case, one open author decision about the timed-host spec, and stale or incomplete texts.
