---
round: 2
ledger:
    - key: records-placeholder-uses-code-anchor-not-weft
      rounds:
        - 1
      status: resolved
    - key: session-tmpdir-violates-pattern-lym-files
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: tmpdir-per-worktree-not-per-session
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: overview-lymtemp-line-omits-session-dir
      rounds:
        - 1
      status: resolved
---
# Ledger narrative, after round 2

- **records-placeholder-uses-code-anchor-not-weft**: resolved in round 2.
  The records placeholders now come from the `<task>-weft` records worktree.
- **session-tmpdir-violates-pattern-lym-files**: still open.
  Ruling parent-696837 chose to land a PATTERN change in this diff, and the change has not landed.
  The code stays, and the review spells out the edit to `pattern/PATTERN-lym-files.md` § Temp root.
- **tmpdir-per-worktree-not-per-session**: still open.
  Ruling parent-dfbf2b keeps the per-worktree directory.
  What is missing is an Added after Discussion entry in the decision record, which the review leaves to the run's parent.
- **overview-lymtemp-line-omits-session-dir**: resolved in round 2.
