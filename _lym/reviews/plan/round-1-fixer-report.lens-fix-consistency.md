Task: check that the fix's changes agree with the sibling cards, rows and cross-references they touch (fix-consistency lens).

**MEDIUM: card 3's target lists miss the helpers its new text replaces**
- **Changed text:** `03-fabric-test-imports.md`, "The worktree seam tests" paragraph, together with its Edit list.
- **Issue:** The text now says `fakeWorktreeSeam` "becomes a `fabrickit.WorktreeSeamRecorder`" and that "`requireOneEvent` and the other two helpers become calls of the kit's". The type `RecordedWorktreeEvent` also replaces `recordedEvent`. But the Edit and Delete lists name only `fakeWorktreeSeam` and `requireOneEvent`. `recordedEvent`, `requireCloneMadeEvent`, `requireWarning`, and the methods `fakeWorktreeSeam.failWithin`, `onMadeDo` and `under` appear in neither list, though the change reaches each of them.
- **Evidence:** In `worktreeseam_integration_test.go`, `recordedEvent` is at :45, `requireCloneMadeEvent` at :159, `requireWarning` at :169, and the methods at :94-:115. The card's Edit list holds only `internal/fabricengine_test#fakeWorktreeSeam` and `#requireOneEvent`, and it has no Delete section.

**LOW: card 2 still lists `assertFoldersAndNoPortals` as an Edit target**
- **Changed text:** `02-workspace-builder-seam.md`, "Tests in fabric". It now says `readWorkspaceFolders` keeps reading the file, and that `assertFolders`, "and through it `assertFoldersAndNoPortals`", still read what the verb wrote.
- **Issue:** After this fix, nothing in `assertFoldersAndNoPortals` changes: it calls `assertFolders`, which is unchanged. Yet the Edit list still carries it, while `assertFolders` is not listed. The Edit entry is a leftover from the replaced design, where the helper moved to `HubWorkspaceFilesForTest`.
- **Evidence:** Card 2 Edit list: "`internal/fabricengine_test#assertFoldersAndNoPortals`". The helper's body is at `verbs_regenerate_integration_test.go:23-30`.

**LOW: card 8 says `AddFailedByTheHookStillRegenerates` checks the error's identity, but the test does not**
- **Changed text:** `08-add-flow.md`, Tests: "`Add` returns the injected error that `addSteps` kept, and the regenerated file lists no folder for the failed pair."
- **Issue:** The subtest only checks that `err` is not nil. That leaves F1's kept-error rule, "never overwritten by an inverse or the regeneration", with no row or assertion anywhere in the card that would fail if the error were lost. The test also needs no edit for this, so the sentence describes the test as stronger than it is.
- **Evidence:** `verbs_regenerate_integration_test.go:43-45`: `if _, err := h.Topology.Add(...); err == nil { t.Fatal(...) }`. None of `TestAddFlow`, `TestAddRollback` or `TestMutationRecord_AddRollbackOrdersCreationBeforeItsOwnDestruction` asserts the returned error's identity after the inverse actions run.

**LOW: card 8's action list now has a sentence spliced into it**
- **Changed text:** `08-add-flow.md`, Actions paragraph: "…records in the facts that it created the worktree;\n`ActionWorktreeAdd`'s kind comment in `internal/fabriccore/action.go` then names `SHA` …; `ActionHookInstall`, …".
- **Issue:** The new sentence about the kind comment sits in the middle of the semicolon-separated action list. The list now reads as if the kind comment were one of the actions. That sentence belongs in the Intent, as F18's fix asked.
- **Evidence:** It sits between the `ActionWorktreeAdd` item and the `ActionHookInstall` item of the action list.

I made no further tool calls; everything I checked was already in my context.
