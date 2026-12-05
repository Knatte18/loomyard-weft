---
round: 1
focus:
  - "contracts/orchrole/orch-role.md against the pre-change role (git show bca1e64bf:contracts/orchrole/orch-role.md): does every rule dropped, merged or tightened live on in the role, an on-demand file or a text the orch already reads? Settle the Bounds line 'nothing an orch must do is lost' for the Escalations, Chases and request-mail sections."
  - "The four new role-*.md request files (record-review, code-review, drift-judge, row-reached) and role-beams.md: is each moved section carried whole, and does each pointer line in the role name its mail so an orch finds the file from the mail alone?"
  - "internal/orchcli/rolerequests.go: does settablePerTask read HubOnlyWayForward correctly for each of the four keys, and does keyOn handle every value type the lookup can return (bool, list, string, nil)? Check the fail-open path on a read error."
  - "internal/orchengine/prompt.go RenderRoleFile: the template condition values ('on' versus empty) against how writeFilled and the role's conditions treat them; a nil Paths.Requests or Paths.Autonomy; every other caller of RenderRoleFile, including the resume, watcher and start paths, passes the full Paths."
  - "Scope against the answer key: the Goal asks for a pointer rendered only when the key is on or settable per task, and about half the bytes at start. Does the diff deliver the per-worktree rendering the Goal describes, and does the change description's own claim that every pointer renders on every hub square with the Goal's aim?"
  - "Settlement table: RenderActionsAt in internal/stopclass/actions.go and AutonomyTableAt in internal/orchengine/autonomytable.go. Does the column drop only rows whose cell is lym or none? Does role-autonomy.md still resolve every cross-reference to a row now left out, and does role-autonomy-levels.md carry the whole table for a notice of another level?"
  - "role-autonomy.md Releasing notes: does the pointer to the board-policy skill match what that skill actually says, so no orch step is lost?"
  - "Tests: TestRenderRoleFile_RendersWhatTheWorktreeHasActive, TestRenderActionsAt and TestRoleRequestKeys_NameATaskSettableKeyForEveryRequest against the test-economy rule: tautological expected values, per-helper tests the public surface covers, assertions on static prose, and any assertion widened or removed in an existing test (start_test.go, markers_test.go)."
  - "Docs and comments: docs/overview.md, internal/orchengine/doc.go, internal/stopclass/doc.go and new doc comments for accuracy against the code; documents the diff adds that name the tooling that wrote them; and the change description's Merge danger door and blast radius against what the diff changes."
---

Seed focus for round 1, set from the decision record's Goal, the commit message and the diff's Go and stencil changes.
