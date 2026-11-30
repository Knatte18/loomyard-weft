---
round: 3
focus:
  - "`_lym/plan/08-add-flow.md` (AddVerdict, AddRule, runAdd, the facts) and `_lym/plan/11-clone-flow.md` (cloneSteps, teardownHub): for every failed read, stop and failed action, which error reaches the caller with which type and wrapping, and does rollback, regeneration or hub teardown run as `add.go` and `clone.go` do today? Check `errors.As` for `*ErrRemoteLeftover`, `errors.Is` for ErrWarpBindingMismatch, a failed origin-record read after both worktrees exist, and that teardownHub never gets a nil cause."
  - "`_lym/plan/02-workspace-builder-seam.md`: do the named `internal/ideengine` tests that read or assert the absence of a workspace file (run `grep -n 'HubWorkspacePath\\|BeamWorkspacePath' internal/ideengine/*_test.go`) all install the builder, and does the card name the search that proves it?"
  - "`_lym/plan/02-workspace-builder-seam.md`: does every test builder it prescribes (echoing, failing) satisfy PATTERN-test-stand-ins and PATTERN-test-isolation, either through an exception recorded in `_lym/discussion/decision-record.md` or by driving `ideengine.Workspace`? Does TestAnchorChange's subtest still fail when the anchor change never regenerates the workspace file (`anchorchange.go`, `anchorchange_integration_test.go`)?"
  - "`_lym/plan/03-fabric-test-imports.md`: does the worktree seam support it prescribes, in any kit or test package, add a stand-in for heddle's render, against PATTERN-test-stand-ins? Where it drives the real `heddleengine.Seam`, can the moved tests provoke the refusals they assert?"
  - "`_lym/plan/02-workspace-builder-seam.md`, the `leaveLymsIgnoredFiles` helper: does `TestCloneOneURL_JoinsTheNamespacedHub`'s `IgnoredFilesBesideTheOnesLymWrites` row, which expects `.vscode/launch.json, secret.env` in the refusal, still pass with no builder installed, where git may report `.vscode/` unexpanded?"
---

The first four entries cover the text that the open findings change.
The last is a possible gate failure in card 2 that no finding records yet.
