```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests (code-tests lens).

**Critical behaviour → test that pins it**
- Handles on two worktrees of one common directory read through one store, and a fresh handle rebuilds nothing over an unchanged pack set → `TestLinkedWorktree_Parity/HandlesShareOneObjectStore` (pointer equality plus `indexBuilds`). Pinned.
- A kept index is rebuilt before a read when a repack **deleted** the indexed pack. Without the rebuild, go-git returns `ErrPackfileNotFound`, which nothing retries → `TestGoGit_StandaloneRepo/a fresh handle reads after a repack deleted the indexed pack`. Pinned.
- A kept index is rebuilt before a read when a pack was **added** (commit, then `repack -d`) → `TestMixedBackend_RepackBetweenCommitAndRead` (parity_test.go:593) and the stale-readers step. Pinned.
- Reads of one store are serialized, with no race on go-git's unsynchronized index → `TestGoGit_StandaloneRepo/concurrent callers` under -race. The lock belongs to the store, so one Repo exercises the same lock that several would. Pinned.
- Each checkout still reads its own HEAD, refs, config and index → the existing `TestLinkedWorktree_Parity` checks. Pinned.
- The not-found retry for a pack written while a read ran → **none**.

**Findings**

1. MEDIUM · design · `internal/gitrepo/gogit.go:322-326`
   No test reaches the retained not-found retry any more.
   Every stale-index test changes the packs *between* reads, so the pre-read `syncPacks` (gogit.go:316) recovers before `read` runs. If the retry block were deleted, every test would still pass. This applies to `TestMixedBackend_RepackBetweenCommitAndRead` (parity_test.go:593, repack between commit and read) and to the stale-readers step (gogit_test.go:175-200).
   The retry guards a read that would otherwise return a false "absent". For example, `SHAExists` folds an error into false, and callers treat that as a staleness signal.
   Fix: add a step to `TestGoGit_StandaloneRepo` in the internal test package. It calls `readGoGit` with a closure that, on its first attempt, commits and runs `git repack -d` + `prune-packed` in the checkout, then reads the new commit. Assert that the result is found and that `reindexCount` is 1.
   Evidence: gogit.go:316-326; parity_test.go:593-630; gogit_test.go:175-200.

2. LOW · consistency · `internal/gitrepo/gogit_test.go` (step "repeated reads of an absent sha reindex at most once", diff lines 311-312)
   The step still asserts `reindexCount &gt; 1` is a failure. The changed contract says an absent object costs **no** reindex while the pack set is unchanged (`pattern/PATTERN-gitrepo-client-boundary.md`, diff line 31).
   In this step the repack runs before the first read, so `syncPacks` only builds (`rebuilt := s.indexed` is false, gogit.go `syncPacks`). The count is 0, and a regression to one reindex per absent read would still pass.
   Fix: assert `reindexCount == 0` and rename the step to "repeated reads of an absent sha reindex nothing".

3. NIT · consistency · `internal/gitrepo/gogit_test.go:199`
   The stale-readers step's message says "the retry must recover the packed commit". Under the new code, the pre-read `syncPacks` recovers it and the retry never runs (see finding 1).
   Fix: reword the message to "the pre-read rebuild must recover the packed commit".

No narrow-test finding. Both new steps sit inside existing broad tests, and neither duplicates `TestMixedBackend_RepackBetweenCommitAndRead`: the deleted-pack case fails with `ErrPackfileNotFound`, while the added-pack case fails with not-found.

Tool calls:
- grep of `TestMixedBackend_RepackBetweenCommitAndRead` in parity_test.go: my context named the test only through the PATTERN doc, not its body, and I needed to know whether it reaches the retry.

Throwaway repositories created: none.
