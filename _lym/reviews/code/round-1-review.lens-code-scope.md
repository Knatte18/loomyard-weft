```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record.

**Decisions.** The answer key is the decision record alone. Its `## Goal` has seven points and the record has no `Added after Discussion` entries.
- G1: resuming a killed anchor move discards edits made after the kill.
- G2: DropLocal resets a branch without re-checking the tip it tagged.
- G3: keepArchiveTag records `tag_created` for a tag that already stood.
- G4: an unreadable board tip makes a records pull replay ended runs.
- G5: prune force-removes a records worktree whose dirtiness probe failed.
- G6: fabric remove reads any origin URL error as no origin.
- G7: PruneLedger deletes an entry that still owes a hand-over.

**Per change:**
- C1, anchor resume (traces to G1). Covers the reorder in `fabricengine/anchorchange.go` `resume` and the new `refuseUnaccountedMoveChanges` in `anchortarget.go`. Also covers `fabriccore/anchor.go` `MoveChange`, `UnaccountedMoveChanges`, `underAnchorNames` and `UnaccountedMoveChangesMessage`, the `UnaccountedMoveChanges` rows in `anchor_test.go`, and the `BeginAnchorChange`/`resume` doc lines. The record offered two fixes and this builds the first: refuse unaccounted changes before restoring.
- C2, DropLocal tip re-check (traces to G2). Covers `requireTipStands` and `dropLocalBeforeTipReadHook` in `originreconcilemoves.go`, the call in `destroy.go` `DropLocal`, and the doc line. Forced by C2 and C3: `DropLocalForTest`, `SetDropLocalBeforeTipReadHookForTest` and the header line in `export_test.go`, plus `TestDropLocal_KeepsACommitMadeAfterItTaggedTheTip` in `broadmerge_test.go`. The takeover runs `ActionDropLocal` in its under-lock phase (`fabriccore/takeover.go:101-115`), so the re-read sits in that phase, as the fix's "re-read HEAD under the lock" option asks.
- C3, keepArchiveTag (traces to G3). The `rec.Append` moves into the create arm, with the doc line changed, in `destroy.go` `keepArchiveTag`. The same `broadmerge_test.go` test asserts it.
- C4, `untrackedOnPaths` moved from `destroy.go` to `originreconcilemoves.go`, plus the ratchet entry `2971 → 2957` in `cmd/lym/filelength_test.go` and the `originreconcilemoves.go` header line. Forced by C2/C3: `destroy.go` is in the ratchet at 2971 and may only shrink. Without the move, the added re-check lines would push the file past its entry. The ratchet entry is lowered as `PATTERN-file-length` requires of a shrink. The commit message states the reason.
- C5, records pull (traces to G4). Covers `pull.go` `weftEndedCandidates` (the error is now returned, and the board-tip read moves after the slug scan), its doc lines, and the `ReplayStopsWhileOriginsBoardTipIsUnreadable` row plus doc line in `broadsync_test.go`. The record's fix was to return the read error so the pull stops. Moving the read after the slug scan only narrows when that error can arise, so it stays inside G4.
- C6, prune (traces to G5). Covers `fabriccore/prune.go` (`PruneCandidate.DirtyErr`, the `judgePruneCandidate` switch, and the doc lines on `PruneEntries` and `judgePruneCandidate`), `fabricengine/prune.go` `applyStalePairProtection` and the `Prune` doc, and two `prune_test.go` rows. Leaving an unowned candidate's text alone is inside G5, since an unowned candidate is never removed.
- C7, fabric remove (traces to G6). Covers `fabriccli/remove.go` `reconcileForRemove` (`errors.Is(err, gitrepo.ErrRemoteNotConfigured)`, any other error returned), its doc line, the `fabriccli/doc.go` line and `removeorigin_test.go`.
- C8, PruneLedger (traces to G7). Covers `runpusher/targetreads.go` (`ledgerEntryOwesWork` in the pre-check and in the `Update` mutate, the worktree re-read under the ledger lock, and the doc), the `runpusher/doc.go` line, and the `start_test.go` `TestPruneLedger` rows and doc.

**Per decision:**
- G1: built by C1.
- G2: built by C2, with C4 forced.
- G3: built by C3, with C4 forced.
- G4: built by C5.
- G5: built by C6.
- G6: built by C7.
- G7: built by C8.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

**Tool calls:**
1. I read `internal/fabriccore/takeover.go` lines 95–125 and grepped `takeover*.go` for `PhaseUnderLock`. This confirmed which phase runs `ActionDropLocal`, which my context lacked, to settle whether C2 builds G2's "under the lock" option.

I created no throwaway repositories.
