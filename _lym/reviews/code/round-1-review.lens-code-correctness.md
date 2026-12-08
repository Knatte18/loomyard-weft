```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running each function and branch the diff changes on concrete inputs. I found one MEDIUM finding.

## Cases run

- **`openGoGitWithUnvalidatedBranchConfig`**
  - Main checkout `/x`: gitDir is chroot `/x/.git`, commonDir is nil, so the store key is `/x/.git`. Correct.
  - Linked worktree whose `commondir` is `../..`: `commonGitDir` joins and cleans this to `/x/.git`, the same key. Correct.
  - Bare repository: objectsRoot is the bare directory. Correct.
  - Linked worktree with an empty or missing `commondir`: objectsRoot falls back to the worktree's own gitdir, as before the change. No regression.
- **`checkoutStorage` embedding**: `*filesystem.ObjectStorage` sits at depth 1 and wins over `Storage`'s embedded nil-cache `ObjectStorage` at depth 2. `Storage`'s own methods (`Filesystem`, `Init`, `AddAlternate`) collide with nothing. Correct.
- **`sharedObjectStore`**: a first call and a repeat call under the global mutex return one store per key. Correct.
- **`syncPacks`**
  - No `objects/pack` directory: fingerprint `""`, the index builds empty, `indexed` is set. Correct.
  - Unchanged pack set on a later read: returns `(false, nil)`. Correct.
  - Changed pack set: `Reindex`, then a rebuild, and `rebuilt=true`. Correct.
  - Index build fails (`requireIndex` returns an error): **wrong**, see finding 1.
  - `ReadDir` error other than not-exist: the error is wrapped and returned, and no state changes. Correct.
- **`readGoGit`**
  - First `syncPacks` fails: returns the zero value and the error. Correct, but this is a behaviour change, see finding 2.
  - Read succeeds: passes through. Correct.
  - Non-not-found error: passes through. Correct.
  - Not-found over an unchanged pack set: no retry, original error. Correct.
  - Not-found after a pack set change: rebuild and rerun once. Correct.
  - Second `syncPacks` fails: original `readErr` returned, store state untouched. Acceptable.
- **`packFingerprint(root)`**: empty and missing directories give `""`, and entries are sorted by name. Correct.
- **Lazily loaded values escaping the lock**: no caller touches an escaped object's lazy loaders outside `readGoGit`.
  - `CommitParents` reads only `ParentHashes`.
  - `CommitTree` reads only `TreeHash`.
  - `CommitContains` reads `target.Hash` and `target.Committer` inside the second closure; these are plain fields.
  - `PresentTrees` discards the tree.
- **Stale existence through the object cache**: a pruned loose object reads as not-found, because `getFromUnpacked` opens the file before it checks the cache (`object.go:402-415`). A packed object is checked against the index before the cache. Correct.
- **`readGitDirExcludePatterns`**: the type assertion now names `checkoutStorage`, which is always the storer. Correct.

## Findings

1. **MEDIUM, design**, `internal/gitrepo/gogit.go:168-171` (`syncPacks`): a failed index build is swallowed and recorded as a complete index, and that state is kept for the process's life.
   - `_ = s.objects.HasEncodedObject(plumbing.ZeroHash)` discards the error. go-git's `requireIndex` sets `s.index = make(...)` before it loads the idx files (go-git `storage/filesystem/object.go:53-70`). A failed `ObjectPacks()` or `loadIdxFile` (EMFILE, EACCES, EIO, a malformed idx) therefore leaves a partial, non-nil index.
   - `syncPacks` then sets `s.packs = current, s.indexed = true`. Later reads see the same fingerprint and do no rebuild. `requireIndex` returns nil for the non-nil map, so objects in the unloaded packs read as `ErrObjectNotFound`.
   - The not-found retry does not run either, because the second `syncPacks` reports `rebuilt=false` over an unchanged pack set.
   - Before this diff the partial index died with a short-lived handle. Now the store is kept, so every Repo in the process reads that repository wrongly until its pack set changes.
   - Fix: check the result. Treat `ErrObjectNotFound` as success; on any other error, call `s.objects.Reindex()`, leave `indexed` false, and return the error.

2. **LOW, design**, `internal/gitrepo/gogit.go:313-315` (`readGoGit`): an unreadable `objects/pack` directory now fails every read through `readGoGit`.
   - The pre-read `syncPacks` error returns before `read` runs. This covers reads that need no object, such as `HeadDetached`, the remote/config reads in `remote.go`, and `refreads.go`.
   - Before the diff, the fingerprint was read only after a not-found, so those reads succeeded. The case is narrow (a permission or I/O error on the pack directory), but it is a new failure mode.

Tool calls:
1. go-git `object.go` `loadIdxFile`, `HasEncodedObject`, `EncodedObject`, `getFromPackfile`, and `dotgit.go` `ObjectPack`: the manifest had `requireIndex` but not the error paths and cache order these cases needed.
2. go-git `object.go` `getFromUnpacked` and the `objectCache.Get` sites: to settle whether the kept cache answers "exists" for a pruned object.

I created no throwaway repositories.
