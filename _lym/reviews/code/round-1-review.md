---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/gogit.go#syncPacks
    summary: syncPacks discards the index build's error and marks the store indexed, so a partial index from a failed idx load is kept for the process's life and every handle on that repository reads its objects as not-found
    fix: "In syncPacks, replace `_ = s.objects.HasEncodedObject(plumbing.ZeroHash)` with `if err := s.objects.HasEncodedObject(plumbing.ZeroHash); err != nil && !errors.Is(err, plumbing.ErrObjectNotFound) { s.objects.Reindex(); s.indexed = false; return false, fmt.Errorf(\"gitrepo: index the packs of %s: %w\", s.root.Root(), err) }`, placed before `s.packs, s.indexed = current, true` and before `s.indexBuilds++`. go-git's requireIndex (storage/filesystem/object.go:53-70) sets s.index to a non-nil map before loading any idx file, so without the Reindex the next read would trust the partial map. readGoGit already returns a first-sync error and leaves a retry-sync error to the original readErr, so no caller change is needed."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/dobbyengine/loop.go:733
    summary: The board entry asks to make the dobby event-driven, with a timer only for its own deadlines and no work on an unchanged tick, and to profile it with a CPU profile or sampled stacks; the diff builds none of these and only makes each probe tick's object reads cheaper, a substitution the writer made on its own judgment and the record does not carry
    fix: "Leave the code in place and defer this finding to the run's parent. The choice is the parent's: accept the shared object store as the task's answer, with the event-driven loop (wake on change, probe work only when something changed, timer only for deadlines) and a CPU profile or sampled stacks of the dobby filed as a board note, or send the run back to build them in internal/dobbyengine/loop.go, whose probeDue at line 733 is set on time alone and whose wait at lines 784-786 is floored at the probe interval."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gitrepo/gogit_test.go#TestGoGit_StandaloneRepo
    summary: No test reaches readGoGit's retained not-found retry any more, since every stale-index test changes the packs between reads and the new pre-read syncPacks recovers first; deleting the retry block would leave every test green
    fix: "Add one step to TestGoGit_StandaloneRepo (package gitrepo, so readGoGit is reachable): build a Repo with newStandaloneRepo, read once so the store is indexed, then call readGoGit with a closure that on its first attempt runs gitkit.CommitFile, `git repack -d` and `git prune-packed` in the checkout and then returns repo.CommitObject of the new HEAD's hash, and on its second attempt only reads. Assert the call returns no error and that objectStoreOf(t, repo).reindexCount is 1. Unverified: that go-git's CommitObject over the frozen index returns plumbing.ErrObjectNotFound in that shape rather than another error; confirm by deleting the retry block once and seeing the step fail."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The change description says the change removes the measured cause of the dobby's CPU, and the commit message ties the fix to the full-core bursts, yet no after figure is given and the before figures come from the installed binary, so the improvement claim carries no before and after pair
    fix: "In _lym/landing/summary.md, replace the opening claim that the change removes the measured cause with the claim the branch can back: a process now decodes a repository's pack indexes once per pack set, pinned by TestLinkedWorktree_Parity's HandlesShareOneObjectStore step (indexBuilds unchanged after a read through a fresh handle). Keep the before figures under What was measured as the motivation, and state that the CPU after figure is not taken. Optionally add a figure measured on this branch's tree, such as the CPU time of N fresh Repo reads over one large repository, which the fixer can take without a second checkout."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitrepo/parity_test.go:531
    summary: Test comments still describe the stale-index rows as resolved by readGoGit's whole-read reindex retry, which the new pre-read syncPacks now makes them skip
    fix: "Reword the forcePackIndexFreeze doc (internal/gitrepo/parity_test.go:531) to say a later read resolves the packfile-only object by the rebuild readGoGit runs before each read once the pack set changed. Reword the TestMixedBackend_RepackBetweenCommitAndRead doc (parity_test.go:590-592) so its \"first row's retry reindexes the handle it uses\" reason names the shared store's rebuild instead of the retry. Reword the error message at internal/gitrepo/gogit_test.go:199 from \"the retry must recover the packed commit\" to \"the pre-read rebuild must recover the packed commit\"."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitrepo/parity_test.go:673
    summary: TestSHAExists_MixedBackend_CrossInstanceReindexSeesWriteFromOtherRepo and its failure message describe a per-Repo fingerprint-gated reindex, but repoA and repoB now read through one shared object store, so the cross-instance framing no longer names what the test pins
    fix: "Rewrite the doc comment at internal/gitrepo/parity_test.go:673-677 to say the test pins that a read through one Repo sees an object a write and `git gc` made through another Repo on the same checkout, because the shared store rebuilds its index when the pack set changed; reword the failure message at line 700 to drop \"repoA's fingerprint-gated reindex\" for \"the shared store's rebuild\". Renaming the test is optional; docs/benchmarks/test-redundancy.md cites the current name and is a measurement report, so it stays."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gitrepo/gogit_test.go:311
    summary: The absent-sha step still allows one reindex, while the changed contract in the PATTERN background says an absent object costs no reindex over an unchanged pack set, and in this step the count is 0, so a regression to one reindex per absent read passes
    fix: "In the step \"repeated reads of an absent sha reindex at most once\" of TestGoGit_StandaloneRepo, assert `objectStoreOf(t, absentRepo).reindexCount != 0` fails with want 0, and rename the step to \"repeated reads of an absent sha reindex nothing\"; update the test's doc line \"The next two steps each build their own Repo and check that reindexing happens at most once\" to match. Unverified: that the step still fails once syncPacks reindexes on every read; check by forcing a Reindex in syncPacks once."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The change description says a store adds about one decoded index per repository to a process's memory, but each kept store also holds go-git's default object LRU of up to 96 MiB (plumbing/cache/common.go DefaultMaxSize), which no longer dies with a handle and lives as long as the process
    fix: "In _lym/landing/summary.md's Design decisions bullet on the store's lifetime, state that each kept store holds its decoded indexes plus an object cache of up to 96 MiB for the process's life. Alternatively construct the store's cache in sharedObjectStore with cache.NewObjectLRU and a smaller named size constant, and state that size instead."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/gogit.go#readGoGit
    summary: An unreadable objects/pack directory now fails every read through readGoGit, including reads that need no object such as HeadDetached and the ref and remote reads, which before the diff succeeded since the fingerprint was read only after a not-found
    fix: "In readGoGit, when the first store.syncPacks() fails, run read(repo) anyway and return its result when it succeeds; return the syncPacks error only when read also fails. Leave the store's indexed state as syncPacks left it, so the next read tries the sync again."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitrepo/gogit_test.go:107
    summary: The TestGoGit_StandaloneRepo doc says a fabricated SHA must never deadlock the shared lock, but the diff removed that shared read lock and reads now take the store's exclusive mutex
    fix: "At internal/gitrepo/gogit_test.go:107, replace \"deadlock the shared lock\" with \"deadlock the object store's lock\"."
