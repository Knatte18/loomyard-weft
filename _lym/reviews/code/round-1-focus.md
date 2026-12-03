---
round: 1
focus:
  - "internal/fabriccore/removal.go and internal/fabricengine/remove.go: with OwnBySuffix set, does a remote removal keep a colleague's `knut/<slug>` on origin and reach the slug's real own branches, and does a local or no-origin removal still take the right path (no OwnOriginRead loop, no origin read when LocalMode)?"
  - "RefuseRemoval phase order: the new FieldPairOwnOrigin case sits before the merge probes; does it change which refusals fire first, or the Answer.Phase a caller relies on, for pairs not on a suffix-only branch?"
  - "ownBranch() merging Pair.OwnBranch with OwnOnOrigin: check every consumer (RemovalJob, RemovalResult, isOwnBranchAction, ownRecordsBranch, removalOwnBranchActions) for a case where OwnOnOrigin names a branch with no local copy and a local delete or tag is still emitted."
  - "originOwnBranch in internal/fabricengine/pairbranch.go: does it see a records-only or task-only branch on origin, and does the error path leave r.originErr and the snapshot consistent with the sibling FieldPairOrigin reader?"
  - "Test economy in internal/fabriccli and internal/pairteardown: are the new broad flows (addreconcile, pushsyncstatus, removalseams, teardown additions) merged cuts, or do they duplicate coverage another test still holds? Did any deleted narrow test guard a data-loss or record-corruption break that no remaining test catches?"
  - "Loosened checks: assertions or limits removed or widened in tests that exist at the review base (cli_test.go, anchor, hubpull, removelanding, requiredseams, handover, leftover, runread); is each removed assertion still held by a test on the same behaviour?"
  - "Scope against the Goal: the 'Wanted' list asks for tier1 time measured three runs before and after and the package_budget_exempt row reported to the orch; does the diff or its commit messages carry that report, and does it touch gate.yaml or anything the Goal assigns to the orch?"
  - "Commit bc26da501 (pairteardown dirty-board step restores the board file it wrote): is it a bug fix with a Root-Cause trailer naming the defect, and is it licensed by the Goal?"
  - "Test-only seams or helper changes in the broad tests (shared hubs, t.Parallel use, cleanup of shared state): can one flow's leftover state make another order-dependent or flaky?"
---

Seed focus from the decision record's Goal (slug fix plus the broad-test cut of `fabriccli` and `pairteardown`)
and a read of the non-test diff in `fabriccore` and `fabricengine`.
