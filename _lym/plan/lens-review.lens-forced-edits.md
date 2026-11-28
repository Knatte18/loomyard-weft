```yaml
lens: forced-edits
outcome: reported
```

Forced-edits lens findings over cards 1–9:

1. **BLOCKING**, Card 2 (Delete `internal/fabricengine#deleteWeftBranchOnRemote`): the delete leaves a live caller that no card lists, so the build breaks after card 2.
   - The caller is `internal/fabricengine/weftwiring.go:222`, which calls `deleteWeftBranchOnRemote(rec, l, branch, weftRoot, leaseSHA, &entry)`.
   - That call sits inside `internal/fabricengine#removeWeftWorktree` (`weftwiring.go:178`), its remote path with a lease.
   - `removeWeftWorktree` is not on card 2, and not on any earlier card.
   - Fix: add `internal/fabricengine#removeWeftWorktree` to card 2's Edit, and say in its Intent what replaces the leased weft delete there. One option is keeping the gated delete under a new name; another is moving it to an `ActionRefDelete` runner.

2. **BLOCKING**, Card 2 (Delete `internal/fabricengine#ArchiveWeftTipForTest`): a test outside the listed set still calls the deleted hook.
   - `internal/fabricengine/onerepository_lifecycle_integration_test.go:285` calls `fabricengine.ArchiveWeftTipForTest(...)` inside `internal/fabricengine_test#TestOneRepositoryPair_RecordsLiveInTheNamespace`.
   - Card 2 lists only the `TestArchiveWeftTip*` callers.
   - Fix: add that test to card 2's Edit. Its archive assertion in the one-repository namespace needs a successor, such as the child seam test on a one-repository hub, or it is cut with what holds it named.

3. **MEDIUM**, Card 2 (Delete `TestArchiveWeftTip_NoOriginSkips`, `TestArchiveWeftTip_UnreachableOriginErrors`): both carry `testtiming:keep` reasons that name assertions no other test makes.
   - The quarry doc for `archive_integration_test.go` says: "a configured but unreachable origin giving an error naming the tag and no tag on the real remote".
   - Card 2 says `TestTeardownChild` holds them. That is a tier0 row over a made-up read failure, so "no tag on the real remote" over a real unreachable origin then has no test.
   - Fix: card 2 names which test keeps the unreachable-origin assertion over git, or states that it is cut as guarding no rule of its own.

4. **LOW**, Card 3 (Edit `internal/fabricengine_test#TestRemove_ReturnsPairNotFoundWhenNothingRemains`): the card keeps only "the origin read over a real origin".
   - The test's `testtiming:keep` reason pins something else: "a user's stray directory and its file surviving a Remove that finds no pair" (quarry doc of `remove_finish_integration_test.go`).
   - If the stray-directory row is cut, the keep reason becomes false.
   - Fix: the card keeps that row, or rewrites the keep reason.

5. **LOW**, Card 2 / Card 6: the file comment at `internal/fabricengine/prune.go:23` still names the deleted `archiveWeftTip` ("archiveWeftTip belongs to the verbs that delete a branch").
   - Card 6 edits only Prune's members and lists no file header.
   - Fix: card 2 or card 6 lists the `prune.go` header comment, rewording it to name the core rule or drop the symbol.

6. **LOW**, Card 1: `internal/fabricengine/taskbranchdiscard.go:50,89` declares `var job *remoteTeardownJob` and builds `&remoteTeardownJob{Kind: remoteTeardownDiscard, ...}`.
   - Card 1 lists `Topology.DiscardTaskBranch`, which covers it.
   - But this file is part 4's concern under D9's file rule, and card 1's Intent never says that it edits a part 4 file for the type rename alone.
   - Fix: state the bound in the Intent, since the acceptance criterion reviews "only its own concern's files besides the executor and shared types".

Tool calls made:
- A grep of references to every deleted member outside its own file: the plan reached me without a caller search.
- `sed` of the caller lines, plus `lym quarry resolve` of the listed test glyphs: to confirm each listed glyph and see the doc and keep reasons.
- A re-run of `lym quarry resolve` with a status filter: the first filter hid the statuses. Every listed glyph resolved.
- A spot resolve, plus a grep of the `ArchiveWeftTipForTest` and `DeleteTaskBranchAtTipForTest` callers: to find hook callers outside the listed tests.
- `awk` for the functions enclosing `weftwiring.go:222` and `onerepository_lifecycle_integration_test.go:285`: to name the member glyphs.
- A grep of the comment and type references in `prune.go`, `cleanup.go`, `weftwiring.go` and `taskbranchdiscard.go`: to find stale descriptions.