---

### [MEDIUM] syncPacks keeps a failed index build for the process's life

**Location:** `internal/gitrepo/gogit.go#syncPacks`

**Issue:** `syncPacks` builds the index through `_ = s.objects.HasEncodedObject(plumbing.ZeroHash)` and drops the error.
go-git's `requireIndex` assigns a fresh map to `s.index` before loading any idx file, so an EMFILE, EACCES, EIO or malformed idx leaves a partial, non-nil index.
`syncPacks` then records the current fingerprint and `indexed = true`.
Each later read sees an unchanged pack set, does not rebuild, and reads objects of the unloaded packs as `ErrObjectNotFound`; the retry does not run either, since the second sync reports no rebuild.
Before the diff a partial index died with its short-lived handle; the store now outlives every handle, so one transient failure poisons every reader of that repository until the pack set changes.

### [MEDIUM] The board entry's event-driven loop and profile are not built

**Location:** `internal/dobbyengine/loop.go:733`

**Issue:** The amended board entry asks to profile the dobby with a CPU profile or sampled stacks, to make it wake on change with a timer kept only for its own deadlines, and to do no work on an unchanged tick.
The diff changes only `gitrepo`'s object reads. The probe tick still runs at `notice_probe_s` on time alone (`loop.go:733`) with the wait floored at the probe interval (`loop.go:784-786`), and the profile is replaced by `/proc` counters with an inferred attribution.
The change description declines the restructure on the writer's own judgment, and the record holds no `Added after Discussion` entry or ruling that accepts it.
Its claim that the loop already wakes on a file event, a pass exit or its timer, backing off to a minute while idle, holds against `loop.go` (`idleCeiling`, `Watch`). That makes this a narrower gap than the board entry suggests, but the call to accept it is the parent's.

### [MEDIUM] The retained not-found retry has no test that reaches it

**Location:** `internal/gitrepo/gogit_test.go#TestGoGit_StandaloneRepo`

