---
round: 1
ledger:
    - key: start-test-scripts-board-claim-by-hand
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: draft-refusal-names-pause-unusable-before-pair
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: cleared-run-status-lets-draft-through
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: failed-status-write-strands-claimed-entry
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: second-claim-overwrites-other-machine-draft
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: kindbusy-comment-omits-draft-cause
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: run-lock-doc-blurs-two-refusals
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1: seven findings, all new and open.
The main path (claim under the board's write lock, give way to a draft, refuse a draft over a run status) does what the task asks.

What gates:
- The changed start test stands in for the board's claim, so no test joins the pre-run hook to a real board.
- The draft refusal names `lym tender pause --hold`, which is refused while the run has no pair.
- The draft check reads only the loaded board status, so clearing or replacing that status first lets a later draft pass. Its fix adds a seam to the board's config, which needs fresh review.

What does not gate:
- A failed status-file write leaves a claimed entry with no run.
- The second claim can write over a draft pushed by another machine. The review leaves the choice (accept the gap or build a refusal) to the run's parent.
- Two comment and doc wording points.
