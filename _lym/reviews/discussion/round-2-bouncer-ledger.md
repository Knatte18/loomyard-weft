---
round: 2
ledger:
    - key: narrowing-source-undefined
      rounds:
        - 1
      status: resolved
    - key: build-config-union-two-sites
      rounds:
        - 1
      status: resolved
    - key: mergerecord-overlap-no-reading
      rounds:
        - 1
      status: resolved
    - key: d6-exempt-set-misses-kind-packages
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: test-patterns-read-by-landing-fixer-cap
      rounds:
        - 1
      status: resolved
    - key: citation-check-has-no-plan-row
      rounds:
        - 1
      status: resolved
    - key: formatter-reading-contradicts-d3
      rounds:
        - 1
      status: resolved
    - key: farm-cache-dirs-vs-langtable-imports
      rounds:
        - 1
      status: resolved
    - key: d1-bound-unstated-against-fed-guards
      rounds:
        - 1
      status: resolved
    - key: pytest-counter-running-peer-conflict
      rounds:
        - 1
      status: resolved
    - key: plan-no-change-claim-misses-new-languages
      rounds:
        - 1
      status: resolved
    - key: d3-value-handoff-misfits-farm-and-guard
      rounds:
        - 1
      status: resolved
    - key: d6-scan-bound-understated
      rounds:
        - 1
      status: resolved
    - key: open-risk-1-is-writer-choice
      rounds:
        - 1
      status: resolved
    - key: shellguard-imports-langtable-leaf-pattern
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised 14 findings; the round-2 review resolves all but one.
The still-open round-1 key is the D6 exempt set (review F2 carrying F4): whole `.go` and `go.mod` literals remain in Go-only files that implement no kind D3 names.
Round 2 adds one BLOCKING design finding: D3 has the shell guard read the embedded table through `internal/langtable`, outside `PATTERN-leaf-packages`' closed import set, with no declared change in the record.
The task's declared PATTERN changes in this run's prompt already list that admission, so the record must state it.
