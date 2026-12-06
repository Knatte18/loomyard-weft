---
round: 2
focus:
  - "Board status names: check that the status for an abandoned entry is declared once as a named constant in `boardengine` (beside `StatusDraft`), that `internal/boardengine/siblings.go` and `internal/orchcli/rolerequests.go` (`mayStillSendMail`) both use it, and that no bare `\"abandoned\"` literal or second declaration is left in the diff."
  - "Standing orch rules: read `contracts/orchrole/orch-role.md` and `contracts/orchrole/role-run-calls.md` as the diff leaves them. Settle whether the rules that the orch runs no test suite itself, never edits or commits in either worktree of a task pair, and copies the gate rule with its timeout into a non-fork agent's brief are read at every orch start, or sit only behind a pointer whose trigger is an escalation or a change of a run's course."
  - "Parent choice in `releasedRunSettings` (`internal/orchcli/rolerequests.go`): settle whether the orch a released task's mail goes to is decided the way `hubgeom.ParentOf` decides a run's parent (origin record first, board second), and whether a task moved to another project or under a done project still gets its pointer on the orch that receives its mail. Check any git cost the change adds per released task at each render."
  - "Request-key lookup in `roleRequests` (`internal/orchcli/rolerequests.go`): settle whether the value read for a request key matches what a task pair forked from the orch worktree reads, given that a pair's local override layer is rewritten from the task's run settings and never inherits the orch worktree's local file; a local `false` over a tracked `true` must not drop a pointer that a run's mail still needs."
  - "Cross-references moved between files under `contracts/orchrole/`: for every moved sentence that points to a section by description (for example the run loop or the Releasing notes pass), settle that it names the file holding that section."
---

Round 2 reviews the whole range again; the focus entries name where the round-1 diff was weakest.
