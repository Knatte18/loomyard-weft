---
round: 1
focus:
  - "internal/lymtemp/session.go and sweep.go: does the per-session TMPDIR directory key on a session identity (e.g. strand GUID) rather than the worktree root, and is every path component derived from that key safe (no traversal, no collision between sessions of one worktree)?"
  - "internal/shuttleengine/tenter.go: can a revival, which rebuilds its tenter line from a stored line, reach the same session key a fresh start used, and does it reuse or recreate the same directory rather than leaking a new one or sharing the worktree one?"
  - "Removal of the session directory: is it removed when the session ends and when the worktree is torn down, on every exit path (normal end, error, revival), and does the sweep never remove a directory of a live session?"
  - "Call sites of the changed lymtemp, tenting and claudecli/machine.go functions: is any caller left on the old per-worktree signature or behaviour, and do doc.go files, docs/overview.md and pattern/PATTERN-lym-files.md agree with the code as landed?"
  - "Tests in lymtemp, shuttleengine and tenting: do they still check what their names say (session isolation, removal, revival), and is any assertion loosened or any new test redundant?"
---

Seed from the decision record's Goal (per-session key, removal at session end or worktree teardown) and the 16-file diff. The record has no Scope, Rulings or Acceptance sections, so focus follows the Goal alone.
