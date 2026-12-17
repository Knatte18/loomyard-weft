---
round: 1
ledger:
  - key: landing-check-reads-worktree-not-task-head
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: commit-refusal-implemented-as-finalize-halt
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: shell-row-destination-spellings-escape
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: steer-embeds-unchecked-paths
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: overview-finalize-passage-misses-lym-dir-halt
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-conditional-rows-miss-lym-dir-row
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: case-folding-and-read-only-false-denies
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so there is no earlier ledger.

The diff adds a shell guard row and a Finalize landing check for `_lym` and `.lym` at a worktree root that is not the anchor.
The review found no BLOCKING defect.

- The gating item is the landing check's evidence: it tests the worktree with `os.Lstat` instead of comparing the trees of the task head and the branch point.
- The open decision is whether a landing halt satisfies the board entry's wording about refusing the commit.
  It is deferred to the run's parent.
- The rest are gaps in the shell pattern's spellings, unchecked paths in the row's texts, two overview passages and a NIT on case folding and false denies.
