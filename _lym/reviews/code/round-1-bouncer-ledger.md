---
round: 1
ledger:
  - key: missing-tool-skip-pattern-misses-repo-wordings
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: farm-tool-skip-rerun-overrides-failed-or-timed-out-attempt
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: no-test-tool-skipped-pass-stays-off-green-record
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: tool-skip-detection-reads-any-kept-line
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tool-skip-line-claims-pass-on-failed-run
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: copies-merge-drops-tool-skips
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised its findings against the gate's handling of tests that skip for a missing program, all in `internal/gatecli`.
The gating ones are the skip pattern's coverage of the repository's own wordings,
the farm rerun firing on attempts that also failed or timed out,
and the missing call-level test that a tool-skipped pass is neither recorded green nor carried.
The rest concern which output line counts as the skip reason, the wording of the tool-skip line on a failed run,
and the `--copies` merge losing tool skips.
Each finding's text fixes the result of its correction, so all are marked mechanical.
