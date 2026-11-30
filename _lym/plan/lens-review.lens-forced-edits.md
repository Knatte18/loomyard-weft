```yaml
lens: forced-edits
outcome: reported
```

Lens: forced-edits — what each card's change forces outside the members it names.

**Findings**

1. **BLOCKING — card 6 (pair-branch-rules), Delete set.** Card 6 deletes `Topology.pairTaskBranchLocal`, `Topology.originPairBranch` and `Topology.originTaskBranch`. Callers outside `pairbranch.go`/`pairparts.go` still use them, and no card lists any of these callers, so the package stops building at card 6:
   - `internal/fabricengine#Topology.pairRecordsTip` (`recordsreads.go:88` and `:103`)
   - `internal/fabricengine#Topology.SettleGonePairTeardown` (`pendingteardown.go:101`)
   - `internal/fabricengine#removeRun.read` (`remove.go:292`, the `FieldPairOrigin` reader)
   - `internal/fabricengine#discardSteps.read` (`taskbranchdiscard.go:129`, the `FieldDiscardOriginBranch` reader)

   The card's Intent claims callers "do not change" for `pairBranchNames`/`slugOfBranch` only. Fix: either keep the three methods as thin callers of the new flow, or list the four readers with a re-sign or a retarget onto `runPairBranch`.

2. **BLOCKING — card 2 (workspace-builder-seam), Delete `internal/ideengine#WorkspaceContent`.** `internal/ideengine/workspacecontent_test.go:15` `TestWorkspaceContent` calls `WorkspaceContent(...)` at `:35`. Card 2 does not list it, so `ideengine`'s test build breaks. Its rows (the tasks member, the root subject for an empty beam, the `LymBinary` swap) need to fold into `TestBuildWorkspaceFile` or be deleted, with the file removed.

3. **BLOCKING — card 2, `lymWrittenInPrime` with no builder installed.** `internal/fabricengine_test#leaveLymsIgnoredFiles` (`clone_singlerepo_integration_test.go:85-99`) writes `.vscode/settings.json` and `.vscode/tasks.json` in the prime as files lym itself wrote, then expects the hub to hold no work origin lacks. Under card 2, fabricengine's test binary has no builder, so `Written` is empty and those files are named as work. Every test that uses that helper then gets a reset refusal or an `existingHubError` it did not expect, and neither card 2 nor card 3 lists the helper or its callers. Fix: install the echo builder with `Written` set in those tests (sequential), or drop the `.vscode` files from the helper and accept the new nil meaning.

4. **LOW — card 8 (add-flow), deleted `rollbackAdd`.** These comments still name `rollbackAdd` once it is gone:
   - `livestate_verbs_test.go:357-361` and `:424`
   - `remove_archive_integration_test.go:122`
   - `mutation_record_integration_test.go:2`, `:49` and `:72` (the last inside `TestMutationRecord_AddRollbackOrdersCreationBeforeItsOwnDestruction`'s failure text, which card 8 does edit)

   The enclosing members of the first two are unlisted.

5. **LOW — card 2, `beamWorkspaceMark` replaced by `fabriclayout.BeamWorkspaceMark`.** The doc comment of `internal/fabricengine#removeStaleBeamWorkspaces` (`hubworkspace_write.go:49`, "with beamWorkspaceMark") names the deleted constant, and card 2 lists that member only under `Uses`.

6. **LOW — cards 4 and 5, deleting a file's only test.** Each of these leaves a test file with no test, and the cards do not say the file goes:
   - `TestExcludeLinesToStrip` is the only test in `unwire_exclude_test.go` (card 4).
   - `TestUnwireJunctions_ExcludeLineFollowsTheSiblingWalk` is the only test in `unwire_exclude_integration_test.go` (card 5).

   Both files should go as whole-file `Delete` targets.

7. **LOW — cards 7, 8, 10 and 11, `Uses`.** These cards name members that earlier cards create by bare glyph rather than by the `plan:` handle that declares them: `RefuseAddParent`, `FindAdoptCheckedOut`, `NewPairAnchor`, `CloneResetCommand`, `ExistingHubRefusal`, `ResolveShortname` and `AdoptRecordedAnchor`. `lym quarry resolve` answers `not_found` for each. The gate will report this mechanically.

**Tool calls made**
- `lym quarry resolve` over every existing glyph the cards name: my context had no resolve answers for the card glyphs.
- A grep for callers of every deleted or re-signed member: the pre-read had callers only for the concern's own files.
- Reads of the suspicious call sites, plus a search of docs for the workspace-content hook: I needed to tell real calls from comments, and the docs search had not been run.
- `lym quarry glyphs` for the members enclosing the stale callers, plus a grep for `.vscode` fixtures in tests: I needed the glyphs to name the callers, and the `lymWrittenInPrime` reliance had not been checked.
- A read of `clone_singlerepo_integration_test.go:78-100` and its glyph spans: to confirm the `.vscode` fixture is a no-work helper.
