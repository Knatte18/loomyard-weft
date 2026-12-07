---
round: 2
ledger:
    - key: unrun-moved-tests-leave-tier-green
      rounds:
        - 1
      status: resolved
    - key: hub-farm-toolchains-lack-uv-node
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: upkeep-stencil-omits-capability-skips
      rounds:
        - 1
      status: resolved
    - key: no-test-moved-test-local-failure
      rounds:
        - 1
      status: resolved
    - key: no-test-skipped-tier-not-carried
      rounds:
        - 1
      status: resolved
    - key: run-flag-appended-after-args
      rounds:
        - 1
      status: resolved
    - key: moved-build-failure-names-no-log
      rounds:
        - 1
      status: resolved
    - key: merged-record-keeps-farm-counts
      rounds:
        - 1
      status: resolved
    - key: upkeep-doc-omits-capability-skips
      rounds:
        - 1
      status: resolved
    - key: toolskipped-doc-omits-capability-skips
      rounds:
        - 1
      status: resolved
    - key: wanttoolskips-comment-omits-capability-skips
      rounds:
        - 1
      status: resolved
    - key: run-go-over-file-length-cap
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: tierrun-go-over-ratchet-entry
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 found that a tier still passed when tests moved from the farm could not run on this machine,
along with related gaps in tests, argument order, the merged record, a log name and skip wording.
Round 2 reports all of those resolved.

The round 1 fixes pushed `internal/gatecli/run.go` and `internal/gatecli/tierrun.go` past their file-length limits,
which round 2 raises as BLOCKING.

The hub's farm toolchain list remains a decision for the run's parent;
the review reports an arbiter ruling that accepts the gap.
