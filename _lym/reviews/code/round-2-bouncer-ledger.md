---
round: 2
ledger:
    - key: start-test-scripts-board-claim-by-hand
      rounds:
        - 1
      status: resolved
    - key: draft-refusal-names-pause-unusable-before-pair
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: cleared-run-status-lets-draft-through
      rounds:
        - 1
      status: resolved
    - key: failed-status-write-strands-claimed-entry
      rounds:
        - 1
      status: resolved
    - key: second-claim-overwrites-other-machine-draft
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: kindbusy-comment-omits-draft-cause
      rounds:
        - 1
      status: resolved
    - key: run-lock-doc-blurs-two-refusals
      rounds:
        - 1
      status: resolved
    - key: cleared-status-test-scripts-run-unfinished-seam
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1: seven findings.
The main path (claim under the board's write lock, give way to a draft, refuse a draft over a run status) does what the task asks.

Round 2: five of the seven are resolved, two stay open, and one finding is new.

- The fix for the cleared-status gap holds in the code, but its new test row answers the `RunUnfinished` seam with an always-true closure, and the real read in `internal/hubboard/rununfinished.go` has no test.
  This is BLOCKING under `PATTERN-test-stand-ins`.
- The second claim can still write over a draft pushed by another machine.
  The run's parent has ruled it in scope; the fix also reaches the halted-status write at Worktree-Create.
- The draft refusal words the pause right now, but for an entry whose status was cleared or replaced it still says the cancel leaves the entry a draft.
