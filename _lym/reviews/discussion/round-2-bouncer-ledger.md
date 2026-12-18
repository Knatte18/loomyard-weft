---
round: 2
ledger:
  - key: study-preamble-updated-only-in-last-part
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: second-clone-registration-has-no-sharer
    rounds: [1]
    status: resolved
  - key: second-board-cannot-reach-amended-tip
    rounds: [1]
    status: resolved
  - key: measurement-run-may-be-carried-no-no-carry
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: catch-up-adds-other-savings-to-measured-fall
    rounds: [1]
    status: resolved
  - key: target-miss-allowance-unbounded
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: push-refspec-fact-unpinned
    rounds: [1]
    status: resolved
  - key: one-repo-mark-slot-key-claim
    rounds: [1]
    status: resolved
  - key: fabricengine-builder-call-site-rationale
    rounds: [1]
    status: resolved
  - key: part-filer-wording-and-fourth-part-reason
    rounds: [1]
    status: resolved
---

## Round 1

Ten findings: one BLOCKING, five MEDIUM, four LOW, on study upkeep, second-clone hubs, the measurement rule and smaller points.

## Round 2

Three findings, all design: two MEDIUM, one LOW. Seven round-1 keys are resolved; the second-board one because its design was removed.

- **Study upkeep:** earlier parts now update the study, but the last part marks it `acted-on` with two recommendations still open.
- **Measurement rule:** carried runs are ruled out, but neither the host nor the source of the figure is pinned to the part's own run.
- **Missed target:** the miss is now bounded by a floor; the per-test git count it also relies on has no named measurement.
