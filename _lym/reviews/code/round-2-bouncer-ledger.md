---
round: 2
ledger:
    - key: preverify-fixer-on-batch-landed-run
      rounds:
        - 1
      status: resolved
    - key: overview-finalize-paragraph-stale-on-preverify
      rounds:
        - 1
      status: resolved
    - key: preverify-task-head-check-untested
      rounds:
        - 1
      status: resolved
    - key: landingshed-doc-contradicts-preverify
      rounds:
        - 1
      status: resolved
    - key: slotsflag-doc-not-pinned-across-builds
      rounds:
        - 1
      status: resolved
    - key: preverified-first-pass-waits-for-batch
      rounds:
        - 1
      status: resolved
    - key: preverify-uses-task-worktree-not-scratch-tree
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: finalize-go-over-file-length-ratchet
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 opened the keys on the new pre-verify in `internal/landingshed`, its landing prose, the `SlotsFlag` doc comment
and the choice of merge tree.
Round 2 reports all of them resolved except the merge tree choice:
the diff gates the task worktree where the board entry asks for a scratch tree,
and no added entry in the decision record settles it, so the ruling is the parent's.
Round 2 opens one new key: the round-1 fixes grew `internal/landingshed/finalize.go` past its file-length ratchet entry,
and the change description's figure for that entry has to follow the fix.
