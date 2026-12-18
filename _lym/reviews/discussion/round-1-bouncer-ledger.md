---
round: 1
ledger:
  - key: study-preamble-updated-only-in-last-part
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: second-clone-registration-has-no-sharer
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: second-board-cannot-reach-amended-tip
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: measurement-run-may-be-carried-no-no-carry
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: catch-up-adds-other-savings-to-measured-fall
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: target-miss-allowance-unbounded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: push-refspec-fact-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: one-repo-mark-slot-key-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: fabricengine-builder-call-site-rationale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: part-filer-wording-and-fourth-part-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

## Round 1

Ten findings, all open: one BLOCKING, five MEDIUM, four LOW.

- **Study upkeep:** the record updates the study's preamble and index entry only in the last part, though earlier parts already act on the study.
- **Second-clone hubs:** no registration in scope appears to have two copiers, and the copy as written names no step that brings the second board to the amended tip.
- **Measurement rule:** no flag stops the gate carrying an earlier green run, a catch-up can fold another task's saving into the fall, and missing a target has no bound.
- **Lesser points:** an unpinned git push fact, a wrong slot-key claim, a false builder-count rationale, and wording on who files the parts and why there are four.
