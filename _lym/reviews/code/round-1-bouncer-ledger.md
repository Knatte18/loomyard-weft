---
round: 1
ledger:
    - key: records-placeholder-uses-code-anchor-not-weft
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: session-tmpdir-violates-pattern-lym-files
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: tmpdir-per-worktree-not-per-session
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: overview-lymtemp-line-omits-session-dir
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
# Ledger narrative, after round 1

This is the first round, so no keys carry over from an earlier round.

- **records-placeholder-uses-code-anchor-not-weft** (F1): the `records` and `records_git_dir` placeholders are filled from the code worktree's anchor, not from the `<task>-weft` records worktree.
  As a result the weft gets no grant, and a subpath anchor makes every tented start fail.
  The test pins the wrong value.
  The fix threads `Dirs.Records` through the config into the tenter and machine.go, so it changes an interface.
- **session-tmpdir-violates-pattern-lym-files** (F2): a session-directory TMPDIR goes against PATTERN-lym-files § Temp root.
  The run's parent must choose: land a PATTERN change, or drop the tmpdir fill.
- **tmpdir-per-worktree-not-per-session** (F3): the diff makes one tmpdir per worktree, where the board entry asks for one per session, and no ruling records the choice.
  The parent must accept it or ask for a per-session directory.
- **overview-lymtemp-line-omits-session-dir** (F4): the `internal/lymtemp/` line in `docs/overview.md` needs to mention the session directory.
