```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked everything outside the touched lines that the diff's changes force. **No findings.**

Per change, the set found and whether it is covered:

- **`snapshotRead` adapter and the `fieldReader` interface deleted; `runRule` takes `*snapshotReader`.** Every `runRule` call site in `internal/fabricengine` passes a reader (the grep in context lists them all). No test or doc names `snapshotRead`, and the line in `doc.go:746` that described it is rewritten. Covered.
- **`pusherreads.go` → `snapshotpushowed.go`, `originreads.go` → `snapshotorigin.go`, `recordsreads.go` → `snapshotrecords.go`, `codereads.go` → `fabric.go`.**
  - No test file is named after an old file, and no test header names one.
  - `doc.go` does not name these files.
  - No `cmd/lym` guard allowlist entry names them; the only `fabricengine` file key found is `mergestate.go`.
  - `PATTERN.md`, `pattern/` and `docs/` outside `docs/research` hold no reference. The `docs/research` mentions are dated measurement reports, which are exempt.
  - Covered.
- **Helpers renamed to reader methods** (`readLocalBranch` → `(*snapshotReader).localBranch`, `heldCeiling`, `originRecordsTip`, `readCodeTipAt` → `codeTipAt`). No `_test.go` file references the old names. Remaining callers are `remoteteardown.go:268`, `remove.go:414`, `coalesce.go:202` and `pushanchored.go`, all updated in the diff. Covered.
- **Signatures changed:**
  - `recordsCeilingAt`, `sideNotSyncedToUpstream`, `readRecordedMergeAnswer`, `readConcludeAnswer`, `firstOnOrigin`, `readPairOtherPrefix`, `weftFetchedStop`, `withTransportCause`, `primeAheadByOwedTips`, `weftEndedCandidates`, `goneEntryEnded`, `branchGoneOnOrigin` and `replayAhead`: all callers are in the diff.
  - Old-name wrappers are kept for the callers outside it: `pairDirtyReason` and `detachedHeadReason` (`landingchain.go`), `codeDirtyPaths` (`diff.go`), `unpushedUnder` (`coalesce.go`, `pushanchored.go:315`), `originBranchHead` (`pull.go:937`), `lastTransitionCodeTip` (`pushclassified.go:447`) and `lastTransitionCommit` (`snapshotorigin.go:209`).
  - Covered.
- **Message wording:**
  - `RefusedPushStands` now reports a detached HEAD through `checkedOutBranch` ("HEAD of X is detached, not on a branch") instead of gitrepo's "HEAD is detached at …".
  - `codeDirtyPathsThrough` keeps the "check for uncommitted changes" wrap.
  - The fast-forward no-upstream message and the warp CurrentSHA message are unchanged.
  - No test outside fabric asserts the changed text. The `landingshed/finalize_test.go:745` match is an unrelated stub string. D8 allows wording changes. Covered.
- **Exported API (D9):** every exported name and signature moved into the new files is unchanged, so nothing outside fabric needed an edit. The diff touches no package outside `internal/fabricengine`, which matches the acceptance criterion. Covered.
- **Repository rules:**
  - `doc.go` documents only the package (PATTERN-code-conventions).
  - No new `gitrepo` method was added, so `gitrepoPinnedRunBoundMethods` needs no entry.
  - No test changed, so the builder-call cap is unaffected and no `Loosened-Check` trailer is needed.
  - No declared PATTERN changes exist to land.
  - Covered.
- **Commit messages:** the messages of 3e85bd169 and febf3339f match the diff. ccc108907 is a comment-wrap commit, and no `Root-Cause:` trailer is needed because the answer key asks for no bug fix. No `Pattern-Departure:` trailers. Covered.

Tool calls:
1. Listed `fabricengine` for old file names and grepped tests, the `cmd/lym` guards and the docs for the moved file and helper names, because the manifest's grep did not cover `_test.go` files or the guard keys.
2. Grepped `doc.go` for file references, grepped tests for the changed `RefusedPushStands` message text, and read gitrepo's `CurrentBranch`, to see how the old detached-HEAD error was worded.
3. Read the `landingshed/finalize_test.go` match, to rule out an assertion on fabric's changed message.

I created no throwaway repository.
