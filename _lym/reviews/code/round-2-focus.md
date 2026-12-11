---
round: 2
focus:
  - "In internal/shuttleengine/tenter.go (checkTenterStart, CodeRunConfinement, RevivalWrap) and internal/claudecli/machine.go, settle which directory fills the records and records_git_dir placeholders. Is it the task's records worktree (<task>-weft, configengine.Dirs.Records via fabricengine.ConfigDirs) or the code worktree's anchor (Location.AnchorPath())? Does internal/tenting/tenting.go forAgent refuse an empty records root instead of letting dotgit.Read read the process cwd?"
  - "In internal/shuttleengine/tenter_test.go, settle whether the hub fixture's expected records and records_git_dir values are the records checkout's paths, and whether its grants.yaml declares records_git_dir so that a wrong value would fail the test."
  - "Settle whether the TMPDIR that internal/tenting/tenting.go forAgent hands a child (Confinement.TempDir) agrees with pattern/PATTERN-lym-files.md § Temp root, which says no code hands a child a TMPDIR that is not a run directory. If the diff keeps a session-directory TMPDIR, does it land a PATTERN change to that section or carry a Pattern-Departure trailer?"
  - "Settle whether the tmpdir directory (lymtemp.SessionDir) is keyed per session as the board entry's Goal asks (a per-session temporary directory under lym_temp), or per worktree root, and whether a ruling in the decision record accepts any difference."
---

Each entry restates the sites and the question it covers, so a reviewer can work from it without the round-1 review.