**Issue:** The stale-index tests (`TestMixedBackend_RepackBetweenCommitAndRead`, the stale-readers step, the cross-instance test) all change packs between reads, so the new pre-read `syncPacks` recovers before `read` runs.
The retry block in `readGoGit` (a pack written while a read ran) is now reached by no test, and deleting it leaves the suite green.
The retry guards a false "absent", and `SHAExists` folds errors into false, which callers read as a staleness signal.

### [MEDIUM] The improvement claim has no after figure

**Location:** `_lym/landing/summary.md`

**Issue:** The change description opens with "This change removes the cause measured in a live dobby", and the commit message ties the change to the dobby's 12 s of every 30 s at a full core.
The before figures were sampled from the installed binary, and the description states that no after figures were taken.
A claim of improvement carries before and after figures; the branch can back the mechanism (one index build per pack set across handles, pinned by `HandlesShareOneObjectStore`), not the CPU outcome.

### [LOW] Stale-index test comments name the retry the tests no longer take

**Location:** `internal/gitrepo/parity_test.go:531`

**Issue:** `forcePackIndexFreeze`'s doc says a later read resolves "by going through the whole-read reindex retry of readGoGit", and `TestMixedBackend_RepackBetweenCommitAndRead`'s doc (lines 590-592) reasons from "the first row's retry".
`gogit_test.go:199`'s message says "the retry must recover the packed commit".
Each path now runs through the pre-read rebuild instead.

### [LOW] The cross-instance test describes per-Repo index state that no longer exists

**Location:** `internal/gitrepo/parity_test.go:673`

**Issue:** The doc and failure message describe "repoA's fingerprint-gated reindex" seeing a separate `*Repo`'s write.
Both Repos now read through one shared store keyed by the common directory, so the test pins the shared store's rebuild after `git gc`, not a cross-instance gate.

### [LOW] The absent-sha step allows a reindex the new contract rules out

**Location:** `internal/gitrepo/gogit_test.go:311`

**Issue:** The PATTERN background now says an absent object costs no reindex over an unchanged pack set.
The step's repack runs before the first read, so `syncPacks` only builds and the count is 0, yet the assertion fails only above 1.

### [LOW] The memory claim leaves out the kept object cache

**Location:** `_lym/landing/summary.md`

**Issue:** The description says memory grows by about one decoded index per repository.
`sharedObjectStore` gives each store `cache.NewObjectLRUDefault()`, which holds up to 96 MiB (`plumbing/cache/common.go`), and that cache now lives as long as the process instead of a handle.

### [LOW] An unreadable pack directory now fails reads that need no object

**Location:** `internal/gitrepo/gogit.go#readGoGit`

**Issue:** The first `syncPacks` error returns before `read` runs, so `HeadDetached`, the ref reads in `refreads.go` and the remote reads in `remote.go` now fail on an `objects/pack` permission or I/O error that did not affect them before.

### [NIT] The standalone test's doc names the removed shared lock

**Location:** `internal/gitrepo/gogit_test.go:107`

**Issue:** "must never panic or deadlock the shared lock" names the `RWMutex` read lock the diff removed.

## Rejected

- Lazy go-git values escaping the store lock (focus 1): no caller touches an escaped object's lazy loaders after `readGoGit` returns. `CommitParents` reads `ParentHashes`, `CommitTree` reads `TreeHash`, `CommitContains` reads `Hash` and `Committer` fields, and `PresentTrees` discards the tree.
- Re-entry deadlock (focus 2): no `readGoGit` closure calls another `Repo` method or starts a subprocess; the `runChecked` calls in `treepack.go` sit outside closures. The rule that a closure calls no other `Repo` method stands in the PATTERN background.
- `checkoutStorage` method ambiguity with the checkout storage's nil-cache `ObjectStorage`: the embedded `*filesystem.ObjectStorage` sits at depth 1 and shadows the depth-2 one, and `Storage`'s own methods collide with none.
- Store key on symlinked paths: a main checkout reached through a link gets a second store under another key. Both stores sync themselves, so reads stay correct; only sharing is lost, which is no defect.
- Open files from kept stores: `KeepDescriptors` stays false, so a kept store holds no pack descriptor.
- Merge danger: `two-way` holds, since the diff changes no record format, config meaning or remote state, and a revert restores per-handle storage. The `gitrepo` blast radius names the one module whose reads change.
- Root-Cause trailer: the board entry asks for a performance change, not a bug fix, so none is owed.
- Scope lens's separate LOW on the profile: folded into F2, which covers every board goal point the diff does not build.
