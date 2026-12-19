---
round: 2
ledger:
  - key: d7-cost-source-cannot-measure-run
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d4-options-cannot-remove-capability
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d2-families-unsettled-criterion-passes-with-no-move
    rounds: [1]
    status: resolved
  - key: deletion-by-cover-undefined-drops-only-test
    rounds: [1]
    status: resolved
  - key: d3-tripwire-bound-misses-new-files
    rounds: [1]
    status: resolved
  - key: d6-recording-with-only-deleted-reader
    rounds: [1]
    status: resolved
  - key: d2-ratchet-entry-removed-under-cap
    rounds: [1]
    status: resolved
  - key: d5-process-count-uncounted-production-exec
    rounds: [1]
    status: resolved
  - key: d5-sandbox-exit-mapping-loses-exec-pin
    rounds: [1]
    status: resolved
  - key: open-risks-item-asks-parent-nothing
    rounds: [1]
    status: resolved
  - key: open-risks-stale-stage-tent-policy
    rounds: [1]
    status: resolved
  - key: d1-bashlookup-both-tables
    rounds: [1]
    status: resolved
  - key: d5-env-file-kind-runs-under-bash
    rounds: [1]
    status: resolved
---
Round 1 opened 13 findings (1 BLOCKING, 4 MEDIUM, 5 LOW, 3 NIT).
Round 2 answered 11 of them as resolved and raised 2 MEDIUM design findings, each carrying a round-1 one.

- `d4-options-cannot-remove-capability`: the fix added wrappers that embed `fakeEngine` and claimed the plain fake holds only `ForkAuditor`.
  It also holds `SetupScreenGuide` and `InterruptGuard`, so the absent-capability branches are still unreachable.
- `d7-cost-source-cannot-measure-run`: the source of the tier1 figure is settled.
  Still open: no named host, no pass condition for a measuring call, and test counts from `calls` offered as proof the tier ran.
  The review marks one point unverified: whether a farm run's locally rerun host-skipped tests stay out of the record's package costs.
