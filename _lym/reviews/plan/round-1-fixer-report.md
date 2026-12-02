---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: ruling
    reason: "The parent's added entry \"F4: editor saves refuse a moved-away key too\" chose option (b); Card 8 now carries the check in editOne's worktree path and in copyStagedToHub."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer-report — plan

## Changes

- **F1** (Card 4): removed the Create line `plan:internal/runprofile#motifModule`.
  The runprofile paragraph now says `jacquardSettings` names the module through `loomengine.MotifModule`, which runprofile imports with no cycle.
  `go list -deps ./internal/loomengine` lists neither runprofile nor configreg.
- **F2** (Card 4):
  - Added the Edit targets `internal/loomcli#TestSpecFor_FillsRunIdentityForSelf` and `internal/loomcli#seedLoomConfigWithFriction`.
  - The Tests paragraph says both `seedLoomConfigWithFriction` helpers move their `discussion:` block into a `motif.yaml` written beside `loom.yaml`.
  - The Tests paragraph also says `TestSpecFor_FillsRunIdentityForSelf` takes the Discussion soft cap from `MotifConfigTemplate()`, and that the row is checked to fail with `loomReviewBudget`'s motif fallback removed.
    The review named that fact as unverified, and a plan round cannot run the check, so the card hands it to the implementer.
  - The loomengine paragraph adds `plan.go` to the file comments that follow, with no new target.
- **F3** (Card 9): the failed-walk step now breaks a pair `weaver.yaml`, committed the way the existing step commits its broken `loom.yaml`.
  `weaver` is per-worktree (`internal/configreg/configreg.go:184`), so `ReconcileAll` fails in weaver's own turn, after the pass.
- **F5** (Card 7): each cross-pass `Moved` line opens with the old file's path, as `moveOldKeys`'s lines do.
  The line assertions in Card 7's standalone row and Card 9's `orchMail` check now match lines ending in the key text.
- **F6** (Card 7):
  - New `pendingFiles` type and `read` method, and `moveAcrossModules` takes `pending`.
  - `reconcileSparseFile` and `reconcileBaseWorktreeFile` are re-signed, both called only from `ReconcileAll`, and `ReconcileHubWideAt`'s hub-file read goes through `pending`, so in a dry run each module's turn judges the document the pass would leave.
  - The dry-run row of `TestReconcileHubWideAt_MovesAcrossModules` now runs with `PruneUnknown` over a dir holding a loom `discussion:` block, and asserts that loom's result reports no `Removed` path under `discussion`.
  - `TestReconcileAll_MovesAcrossModules` gains the same dry-run assertion for the forced local prune.
- **F7**: `lym loom insert-card 5 jacquard-motif-prose` added Card 5 and renumbered Cards 5–9 to 6–10, rewriting their references.
  - Card 5 is a Prosa card holding the stencil `.md` files, the four specs, `orch-role.md`, `docs/overview.md` and `glossary.md`, all removed from Card 4.
  - Card 4 keeps the recipe yamls, `stencils.go` and every Go file. Its scope sentence, Readers paragraph, ImpactSummary and the overview's Shared Decisions name Card 5 as the prose owner.
- `lym loom validate-plan` reports nothing beyond the baseline's one informational finding.

No test was added or changed in code this round, so no red-check applies.

## Self-check

- fix-consistency, LOW: the overview's Card 8 tier0 figure (0.15 s) is below Card 8's own rows, which add up to 0.2 s. **Fixed**: Card 8 is now 0.2 s and the total about 2.4 s.
- fix-claims, MEDIUM: Card 8's `TestDispatchHubWideBoard` row said "makes no commit", but the seam counts a call even when the write is refused, and the sibling refused rows assert `wantCommits: 1`. **Fixed**: the row asserts one seam call with its write refused.
- fix-claims, MEDIUM: Card 7's claim that "every read of a module file" goes through `pending` is false, since the template reads skip it. **Fixed**:
  - The claim is narrowed to the reads of the document a turn reconciles.
  - The card names the template reads that stay on disk, and why they cannot re-report a moved key: the document they shape the prune of already lacks it.
- fix-claims, LOW: Card 8 said the local-layer save is refused "before the file is written". **Fixed**: `configengine.Edit` validates the saved file and restores the previous one (`internal/configengine/edit.go:192-215`).
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

- **F4**: the parent's added entry "F4: editor saves refuse a moved-away key too" asks for a check of the save in configcli's worktree editor path and in `copyStagedToHub`.
  The check refuses a saved key `configengine.MovedAwayName` answers, names the new full key and restores the file, while the load keeps warning.
  Carried out in Card 8:
  - New `refuseMovedAwayEdit(spec, saved)`.
  - `editOne`'s worktree path snapshots the file before `configengine.Edit`, and on refusal restores it with `rollBack` and syncs nothing.
  - `copyStagedToHub` runs the check over the staged bytes before the hub write and wraps the refusal in `errHubFileLoad`, so the hub file is never changed and the staging copy is kept.
    This reaches the ruling's outcome without a write and a restore.
  - One tier0 row each in `TestEditOne` and `TestDispatchHubWideBoard`, plus `doc.go`, the Intent, the ImpactSummary and the overview's index line and tier0 budget.

  The parent was not told: the ruling was neither mistaken, redundant nor a recast.
