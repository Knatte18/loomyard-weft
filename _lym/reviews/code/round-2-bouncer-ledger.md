---
round: 2
ledger:
    - key: landing-check-reads-worktree-not-task-head
      rounds:
        - 1
      status: resolved
    - key: commit-refusal-implemented-as-finalize-halt
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: shell-row-destination-spellings-escape
      rounds:
        - 1
      status: resolved
    - key: steer-embeds-unchecked-paths
      rounds:
        - 1
      status: resolved
    - key: overview-finalize-passage-misses-lym-dir-halt
      rounds:
        - 1
      status: resolved
    - key: overview-conditional-rows-miss-lym-dir-row
      rounds:
        - 1
      status: resolved
    - key: case-folding-and-read-only-false-denies
      rounds:
        - 1
      status: resolved
    - key: shellguard-imports-lymdirs-outside-leaf-set
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: change-description-says-landing-check-reads-worktree
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
The diff adds a shell guard row and a Finalize landing check for `_lym` and `.lym` at a worktree root that is not the anchor.

Round 1 found no BLOCKING defect.
Its gating item, the landing check testing the worktree instead of the task head's and branch point's trees, is fixed, as are the shell pattern, row text, overview and false-deny items.

Round 2 opens two BLOCKING items:

- The new shellguard row file imports `internal/lymdirs`, which `PATTERN-leaf-packages` does not admit. The import arrived in round 1 and was not raised then. The fix is either to have the caller supply the directory names or, by the parent's decision, to amend the constraint.
- The change description still describes the old worktree-based landing check.

The question whether a Finalize halt satisfies the board entry's wording about refusing the commit is still held by the run's parent.
The arbiter ruled to keep the halt, and the record has no added entry that settles it.
