```yaml
lens: code-affected-set
outcome: reported
```

Per change, the affected set found:

- **Rename `unvalidatedBranchConfigStorage` → `checkoutStorage`.** Set: `worktree.go:80` `readGitDirExcludePatterns` and the test helper `objectStoreOf`. Covered. No other reference remains in `.go` or `.md` files.
- **Removal of `reindexIfPacksChanged`, `lastPackFingerprint`, `Repo.reindexCount` and the RWMutex read lock.** Set: the `gogit_test.go` steps, which now read the count through `objectStoreOf`, and the `parity_test.go` stale-index tests and their doc comments.
  - The steps are covered.
  - Two doc comments in `parity_test.go` and one in `gogit_test.go` still describe the old mechanism (findings 1–3).
- **`packFingerprint` signature change (`*filesystem.Storage` → `billy.Filesystem`).** Only caller is `syncPacks`. Covered.
- **New behaviour: one shared store per common dir, a pack-set check before every read, and reads serialized per store.** Set:
  - `doc.go`, `pattern/PATTERN-gitrepo-client-boundary.md` and the `gogit.go` header: covered.
  - The `PATTERN.md` index line for `PATTERN-gitrepo-client-boundary`: covered. It says nothing about locking, so nothing goes stale.
  - The `parity_test.go` mixed-backend tests: not covered (findings 1–2).
- **`goGitMu` changes from `sync.RWMutex` to `sync.Mutex` and now guards only the open.** Set: the `gitrepo.go` field comment (covered) and the `gogit_test.go:107` doc (stale, finding 3).
- **Declared PATTERN changes.** The directive declares none. Nothing to check.
- **Commit messages and departures.** `abc82e7` carries no `Pattern-Departure:` trailer, and the diff needs none.
- **Stencil wording.** The diff touches no stencil.
- **Repository rules.**
  - `PATTERN-code-conventions`: the new path literal `objects/pack` is the named constant `packDir`. Covered.
  - `PATTERN-file-length`: `gogit.go` is well under the cap.
  - No tooling names appear in the changed docs.
- **`docs/benchmarks/test-redundancy.md:1219`** names `TestSHAExists_MixedBackend_CrossInstanceReindexSeesWriteFromOtherRepo`. It is a measurement report, so it is exempt.

Findings:

1. **LOW, consistency.** Location: `internal/gitrepo/parity_test.go:531` and `:590-592`.
   - The `forcePackIndexFreeze` and `TestMixedBackend_RepackBetweenCommitAndRead` doc comments say the stale read resolves "by going through the whole-read reindex retry of readGoGit", and that "the first row's retry reindexes the handle it uses".
   - Under the diff, `syncPacks` (`gogit.go`, called before `read`) rebuilds the index before the first attempt, so these rows never reach the not-found retry.
   - The comments now describe a path the tests no longer take.
   - Evidence: `parity_test.go:525-531` and `:585-592`; `gogit.go` `readGoGit`, where `store.syncPacks()` runs before `read(repo)`.
2. **LOW, consistency.** Location: `internal/gitrepo/parity_test.go:673-700`.
   - `TestSHAExists_MixedBackend_CrossInstanceReindexSeesWriteFromOtherRepo` and its failure message describe "repoA's fingerprint-gated reindex" seeing a write through a separate `*Repo`.
   - `repoA` and `repoB` now read through the same shared `objectStore`, because `sharedObjectStore` is keyed by the common dir. "Cross-instance" no longer separates any index state.
   - The test passes through the shared store's pre-read sync, not through a per-instance gate. Its name and doc no longer state what it pins.
   - Evidence: `parity_test.go:673-677` and `:700`; `gogit.go` `sharedObjectStore`.
3. **NIT, consistency.** Location: `internal/gitrepo/gogit_test.go:107`.
   - The `TestGoGit_StandaloneRepo` doc says a fabricated SHA "must never panic or deadlock the shared lock".
   - The diff removed the shared (RLock) read lock. Reads now take the store's exclusive `objectStore.mu`.
   - Evidence: `gogit_test.go:107`; `gitrepo.go:48-49`; `gogit.go` `objectStore.mu`.

Tool calls:
- A repo-wide grep for removed symbols and lock or reindex wording, because my context had no references outside `internal/gitrepo/gogit.go` and the diff.
- A read of `parity_test.go:525-610` and `:668-705` plus `doc.go:20-50`. The grep pointed at these tests, which were not in the manifest, and I needed the `doc.go` text surrounding the changed hunk.

I created no throwaway repositories.
